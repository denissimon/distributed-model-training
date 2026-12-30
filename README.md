# Hybrid Collaborative Training with On-Device Personalization for Sensitive Domains

A lightweight, practical alternative to classical Federated Learning (FL) that combines centralized server-side training on protected data with on-device neural network personalization.

## Overview

This project demonstrates a practical approach and core mechanisms for **hybrid collaborative training** of machine learning models with **on-device personalization**. Serving as a lightweight alternative to classical federated learning, the architecture combines centralized server-side training on protected (anonymized or encrypted) data with subsequent local fine-tuning directly on the client device using raw personal data. This two-stage workflow preserves user privacy without complex gradient aggregation protocols, making it particularly well-suited for privacy-sensitive domains such as **healthcare** and **finance**.

This repository provides a reference client-side implementation of the personalization stage, complementing the framework-agnostic server methodology:
1. **Client-side protection & global server training.** Raw user data remains on the client device. Before external transmission, records are transformed locally using a protection mechanism (such as anonymization, encryption, or feature obfuscation), and a base neural network is trained centrally on the server using this aggregated dataset.
2. **On-device personalization (implemented prototype).** The pre-trained base model is converted into an updatable `Core ML` format and distributed to client devices, where it undergoes local fine-tuning using the user's raw local data.

## Key advantages

While privacy-preserving machine learning (PPML) on protected data is a well-established research area, it inevitably suffers from a **privacy-utility trade-off**: data sanitization distorts feature representations, leading to a noticeable drop in global model accuracy. Furthermore, classical federated learning requires complex client orchestration, synchronization, and secure gradient aggregation protocols that are difficult to deploy in production.

This architecture addresses both challenges using existing, production-ready technologies:
- **Zero raw data exposure.** Raw records never leave the client device; the server only ingests pre-transformed, protected payloads.
- **Accuracy recovery.** Subsequent on-device fine-tuning on raw, unencrypted local data compensates for the utility loss introduced by server-side anonymization or encryption, restoring high predictive performance tailored to the individual user.
- **Cold-start mitigation.** Client devices receive a pre-trained base model rather than starting from scratch, ensuring strong baseline performance before sufficient local data is accumulated.
- **Immediate practical deployability.** Major federated frameworks such as `TensorFlow Federated` (TFF) remain primarily geared toward simulation and experimentation rather than [production deployment on real client devices](https://www.tensorflow.org/federated/faq) (such as mobile phones). By decoupling global training from local adaptation, this architecture eliminates federated gradient aggregation overhead - making privacy-preserving collaborative ML accessible in production today using standard, established tools.

## System architecture & iterative lifecycle

The framework operates as a **continuous, closed-loop lifecycle**: local data collection → client-side data protection → centralized server retraining → model conversion → on-device re-personalization.
As users generate new data over time, the cycle repeats: newly protected records are uploaded to the server, the base neural network is retrained on the entire accumulated protected dataset, and the refreshed weights are redistributed to all devices for renewed local personalization.

<p align="center">
  <img src="assets/architecture-lifecycle.svg" alt="End-to-end closed-loop lifecycle" height="650"/>
</p>

>**Single-pass mode**: While the diagram illustrates the full closed-loop lifecycle, the upstream feedback loop is optional. For static deployments, the pipeline can run as a one-off pass - training the base model once on the server (or locally) and performing strictly on-device personalization without transmitting client data back.

When operating in the **iterative mode**, the workflow relies on **partial data sharing**: under configurable conditions, only a subset of newly generated user data is periodically transmitted to the server. Before leaving the device, these records are transformed into a protected representation - such as [pseudonymized](https://en.wikipedia.org/wiki/Pseudonymization), [anonymized](https://en.wikipedia.org/wiki/Data_anonymization) (e.g., via [differential privacy](https://en.wikipedia.org/wiki/Differential_privacy) or [k-anonymity](https://en.wikipedia.org/wiki/K-anonymity)), or encrypted payloads - depending on data sensitivity and domain compliance requirements. With that:
1. Data storage and model training on the server occur exclusively in the same modified form.
2. When an updated pre-trained (base) model arrives on the device, it replaces the previous personal model and is retrained on the user's plain local database - either in full or using unshared records only.
3. When required, incoming data batches are transformed on the fly into the same modified representation before being passed to [`Core ML`](https://developer.apple.com/documentation/coreml).

The benefit of this, besides automating and speeding up data collection for the base model, is that both **downstream global knowledge transfer** (`server → devices`) and **upstream knowledge transfer** (`devices → server`) occur simultaneously, ultimately resulting in **cross-device knowledge transfer** that improves subsequent predictions across all users. At the same time, as in classical federated learning, a high level of user data privacy is still maintained.

## Technical implementation details

>**Note on prototyping & language parity.** During early prototyping (included in this repository), [`Swift for TensorFlow`](https://github.com/tensorflow/swift) was used to train the base model. Using Swift across every stage of the distributed system enabled a single unified codebase - allowing direct reuse of preprocessing, featurization, and validation logic between the server and client. Since `Swift for TensorFlow` is now archived, mainstream frameworks such as `PyTorch` or `TensorFlow` (in Python) can be used for server-side training instead. However, splitting the stack between Python (server) and Swift (on-device retraining) requires thorough cross-language validation: the entire data transformation pipeline - from raw user data creation to `Core ML` ingestion - must remain algorithmically identical across both languages to prevent feature skew.

Structurally, the technical workflow is organized into two decoupled and modular components:

1. **Server-side base model training & export.** The base neural network can be trained in any standard deep learning framework and exported with updatable layers enabled. In this repository, the pipeline reconstructs the `Core ML` model graph directly via `protobuf` (reusing a subset of the pre-trained weights), marks target layers as `updatable`, and exports the model in [`.mlpackage`](https://apple.github.io/coremltools/docs-guides/source/convert-to-ml-program.html)/[`.mlmodel`](https://apple.github.io/coremltools/docs-guides/source/mlmodel.html) format. The resulting updatable base model is then delivered to client devices either bundled with app updates or via an over-the-air distribution mechanism.
2. **Client-side personalization.** Implemented in this repository using `Core ML`'s `MLUpdateTask` API, the client component executes backpropagation directly on the user's raw local data - achieving substantial accuracy gains over the generic base model while keeping sensitive records strictly on the device.

As an alternative to direct `protobuf` manipulation, Python-based workflows (e.g., `PyTorch` or `TensorFlow`) can utilize conversion utilities such as [`coremltools`](https://apple.github.io/coremltools/docs-guides/source/updatable-model-examples.html) (`NeuralNetworkBuilder` with `convert_to="neuralnetwork"`) to convert the full model as-is and enable updatable layers. While this avoids manual graph construction, it offers less low-level flexibility than editing the model specification directly (see [Two-level transfer learning](#two-level-transfer-learning) below).

Because retraining executes directly on the client, raw user data never leaves the device, ensuring a high level of privacy. In addition to weight updates, `Core ML` handles local inference (generating predictions directly on the device without server round-trips). Conceptually, this adaptation stage builds upon principles of [transfer learning](https://en.wikipedia.org/wiki/Transfer_learning), [online learning](https://en.wikipedia.org/wiki/Online_machine_learning) (continuously adapting to newly generated data), and Apple's [model personalization](https://developer.apple.com/documentation/coreml/model-personalization) paradigm.

The interface below illustrates the on-device personalization workflow in action, allowing users and developers to monitor training progress and epoch-by-epoch metrics in real time while fine-tuning the base neural network locally:

<p align="center">
  <img src="assets/prototype-screens.png" alt="On-device personalization prototype interface" width="680"/>
</p>

This prototype also demonstrates interactive sample evaluation - highlighting the direct impact of on-device retraining on prediction quality. A sample number slider lets the user select individual test records and inspect live model inference. Prior to local fine-tuning, the generic server model exhibits noticeable deviation (predicting 40.76 against a ground-truth value of 29.60); after on-device personalization, inference accuracy on the same test sample improves substantially (predicting 28.54, closely matching the ground truth).

In addition, the prototype implements saving and restoring personalized `Core ML` models (as `.mlpackage` or `.mlmodel` files) backed by a cloud storage service indexed by model ID. This ensures seamless continuity of the personalized experience when a user reinstalls the app or migrates to a new device - restoring their adapted weights directly without exposing raw training records or retraining from scratch.

### Two-level transfer learning

When reconstructing the model specification directly via `protobuf` (as implemented in this prototype), transfer learning operates at two distinct architectural levels - whereas standard full-model conversion workflows rely primarily on the second, on-device stage:

- **Structural transfer learning.** Instead of a black-box export, the pipeline performs graph-level weight transplantation directly on the serialized `protobuf` specification (see [`S4TF_Updatable_Model.ipynb`](2.%20Colab/S4TF_Updatable_Model.ipynb)) - extracting a subset of pre-trained server weights, injecting them into the target client architecture, and explicitly enabling the `updatable` property on designated layers.
- **Adaptive on-device fine-tuning.** Once delivered to the client device, the reconstructed model undergoes local backpropagation via `MLUpdateTask` on raw, unencrypted user data. This second stage adapts the generalized server weights to the individual user's context without exposing sensitive records externally.

### Controlling transfer depth: partial vs. full weight transfer

Because `protobuf` allows granular editing of the model specification, the system can dynamically control the depth of weight transfer depending on privacy settings (data sensitivity and domain compliance requirements) and local data availability:

- **Partial weight transfer (resetting top layers).** Recommended when strong server-side anonymization or noise is applied and the client has accumulated sufficient local data. Re-initializing the upper layers locally protects against negative transfer by preventing the client from inheriting distorted server-specific output weights, accelerates adaptation to the user's personal context, and provides architectural flexibility - allowing a more compact client graph than the server model.
- **Full weight transfer (retaining all server weights).** Recommended for new users with limited local history or when server-side protection minimally distorts feature distributions. Retaining the complete weight set ensures strong cold-start performance immediately upon download and requires fewer local fine-tuning epochs when the global output layers are already close to optimal.

In production workflows, this graph-level reconstruction is fully automated: once the layer mapping between the server checkpoint and target client graph is defined, a conversion script programmatically iterates over the `protobuf` layer definitions, injects the selected pre-trained weights, initializes reset layers, and sets `updatable = true` alongside optimizer parameters according to the chosen transfer policy.

## Neural network architecture

In the reference prototype, the base regression model is trained on [shared/proxy data](1.%20macOS%20app/S4TF/housing.csv) (see [`main.swift`](1.%20macOS%20app/S4TF/main.swift)). The network combines 11 continuous numerical features with 2 categorical embedding layers (`2 → 2` and `9 → 5`), followed by three dense layers (`18 → 64 → 32 → 1`):

```swift
struct RegressionModel: Module {
    var embedding1 = TensorFlow.Embedding<Float>(vocabularySize: 2, embeddingSize: 2)
    var embedding2 = TensorFlow.Embedding<Float>(vocabularySize: 9, embeddingSize: 5)
    var allInputConcatLayer = Dense<Float>(inputSize: (11 + 2 + 5), outputSize: 64, activation: relu)
    var hiddenLayer = Dense<Float>(inputSize: 64, outputSize: 32, activation: relu)
    var outputLayer = Dense<Float>(inputSize: 32, outputSize: 1)
    
    @differentiable
    func callAsFunction(_ input: MultiInputs<[Tensor<Float>], [Tensor<Int32>]>) -> Tensor<Float> {
        let embeddingOutput1 = embedding1(input.categorical[0])
        let embeddingOutput1Reshaped = embeddingOutput1.reshaped(to:
            TensorShape([embeddingOutput1.shape[0], embeddingOutput1.shape[2]]))
        let embeddingOutput2 = embedding2(input.categorical[1])
        let embeddingOutput2Reshaped = embeddingOutput2.reshaped(to:
            TensorShape([embeddingOutput2.shape[0], embeddingOutput2.shape[2]]))
        let allConcat = Tensor<Float>(concatenating: [input.numerical[0], embeddingOutput1Reshaped, embeddingOutput2Reshaped], alongAxis: 1)
        return allConcat.sequenced(through: allInputConcatLayer, hiddenLayer, outputLayer)
    }
}

var model = RegressionModel()
```

Training parameters:

```swift
let optimizer = RMSProp(for: model, learningRate: 0.001) 
let epochCount = 500
let batchSize = 32
let numberOfBatch = Int(ceil(Double(numTrainRecords) / Double(batchSize)))
let shuffle = true
```

After base training completes, [model reconstruction](2.%20Colab/S4TF_Updatable_Model.ipynb) is performed: the pre-trained weights of `embedding1` and `embedding2` are transplanted from the server checkpoint via `protobuf`, while `dense1`, `dense2`, and `dense3` are re-initialized and marked as `updatable: true` for local fine-tuning on the client device.

## Repository structure

The repository is organized into four components covering the full end-to-end lifecycle:

```text
├── 1. macOS app/       # macOS CLI app for base model training & weight export
├── 2. Colab/           # Jupyter notebook for protobuf graph reconstruction & updatable layer setup
├── 3. iOS app/         # iOS client app for on-device fine-tuning & inference
├── 4. CloudApp/CF/     # Cloud Functions backend for personalized model backup & recovery by ID
└── assets/             # Architecture diagrams (SVG & Mermaid source) and prototype screenshots
```

## Comparison with classical Federated Learning

While classical federated learning and the proposed hybrid approach share the goal of keeping raw user data on the client device, they differ significantly in infrastructure requirements and personalization mechanics:

| Feature | Classical Federated Learning | Proposed Hybrid Approach |
| :--- | :--- | :--- |
| *Data sent to server* | Model gradients or weight updates | Protected (anonymized/encrypted) data payloads |
| *Server-side processing* | Complex federated protocols (e.g., FedAvg, Secure Aggregation) | Standard batch training (PyTorch, TensorFlow, etc.) |
| *Client synchronization* | Requires synchronous/asynchronous round orchestration | Asynchronous, independent client updates |
| *Personalization* | Often requires extra meta-learning or clustered FL extensions | Built-in native `MLUpdateTask` fine-tuning on raw local data |
| *Production readiness* | Often limited to simulation runtimes (e.g., TFF) | Immediately deployable using mature, established tools |

## Real-world applicability & scenarios

In standard cloud-centric pipelines without personalization, client apps often buffer sensor or event streams into short windows (e.g., 1-10 seconds) and send them to a single, generalized server model (or external API) for inference. However, when individual adaptation and strict data protection are required, moving both fine-tuning and inference to the edge solves three critical bottlenecks:

- **Zero-cost personalization at scale**. Hosting, maintaining, and routing requests to millions of individualized models in the cloud is prohibitively expensive in most cases; storing and running personalized weights directly on each user's device scales at zero server overhead.
- **Zero-trust privacy perimeter**. Strict regulations (GDPR, HIPAA) and B2B security boundaries often prohibit transmitting any raw data windows externally - even short buffered batches.
- **Offline autonomy & instant response**. Real-time interventions (such as blocking fraud mid-session) and offline wearables cannot tolerate network round-trips or connectivity drops.

In these **privacy-strict and edge-first environments**, teams increasingly favor pragmatic hybrid pipelines over complex cross-device gradient synchronization. This architecture fits several real-world scenarios where continuous sensitive data is generated directly on the device:

- Third-party ML SDKs in regulated apps (B2B2C). Vendors providing behavioral biometrics, fraud detection, or predictive input SDKs inside banking and healthcare apps cannot legally collect raw user interactions from host applications. With this pipeline, the SDK sanitizes behavioral features on the client before sending them to the vendor's server to improve the global base model, while fine-tuning locally on raw interaction patterns for each end user.
- Wearables & digital health platforms: unlike physician-supervised clinical telemetry - where raw sensor streams must reach a healthcare provider for direct diagnosis - consumer smart rings, fitness trackers, and standalone remote health apps generate continuous physiological data (heart rate variability, sleep, symptoms) that carry high re-identification risks if stored centrally in raw form. Client-side protection (such as local differential privacy or feature obfuscation) enables safe upstream aggregation to refine population-level models, while on-device personalization adapts predictions to each user's unique physiological baseline - leaving raw records stored locally under the user's control.
- Personal finance managers (PFM) & expense categorization. Banking and budgeting apps process raw transaction descriptions containing sensitive merchant names, medical clinics, and personal transfers. Stripping or tokenizing PII (such as exact merchant names, locations, and account identifiers) on the device allows anonymized patterns to improve the global classifier centrally, while local fine-tuning learns the user's specific spending habits and raw merchant names directly on the phone.

## Conclusion

This work presents a lightweight hybrid architecture for collaborative model training with on-device personalization, combining centralized training on protected (encrypted or anonymized) data with subsequent local weight adaptation.

The proposed approach avoids the architectural complexity and overhead of classical federated learning while maintaining a high level of privacy: raw personal data never leaves the user's device, yet the user still benefits from collective intelligence and fine-grained model adaptation to their individual context. These properties make the method particularly well-suited for the healthcare and financial sectors, where strict protection of sensitive data and high accuracy in personalized recommendations or diagnostics are equally critical.

## Citation and license

If you use this project or its methodology, please cite:

```bibtex
@software{Simon_Hybrid_Collaborative_Training_2020,
  author       = {Simon, Denis},
  title        = {{Hybrid Collaborative Training with On-Device Personalization for Sensitive Domains}},
  year         = {2020},
  version      = {1.0.0},
  url          = {https://github.com/denissimon/hybrid-collab-ml}
}
```

License: [MIT](LICENSE).

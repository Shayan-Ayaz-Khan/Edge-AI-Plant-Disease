# Edge-AI-Plant-Disease: Combining Quantization-Aware Training and Pruning for Real-Time Mobile Image Classification 

**Authors:** Umer Ashraf & Shayan Ayaz Khan 

**Course:** CS437/CS5317/EE414/EE513 Deep Learning 

**Date:** April 5, 2026 

## Abstract
Deep neural networks have achieved remarkable accuracy across various vision tasks. However, their massive parameter counts make deployment on resource-constrained devices, such as mobile phones and embedded platforms, highly impractical. This project addresses the challenge of Neural Network Compression, aligning with the course's Project Theme 2.4: "Neural Network Compression (Knowledge Distillation, Quantization, Pruning)". We propose a hybrid compression strategy that combines Unstructured Pruning and Quantization-Aware Training (QAT) to produce a compact model that retains competitive accuracy. We will benchmark our compressed model against the full baseline, reporting accuracy, model size, and inference latency trade-offs. The ultimate goal is a native deployment on an Android edge device.

## Introduction
While traditional deep learning projects focus purely on maximizing accuracy, real-world engineering requires models to be computationally efficient. This project moves away from standard diagnostic classification to tackle the underlying systems challenge of edge deployment. By exploring and implementing modern compression techniques, we aim to bridge the gap between heavy cloud-based models and practical mobile applications.

## Proposed Approach
To avoid the severe accuracy degradation often associated with simple Post-Training Quantization (PTQ), we will implement a combination of compression methods:

**Unstructured Pruning:** We will identify and remove redundant or low-importance weights from the network before quantization. This enforces sparsity and reduces the total number of necessary compute operations.

**Quantization-Aware Training (QAT):** We will reduce the numerical precision of weights and activations from 32-bit float to 8-bit integer. By simulating this lower precision during the training loop (QAT), the network dynamically adapts to the information loss, preserving a much higher accuracy than standard PTQ.

## Dataset Selection and Annotations
To isolate and accurately measure the impact of our compression techniques, we require a standard, pre-annotated classification dataset. We have selected the Plant Village Dataset (available via Kaggle). 

**DataSet Link:** https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset/data?select=color

**Domain Focus:** Agricultural crop disease classification, which serves as a highly practical use-case for offline, edge-device inference.

**Volume and Classes:** The dataset contains approximately 54,000 high-resolution RGB images distributed across 38 distinct classes of healthy and diseased leaves.

**Annotations:** We are utilizing the pre-existing, image-level annotations provided by the dataset creators. Images are strictly categorized into labeled folders. Because our core evaluation metric is computational efficiency and baseline accuracy retention, no custom bounding-box or segmentation annotation effort is required.

## Methodology and Evaluation
Our execution pipeline consists of four primary phases:

1. **Baseline Establishment:** Train a standard Convolutional Neural Network (e.g., MobileNet V2 or ResNet) on the Plant Village dataset using 32-bit floating-point (FP32) precision.
2. **Network Compression:** Apply unstructured weight pruning, followed by QAT, to systematically reduce the model's footprint to 8-bit integer (INT8) format.
3. **Benchmarking:** Formally compare the FP32 baseline against the INT8 model, logging the specific trade-offs in file size, CPU inference latency, and validation accuracy.
4. **Edge Deployment:** Export the optimized model via PyTorch Mobile and embed it into a custom Android application (Java) to demonstrate real-time, on-device inference capabilities.

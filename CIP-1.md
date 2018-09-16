---
cip: 1
title: Cortex Deterministic Deep Learning Inference Framework (The Framework)
author: The Cortex Team
type: Standards Track
category: Core
status: Pending
created: 2018-09-16
---

## Abstract
Simply put, the sole purpose of The Framework is to guarantee the execution of any compatible deep learning model is deterministic on any full node, while not downgrading performance or accuracy by too much.

## Summary
The deterministic condition formally translates into the following criteria:
1.  Criteria-of-Closure: No external randomness should be introduced as input or in the runtime, software introduced or hardware introduced.
2. Criteria-of-Invariance: Outcome of parallel procedures should be invariant of scheduling strategies.
As far as we know, Criteria-of-Closure can easily be met,  because pseudo-randomness suffice in deep learning, which is deterministic in nature. Criteria-of-Invariance is non-trivial for most models and inference frameworks, because low-level parallelism can behave differently if the order of execution is different.
Cortex replaces floating point numbers to integer in The Framework to eliminate randomness of floating point calculation errors in different hardware architectures. Furthermore, Cortex limits the width and depth for different type of neural network layer to eliminate overflow for intermediate results, therefore implementing Criteria-of-Invariance.
Under the new set of limitation, precision could downgrade for most models. Currently fine tuning is needed to train the new integer models to reduce precision loss. With 8-bit integer models we can have a compression rate of 25%.

## Specification
Parameter type:
```
8-bit integer(`int8`)
```
For basic operations:
1. Convolutional layers
```
Conv1D, Conv2D, Conv3D(Not supported in testnet)
```
2. Normalization Layers
```
BatchNorm(scale factors must be 2^k, k<0)
```
3. Non-Linear Activation Layers
```
ReLU, PReLU(p must be 2^k, k<0)
```
4. Fully Connected Layers
```
int32 output features
```
5. Residual Network Configuration
```
In x + cf(x), c=1
```
6. Model restraints
```
Input image dimension less than 3 * 224 * 224
Model depth <= 200 layers
Channel size <= 2048
```

## Notes
- Please use Conv1D and quantization instead of RNN-like structures, e.g. GRU/LSTM.  Total Accuracy will not be harmed in NLP/OCR practices.
- Please use larger scale of residual structure instead of Concat Layers.

## Roadmap
- int2/int4 models
- int8/int16 features
- More models beyond images
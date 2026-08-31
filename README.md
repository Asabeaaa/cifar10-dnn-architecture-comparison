# CIFAR-10 DNN Architecture Comparison

A comparison of two fully-connected (dense) neural network architectures, a Wide and a Deep DNN, trained on the CIFAR-10 image classification dataset, without using convolutional layers.

## Overview

- Loads and preprocesses CIFAR-10 (normalization, flattening to 3072-dim vectors)
- Designs two DNN architectures:
  - **Architecture A (Wide):** 3 hidden layers (512, 512, 256 units)
  - **Architecture B (Deep):** 5 hidden layers (256, 256, 128, 128, 128 units)
- Runs a dropout rate hyperparameter search (0.2 / 0.3 / 0.5) with early stopping
- Trains both architectures and compares validation/test accuracy and loss
- Evaluates the best model with a confusion matrix and classification report
- Analyzes common misclassifications and discusses why a
  non-convolutional network struggles with classification

## Results

Both architectures reached around 49-50% test accuracy, well above the 10% random baseline,
showing that dense networks can learn useful colour/intensity patterns from CIFAR-10
even without explicit spatial awareness - though they're outperformed by CNNs, which
exploit local spatial structure directly.

# Neural Network From Scratch

## Overview

This project implements a fully connected neural network from scratch using Python and NumPy. The goal was to understand the core mechanics of neural networks by manually building forward propagation, backpropagation, gradient descent, and weight updates without relying on machine learning frameworks.

The model was trained to classify wines as either red or white using physicochemical characteristics from the Wine Quality Dataset.

## Features

* Implemented a 1-hidden-layer neural network from scratch
* Extended the model to a 2-hidden-layer architecture
* Implemented:

  * Forward propagation
  * Backpropagation
  * Gradient descent optimization
  * Weight and bias initialization
* Created custom activation functions:

  * Sigmoid
  * ReLU
  * Tanh
* Evaluated model performance using accuracy and mean squared error (MSE)

## Dataset

The project uses a subset of the Wine Quality Dataset containing six features:

* Fixed Acidity
* Volatile Acidity
* Residual Sugar
* Chlorides
* Alcohol
* Quality

The objective was binary classification:

* Red Wine = 0
* White Wine = 1

## Experiments

To better understand neural network behavior, I conducted structured experiments comparing:

* Different activation functions
* Different learning rates
* Different hidden-layer widths
* One-layer versus two-layer architectures

These experiments helped identify how model complexity and hyperparameters affected accuracy, convergence, and generalization.

## Results

The best-performing model used:

* Two hidden layers
* 12 neurons per hidden layer
* Tanh activation
* Learning rate of 0.1

Performance:

* Training Accuracy: 93.4%
* Test Accuracy: 92.5%

## Key Takeaways

Through this project, I gained hands-on experience with:

* Neural network architecture design
* Forward and backward propagation
* Hyperparameter tuning
* Model evaluation and comparison
* Implementing machine learning algorithms without external frameworks

Building a neural network from scratch provided a deeper understanding of how modern machine learning models learn from data and optimize their predictions.

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn (data preprocessing and train/test split)

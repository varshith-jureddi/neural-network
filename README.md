# neural-network
## Handwritten Digit Recognition

A simple neural network built from scratch using **Python and NumPy** to recognize handwritten digits (0–9) from 28 × 28 grayscale images.

## Overview

This project demonstrates the fundamentals of neural networks without using deep learning frameworks such as TensorFlow or PyTorch.

It implements forward propagation, backpropagation, and gradient descent to train a model for handwritten digit classification.

## Model Architecture

```text
Input Image (28 × 28)
        |
   784 Features
        |
   Hidden Layer
    10 Neurons
        |
       ReLU
        |
   Output Layer
    10 Neurons
        |
     Softmax
        |
 Predicted Digit (0–9)
```

## Tech Stack

- **Python** – Core programming language
- **NumPy** – Neural network computations
- **Pandas** – Dataset handling
- **Matplotlib** – Image visualization
- **Jupyter Notebook** – Development environment

## Dataset

The model uses a CSV dataset of handwritten digit images.

- Each image contains 784 pixel values (28 × 28).
- Each row includes a digit label (0–9).
- Pixel values are normalized to the range 0–1.
- The dataset is split into 90% training and 10% testing data.

## Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/varshith-jureddi/neural-network/
cd neural-network
```

**2. Install dependencies**

```bash
pip install numpy pandas matplotlib notebook
```

**3. Add the dataset**

Place the dataset CSV in the project directory using the filename expected by the notebook.

**4. Run the notebook**

```bash
jupyter notebook
```

Open the notebook and execute the cells sequentially.

## Implementation

The neural network is implemented using NumPy and includes:

- Weight and bias initialization
- Forward propagation with ReLU and Softmax
- Backpropagation for gradient calculation
- Gradient descent for parameter updates
- Digit prediction and visualization

## Future Improvements

- Evaluate model accuracy on the test dataset.
- Experiment with different network architectures.
- Visualize training loss and accuracy.
- Save and load trained model parameters.

## Author

**Varshith Jureddi**

[GitHub](https://github.com/varshith-jureddi)
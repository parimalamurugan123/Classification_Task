# MNIST Handwritten Digit Classification Using NumPy

## Project Overview

This project implements a handwritten digit classification system using a Neural Network built from scratch with NumPy.

The model identifies handwritten digits from 0 to 9 by learning patterns from the MNIST dataset. Users can upload an image of a handwritten digit, and the trained model predicts the corresponding digit along with its prediction confidence.

The main objective is to understand and implement the fundamentals of Deep Learning without using high-level machine learning frameworks such as TensorFlow, PyTorch, Keras, or Scikit-learn.

## Objectives

- Build a neural network from scratch using NumPy.
- Understand forward propagation and backpropagation.
- Implement the ReLU activation function and Softmax.
- Implement the Adam optimization algorithm.
- Train and evaluate the model using the MNIST dataset.
- Predict handwritten digits from uploaded images.

## Dataset

**MNIST (Modified National Institute of Standards and Technology)**

The MNIST dataset contains grayscale images of handwritten digits from 0 to 9.

| Dataset | Number of Images |
|---|---:|
| Training | 60,000 |
| Testing | 10,000 |
| Total | 70,000 |

**Image specifications:**
- Image dimensions: 28 × 28 pixels
- Color format: Grayscale
- Pixel values: 0–255
- Number of classes: 10 (digits 0–9)

Dataset source: https://storage.googleapis.com/cvdf-datasets/mnist/

## Neural Network Architecture

The project uses a Multi-Layer Perceptron (MLP) with two hidden layers.

**Architecture:**

Input Layer → Hidden Layer 1 → Hidden Layer 2 → Output Layer

| Layer | Neurons | Activation |
|---|---:|---|
| Input | 784 | None |
| Hidden Layer 1 | 128 | ReLU |
| Hidden Layer 2 | 64 | ReLU |
| Output Layer | 10 | Softmax |

Each 28 × 28 image is flattened into a 784-dimensional input vector before being passed to the neural network.

## Technologies Used

- Python
- NumPy – Neural network implementation and mathematical operations
- Pandas – Dataset analysis
- Matplotlib – Data visualization and performance graphs
- Pillow (PIL) – Image preprocessing
- Python Standard Libraries – Dataset downloading and extraction
- Google Colab – Development and execution environment

## Deep Learning Concepts Implemented

1. **Weight Initialization:** He initialization for neural network parameters.
2. **Forward Propagation:** Passes input data through the network to generate predictions.
3. **ReLU Activation:** Introduces non-linearity into hidden layers.
4. **Softmax Activation:** Converts output scores into class probabilities.
5. **Cross-Entropy Loss:** Measures the difference between predictions and actual labels.
6. **Backpropagation:** Calculates gradients to update model parameters.
7. **Adam Optimizer:** Updates weights and biases efficiently.
8. **Mini-Batch Training:** Trains the model using smaller batches of data.

## Project Workflow

1. Import the required libraries.
2. Download and load the MNIST dataset.
3. Verify the dataset and visualize sample images.
4. Preprocess and normalize image pixels.
5. Initialize neural network weights and biases.
6. Implement activation functions and forward propagation.
7. Calculate the loss using cross-entropy.
8. Implement backpropagation.
9. Optimize parameters using Adam.
10. Train the neural network.
11. Evaluate the model using test data.
12. Visualize training performance.
13. Save the trained model.
14. Upload a handwritten digit image and generate a prediction.

## Model Evaluation

The model is evaluated using:

- Training accuracy
- Validation accuracy
- Test accuracy
- Training and validation loss
- Confusion matrix
- Precision, recall, and F1-score

**Final test accuracy:** 
<img width="932" height="452" alt="image" src="https://github.com/user-attachments/assets/a3165109-d495-4abc-95b1-4ef93a64f947" />

## Image Prediction

After training, users can upload an image containing a handwritten digit.

The system:
1. Reads the uploaded image.
2. Converts it into grayscale.
3. Resizes and preprocesses the image.
4. Converts the image into a 28 × 28 input format.
5. Passes the input through the trained neural network.
6. Displays the predicted digit and prediction confidence.

**Note:** This model is designed for handwritten digit recognition (0–9), not general-purpose object classification.

## How to Run the Project

**Step 1:** Open the project notebook in Google Colab.

**Step 2:** Run the notebook cells in sequential order.

**Step 3:** Download and load the MNIST dataset.

**Step 4:** Train the neural network.

**Step 5:** Evaluate the model and save the trained parameters.

**Step 6:** Upload a handwritten digit image to test the prediction.

## Key Features

- Neural network implemented from scratch.
- No TensorFlow, PyTorch, Keras, or Scikit-learn used for model training.
- Automatic MNIST dataset downloading.
- Two hidden layers for feature learning.
- Adam optimization with mini-batch training.
- Model evaluation and visualization.
- User-uploaded handwritten digit prediction.

## Future Improvements

- Implement a Convolutional Neural Network (CNN) from scratch.
- Improve image preprocessing for different handwriting styles.
- Build a simple web-based interface.
- Support batch image predictions.
- Improve prediction performance on real-world handwritten images.

## Conclusion

This project demonstrates the implementation of a complete neural network pipeline using NumPy, starting from dataset loading and preprocessing to model training, evaluation, and image prediction.

It provides practical experience with fundamental Deep Learning concepts and demonstrates how a neural network can be implemented without relying on high-level Deep Learning frameworks.


-PARIMALA🩷

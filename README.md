# Part 1: Neural Network Fundamentals and Training Behavior Analysis

## Project Overview

This project demonstrates the implementation of a Feed Forward Neural Network for customer churn prediction using TensorFlow/Keras.

The objective of this project is to understand how neural networks learn through forward propagation, backpropagation, loss calculation, and parameter updates.

---

## Dataset Information

The dataset contains customer-related features such as:

- Region
- Plan type
- Contract type
- Monthly charges
- Data usage
- Satisfaction score

Target Variable:
- churn
    - 1 = Customer churned
    - 0 = Customer retained

---

## Tasks Performed

- Dataset exploration
- Data preprocessing
- Feature encoding
- Feature scaling
- Neural network creation
- Model training and evaluation
- Hyperparameter experimentation
- Final analysis and reflection

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- Matplotlib
- Seaborn

---

## Neural Network Architecture

- Input Layer
- Hidden Layer 1 (32 neurons, ReLU)
- Hidden Layer 2 (16 neurons, ReLU)
- Output Layer (Sigmoid)

---

## Evaluation Metrics

- Accuracy
- Loss
- Confusion Matrix
- Classification Report

---

## Results

The model achieved approximately 98% accuracy.

However, the dataset is highly imbalanced, which affected churn prediction performance for minority class samples.

---

## Hyperparameter Experiments

Different configurations were tested using:
- Different hidden layers
- Different neurons
- Different activation functions
- Different epochs
- Different batch sizes

---

## Conclusion

This project demonstrates the practical implementation of neural networks for supervised learning problems and provides understanding of neural network training behavior.

---

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
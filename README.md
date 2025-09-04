# Backpropagation Classification from Scratch 🧠🔍

This repository contains an implementation of a **neural network for
binary classification** built completely from scratch using **NumPy and
Pandas**. The project demonstrates how forward propagation,
backpropagation, and parameter updates work under the hood --- without
using machine learning frameworks like TensorFlow or PyTorch.

## 🚀 Features

-   Toy dataset: Predict **placement (yes/no)** from `cgpa` and
    `profile_score`.\
-   Manual parameter initialization.\
-   Forward propagation with **sigmoid activation**.\
-   Backpropagation & weight updates coded step by step.\
-   Binary cross-entropy loss function.\
-   Epoch-based training with loss tracking.

## 📂 Project Structure

    ├── backpropagation_classification.py   # Main script
    ├── README.md                           # Project documentation

## ⚙️ How It Works

1.  **Dataset**: A small dataset with CGPA, profile scores, and
    placement status.\
2.  **Model**: A feedforward neural network with one hidden layer and a
    sigmoid output.\
3.  **Training**: Parameters updated using manually coded
    backpropagation.\
4.  **Loss Function**: Binary cross-entropy to measure prediction
    quality.\
5.  **Output**: Average loss per epoch printed to console.

## 🧩 Example Training Output

    Epoch - 1 Loss - 0.693
    Epoch - 2 Loss - 0.688
    Epoch - 3 Loss - 0.682
    ...

## 📦 Requirements

-   Python 3.7+\
-   NumPy\
-   Pandas

Install dependencies with:

``` bash
pip install numpy pandas
```

## ▶️ Usage

Run the script directly:

``` bash
python backpropagation_classification.py
```

## 🎯 Learning Goals

This project is designed for educational purposes: - To understand the
mechanics of binary classification using neural networks.\
- To practice implementing **forward pass, sigmoid activation, and
backpropagation** manually.\
- To build intuition for **loss minimization in classification
problems**.

## ✨ Future Improvements

-   Add multiple hidden layers and activation functions.\
-   Implement gradient descent with a configurable learning rate.\
-   Visualize decision boundaries.\
-   Extend to multi-class classification.

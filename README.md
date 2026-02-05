# MLP on MNIST Dataset

This project demonstrates the implementation of a **Multi-Layer Perceptron (MLP)**
neural network to classify handwritten digits using the **MNIST dataset**.
The model is built and trained using **TensorFlow and Keras**.

---

## 📊 Dataset
- MNIST Handwritten Digits Dataset
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 (grayscale)
- 10 classes (digits from 0 to 9)

---

## 🧠 Model Architecture
The neural network consists of:

- **Input Layer**
  - Flatten layer to convert 28×28 images into a 784-dimensional vector

- **Hidden Layers**
  - Dense layer with 128 neurons (ReLU activation)
  - Dense layer with 64 neurons (ReLU activation)
  - Dense layer with 32 neurons (ReLU activation)

- **Output Layer**
  - Dense layer with 10 neurons
  - Softmax activation for multi-class classification

---

## ⚙️ Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

---

## 🏋️ Training Details
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Metrics: Accuracy
- Epochs: 10
- Validation Split: 20%

---

## 📈 Results
- The model achieves good accuracy on the MNIST test dataset.
- Sample images from the dataset are visualized.
- Model performance is evaluated using test accuracy.

---

## 🚀 How to Run
1. Open the notebook using Google Colab
2. Run all cells sequentially
3. The model will train and evaluate automatically

---

## 📌 Notes
This project focuses on understanding and implementing a basic MLP architecture.
It can be extended by:
- Adding Dropout or Batch Normalization
- Increasing the number of epochs
- Comparing different optimizers or activation functions


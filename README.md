

# 🖼 Image Classification using Convolutional Neural Networks (CNN)

## 📌 Project Overview

This project implements a Convolutional Neural Network (CNN) for multi-class image classification using the CIFAR-10 dataset. The objective is to build, train, and evaluate a deep learning model capable of accurately classifying images into 10 different categories.

The project demonstrates the complete deep learning workflow including data preprocessing, model architecture design, training, evaluation, and performance visualization.


## 🎯 Objectives

* Build a CNN architecture for image classification
* Preprocess and normalize image data
* Train the model using labeled dataset
* Evaluate model performance using accuracy metrics
* Visualize training and validation performance


## 🛠 Technologies & Libraries Used

* Python
* TensorFlow
* NumPy
* Matplotlib
* Google Colab


## 📂 Dataset

**CIFAR-10 Dataset**

* 60,000 color images
* Image size: 32 × 32 pixels
* 10 classes:

  * Airplane
  * Automobile
  * Bird
  * Cat
  * Deer
  * Dog
  * Frog
  * Horse
  * Ship
  * Truck

Dataset split:

* 50,000 training images
* 10,000 testing images


## 🧠 Model Architecture

The CNN architecture consists of:

* Convolutional Layers (Conv2D)
* Max Pooling Layers
* Flatten Layer
* Fully Connected (Dense) Layers
* Output Layer (Softmax)

### Model Summary (Example)


Output includes:

* Layer types
* Output shapes
* Trainable parameters


## ⚙️ Workflow

### 1️⃣ Data Preprocessing

* Loaded CIFAR-10 dataset
* Normalized pixel values (0–255 → 0–1)
* Prepared training and testing sets

### 2️⃣ Model Training

* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 10
* Validation monitoring

### 3️⃣ Model Evaluation


### ✅ Achieved:

* ~70–75% validation accuracy

## 📈 Performance Visualization

Accuracy graph plotted for:

* Training accuracy
* Validation accuracy


## 🖼 Sample Predictions

The model predicts image classes and displays:

* Actual image
* Predicted label

Interpolation adjusted for sharper visualization to reduce blur effect.


## 📊 Results

* Successfully trained CNN model
* Achieved competitive validation accuracy
* Demonstrated end-to-end deep learning pipeline
* Visualized predictions and performance

## 💼 Skills Demonstrated

* Deep Learning Fundamentals
* CNN Architecture Design
* Model Training & Evaluation
* Performance Visualization
* Image Preprocessing
* Analytical Problem Solving

---

## 🔮 Future Improvements

* Add Data Augmentation
* Implement Dropout for regularization
* Improve accuracy to 85%+
* Add Confusion Matrix visualization
* Deploy model using Streamlit


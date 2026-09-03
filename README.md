# Keras Striding Demo

A hands-on deep learning project demonstrating the concept of **striding in Convolutional Neural Networks (CNNs)** using the **MNIST handwritten digit dataset** with Keras/TensorFlow.

The project focuses on understanding how changing the stride of a convolution operation affects the spatial dimensions of feature maps and how CNNs progressively extract useful visual patterns from images.

---

## 📌 Project Overview

**Striding** is an important concept in CNNs that controls how far the convolution filter moves across an input image at each step.

Instead of moving one pixel at a time, a convolution filter can move by 2 or more pixels. Increasing the stride reduces the spatial dimensions of the resulting feature map and can therefore reduce computation.

This notebook provides a practical demonstration of striding using the MNIST dataset and Keras.

---

## 🎯 Objectives

The main objectives of this project are:

* Understand the concept of **stride in CNNs**
* Learn how convolution filters move across an image
* Understand the effect of different stride values
* Observe how stride changes feature-map dimensions
* Implement convolutional layers using **Keras**
* Work with the MNIST handwritten digit dataset
* Build a stronger understanding of CNN architecture

---

## 📊 Dataset

### MNIST Handwritten Digit Dataset

The project uses the built-in MNIST dataset available through Keras.

MNIST contains grayscale images of handwritten digits from **0 to 9**.

Each image has a resolution of:

```text
28 × 28 pixels
```

The dataset is commonly used for learning and experimenting with image classification and CNN concepts.

The dataset is loaded using:

```python
from tensorflow.keras.datasets import mnist

(X_train, y_train), (X_test, y_test) = mnist.load_data()
```

---

## 🧠 What is Striding?

In a convolution operation, a filter/kernel moves across the input image to extract features.

**Stride** determines how many pixels the filter moves at each step.

For example:

* **Stride = 1:** The filter moves one pixel at a time.
* **Stride = 2:** The filter moves two pixels at a time.
* **Larger stride:** The output feature map becomes smaller.

Therefore, increasing the stride generally results in **downsampling of the spatial dimensions**.

### Example

For an input image of size:

```text
28 × 28
```

a convolution with a larger stride can produce a feature map with significantly smaller spatial dimensions.

---

## 🔍 Why is Striding Important?

Striding is useful because it can:

* Reduce feature-map dimensions
* Reduce computational cost
* Reduce the number of activations
* Help CNNs learn hierarchical representations
* Perform downsampling without requiring a separate pooling operation

However, using a very large stride can also cause the model to lose fine-grained spatial information.

---

## 🏗️ Project Workflow

The notebook follows a practical CNN workflow:

```text
MNIST Dataset
      ↓
Load Images
      ↓
Preprocess Image Data
      ↓
Reshape / Prepare Input
      ↓
Apply Convolution
      ↓
Experiment with Stride
      ↓
Observe Feature Maps
      ↓
Understand Spatial Downsampling
```

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow**
* **Keras**
* **NumPy**
* **Matplotlib**
* **MNIST Dataset**
* **Jupyter Notebook**

---

## 🔑 Key Concepts Covered

### 1. Convolution

Convolution applies learnable filters to an image to detect patterns such as:

* Edges
* Shapes
* Textures
* Local visual structures

### 2. Kernel / Filter

A small matrix that slides over the input image and performs element-wise operations to produce a feature map.

### 3. Stride

Controls the number of pixels by which the filter moves after each convolution step.

### 4. Feature Map

The output generated after applying a convolution filter to the input.

### 5. Spatial Downsampling

Increasing the stride reduces the height and width of the resulting feature map.

---

## 🧪 Practical Experiment

The notebook demonstrates convolution using Keras and explores how changing the stride affects the output.

A convolutional layer can be configured using:

```python
Conv2D(
    filters=...,
    kernel_size=...,
    strides=...,
    activation="relu"
)
```

The important parameter for this project is:

```python
strides
```

Changing this value allows us to observe how the convolution operation behaves with different movement steps.

---

## 📈 Expected Learning Outcomes

After completing this project, you should be able to:

* Explain what stride means in CNNs
* Explain the difference between stride 1 and stride 2
* Understand how stride affects feature-map dimensions
* Configure convolutional layers using Keras
* Understand the relationship between convolution and downsampling
* Better understand the internal working of CNN architectures

---

## ⚖️ Stride vs Pooling

Both striding and pooling can reduce spatial dimensions, but they work differently.

| Feature                  | Strided Convolution | Pooling                      |
| ------------------------ | ------------------- | ---------------------------- |
| Learns parameters        | Yes                 | No                           |
| Reduces dimensions       | Yes                 | Yes                          |
| Uses convolution filters | Yes                 | No                           |
| Can learn downsampling   | Yes                 | No                           |
| Common examples          | Stride 2 Conv       | Max Pooling, Average Pooling |

Modern CNN architectures often use **strided convolutions** as an alternative to traditional pooling layers in some parts of the network.

---

## 💡 Important Observation

A higher stride can make CNNs computationally more efficient by reducing the spatial size of feature maps.

However, there is a trade-off:

```text
Higher Stride
     ↓
Smaller Feature Map
     ↓
Less Computation
     ↓
Potential Loss of Spatial Information
```

Therefore, stride should be selected carefully depending on the architecture and task.

---

## 🚀 Possible Improvements

This demonstration can be extended by:

* Comparing stride 1, 2, and 3
* Visualizing feature maps after convolution
* Comparing striding with MaxPooling
* Building a complete CNN classifier
* Comparing model performance with different stride configurations
* Experimenting with different kernel sizes
* Testing the effect of padding (`valid` vs `same`)
* Applying the concept to more complex image datasets

---

## 📚 Key Takeaway

This project provides a practical introduction to **striding in CNNs using Keras and MNIST**.

The main idea is simple:

> **Stride controls how far a convolution filter moves across an image, and increasing the stride reduces the spatial dimensions of the resulting feature map.**

Understanding striding is essential for understanding how modern CNN architectures control feature-map size, computation, and information flow.

---

## 👨‍💻 Project Purpose

This project is part of my hands-on **Deep Learning and Computer Vision learning journey**, where I am implementing important neural-network concepts practically instead of learning them only theoretically.

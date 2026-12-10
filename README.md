# Image-Colorization-using-Convolutional-Autoencoders
A deep learning project that reconstructs color facial images from grayscale inputs using a Convolutional Autoencoder (Encoder-Decoder architecture) trained on the CelebA dataset with TensorFlow and Keras.


# Grayscale2Color 🎨

### Image Colorization using Convolutional Autoencoders

## 📌 Overview

Grayscale2Color is a deep learning project that aims to convert grayscale facial images into color images using a Convolutional Autoencoder architecture.

The model is trained on the **CelebA (Large-scale CelebFaces Attributes) dataset** to learn how to reconstruct RGB facial images from their corresponding grayscale versions.

This project explores image preprocessing, convolutional neural networks, encoder-decoder architectures, and image reconstruction using TensorFlow and Keras.

## 🎯 Project Objectives

- Convert grayscale facial images into RGB images.
- Build a Convolutional Autoencoder using an Encoder-Decoder architecture.
- Learn image reconstruction using deep learning.
- Apply image preprocessing techniques to improve training data.
- Evaluate model performance using training, validation, and test loss.

## 🛠️ Technologies & Libraries

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

## 📂 Dataset

This project uses the **CelebA dataset**, which contains facial images of celebrities.

Each original RGB image is paired with its corresponding grayscale and preprocessed version.

## ⚙️ Workflow

### 1. Data Loading
Load facial images from the CelebA dataset using OpenCV.

### 2. Image Preprocessing
The preprocessing pipeline includes:

- Resizing images to 256 × 256 pixels.
- Converting RGB images to grayscale.
- Adding Gaussian noise.
- Applying Gaussian blur.
- Saving preprocessed images.

### 3. Image Pairing
Match grayscale images with their corresponding original RGB images using filenames.

### 4. Dataset Splitting
Split the paired dataset into:

- Training set
- Validation set
- Test set

### 5. Model Architecture

The project uses a Convolutional Autoencoder consisting of two main components:

**Encoder:**
- Four convolutional layers.
- Batch Normalization.
- ReLU activation.
- Max Pooling layers.

**Decoder:**
- Four transposed convolutional layers.
- ReLU activation.
- Image resizing.
- Final convolutional layer with Sigmoid activation to generate RGB output.

### 6. Model Training

The model is trained using:

- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Initial Learning Rate: 0.0001
- Batch Size: 32
- Maximum Epochs: 10

The following callbacks are used to improve training:

- Early Stopping
- Model Checkpoint
- ReduceLROnPlateau

### 7. Model Evaluation

The model is evaluated using a separate test dataset.

Training and validation loss curves are also plotted to monitor the learning process.

## 📊 Evaluation Metrics

The primary evaluation metric used in this project is:

- Mean Squared Error (MSE)

The test loss is calculated to measure the difference between reconstructed RGB images and their original color versions.

## 📦 Installation

Clone the repository:

Install the required libraries:

```bash
pip install numpy opencv-python matplotlib tensorflow scikit-learn
```

## 🚀 Usage

1. Download the CelebA dataset.
2. Update the dataset directory paths in the notebook.
3. Run the notebook cells sequentially.
4. Preprocess the images and create grayscale-RGB pairs.
5. Train the autoencoder.
6. Evaluate the model on the test dataset.

## 📁 Project Structure

```text
Grayscale2Color/
│
├── face_detection.ipynb
├── README.md
└── weights.keras
```


## 👩‍💻 Author

Created as a Deep Learning and Computer Vision project.

---

**Keywords:** Image Colorization, Deep Learning, Convolutional Autoencoder, CNN, TensorFlow, Keras, OpenCV, CelebA.

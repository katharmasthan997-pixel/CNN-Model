# Flower Image Classification Using Convolutional Neural Networks (CNN) 🌸

## 📌 Project Overview

This project implements a Convolutional Neural Network (CNN) to classify flower images into different categories using deep learning techniques.

Using the Flower Photos dataset, the notebook explores image loading, preprocessing, CNN model development, training, evaluation, and image prediction.

The project focuses on understanding how CNN architectures automatically extract image features and classify images into their respective flower categories.

## 🎯 Objectives

- Load and explore the flower image dataset.
- Understand image classification using deep learning.
- Perform image preprocessing and normalization.
- Split the dataset into training and validation sets.
- Build a CNN model using TensorFlow and Keras.
- Train the model using the Adam optimizer.
- Evaluate model performance using accuracy and loss.
- Visualize training and validation performance.
- Predict flower categories using unseen validation images.

## 📂 Dataset Description

The project uses the **Flower Photos Dataset** provided by TensorFlow.

The dataset contains **3,670 images belonging to 5 flower categories**.

The dataset includes the following flower classes:

| Flower Category | Description |
|---|---|
| Daisy | Images of daisy flowers |
| Dandelion | Images of dandelion flowers |
| Roses | Images of roses |
| Sunflowers | Images of sunflowers |
| Tulips | Images of tulips |

**Dataset source:** [TensorFlow Flower Photos Dataset](https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz)

### Dataset Splitting

The dataset is divided into training and validation sets using an 80:20 split.

| Dataset | Number of Images |
|---|---:|
| Total Images | 3,670 |
| Training Images | 2,936 |
| Validation Images | 734 |

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab / Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading and Exploration

- Import the required Python libraries.
- Download the Flower Photos dataset using TensorFlow.
- Load images using `image_dataset_from_directory()`.
- Identify the five flower categories.
- Display sample images using Matplotlib.
- Explore the dataset structure and image labels.

### 2. Image Preprocessing

Image preprocessing is performed before training the CNN model.

The notebook:

- Resizes images to 180 × 180 pixels.
- Uses a batch size of 32.
- Splits the dataset into training and validation sets.
- Uses a fixed random seed of 123 for reproducibility.
- Normalizes pixel values using the `Rescaling` layer with a factor of 1/255.

### 3. CNN Model Development

A Sequential CNN model is developed using TensorFlow and Keras.

The model architecture includes:

- Input Layer: Accepts images of size 180 × 180 × 3.
- Rescaling Layer: Normalizes image pixel values.
- Convolutional Layer 1: 32 filters with ReLU activation.
- Max Pooling Layer 1: Reduces spatial dimensions.
- Convolutional Layer 2: 64 filters with ReLU activation.
- Max Pooling Layer 2: Reduces spatial dimensions.
- Convolutional Layer 3: 128 filters with ReLU activation.
- Max Pooling Layer 3: Reduces spatial dimensions.
- Flatten Layer: Converts feature maps into a one-dimensional vector.
- Dense Layer: 128 neurons with ReLU activation.
- Dropout Layer: Uses a dropout rate of 0.5 to reduce overfitting.
- Output Layer: 5 neurons with Softmax activation for flower classification.

The model contains approximately **6.65 million trainable parameters**.

### 4. Model Compilation and Training

The CNN model is compiled using the following configurations:

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss Function | Sparse Categorical Crossentropy |
| Evaluation Metric | Accuracy |
| Epochs | 10 |
| Batch Size | 32 |
| Input Image Size | 180 × 180 |

The model is trained using the training dataset and evaluated against the validation dataset after each epoch.

### 5. Model Evaluation

The trained model is evaluated using the validation dataset.

The notebook calculates:

- Validation Accuracy
- Validation Loss

It also visualizes training and validation accuracy and loss across all 10 epochs.

These visualizations help understand the model's learning performance and identify possible overfitting.

### 6. Flower Image Prediction

The trained CNN model is used to predict flower categories from validation images.

The notebook:

- Selects a batch of validation images.
- Generates predictions using `model.predict()`.
- Identifies the predicted class using `argmax()`.
- Compares predicted labels with actual labels.
- Displays images along with their actual and predicted flower categories.

This demonstrates how the trained CNN model performs image classification on validation samples.

## 📊 Key Findings

- The dataset contains 3,670 flower images across five categories.
- The training dataset contains 2,936 images.
- The validation dataset contains 734 images.
- A Sequential CNN architecture was successfully developed using TensorFlow and Keras.
- The model was trained for 10 epochs.
- Training accuracy reached approximately **92.03%**.
- Validation accuracy reached approximately **67.57%**.
- Final validation loss was approximately **1.0912**.
- Training and validation performance were visualized using accuracy and loss graphs.
- The model successfully generated flower category predictions for validation images.

**Note:** The difference between training and validation accuracy suggests possible overfitting. Model performance may improve with data augmentation, regularization, and additional hyperparameter tuning.

## 🚀 Potential Improvements

- Apply data augmentation techniques such as rotation, flipping, and zooming.
- Experiment with different CNN architectures.
- Use Batch Normalization to improve training stability.
- Tune learning rates and batch sizes.
- Apply Early Stopping to prevent unnecessary training.
- Experiment with different dropout rates.
- Use transfer learning with pretrained models such as MobileNetV2 or VGG16.
- Generate a confusion matrix to analyze classification performance for each flower category.
- Improve validation accuracy through hyperparameter optimization.
- Save the trained model for future predictions.

## 📁 Project Structure

```text
CNN-Flower-Classification/
│
├── CNN_Model_Flower.ipynb
└── README.md
```

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Convolutional Neural Networks.
- Working with image datasets using TensorFlow.
- Building deep learning models using Keras.
- Understanding convolution and max pooling operations.
- Training and evaluating image classification models.
- Visualizing model performance.
- Performing image predictions using a trained CNN.


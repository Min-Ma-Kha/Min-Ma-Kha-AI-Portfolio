\# CNN Image Classifier: Chihuahua vs. Muffin



\## Problem Statement

Distinguishing between a chihuahua's face and a blueberry muffin is a classic computer vision challenge due to the high visual similarity in texture, color, and feature placement. This project solves that problem by building a model capable of extracting complex spatial features to accurately classify the images.



\## Approach

\* \*\*Algorithm:\*\* Convolutional Neural Network (CNN)

\* \*\*Architecture:\*\* Utilized stacked convolutional layers for feature extraction, followed by max-pooling layers for spatial dimensionality reduction, and dense fully connected layers for the final binary classification.

\* \*\*Data Handling:\*\* Implemented image preprocessing and normalization to prepare the input data for the neural network.



\## Key Findings

\* Deep learning models rely heavily on edge and texture detection in early layers, which proved critical for distinguishing the subtle differences between the animal's features and the baked good.

\* Proper normalization and data splitting are essential to prevent the model from overfitting on such visually similar datasets.



\## Technologies Used

\* Python

\* Deep Learning Frameworks (PyTorch/TensorFlow)

\* Jupyter Notebook



\## How to Run

1\. Clone the repository.

2\. Open `CNN\_1\_Chihuahua\_or\_Muffin.ipynb` in Google Colab or a local Jupyter environment.

3\. Ensure the required dataset is loaded (instructions within the notebook).

4\. Run all cells sequentially to train the model and view the outputs.


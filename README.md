# Handwritten Digit Classification (MNIST)

## About the Project
This project is about identifying handwritten digits from 0 to 9 using the MNIST dataset. The main goal is to train machine learning models that can recognize handwritten numbers from images and predict the correct digit.

## Dataset
The MNIST dataset contains:
- 60,000 training images
- 10,000 testing images
- 28 × 28 pixel grayscale images
- 10 classes (digits 0–9)

## What I Did
- Explored and analyzed the dataset.
- Preprocessed the handwritten digit images.
- Trained different classification models.
- Compared model performance to find the best classifier.
- Tested the final model using unseen images.
- Created a function to predict digits from external images.

## Models Used
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Convolutional Neural Network (CNN)

## Final Results
The CNN model performed best in my experiments.

- **Test Accuracy:** 98.58%
- **Macro F1-Score:** 0.9857
- **Misclassified Images:** 142 out of 10,000

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## Project File
The complete analysis, model training, comparison and prediction code are available in the Jupyter Notebook:

`PRCP_1002_HandwrittenDigits_Complete_Tasks.ipynb`

## Conclusion
Through this project, I learned how to work with image data, build classification models, and compare their performance. The CNN model achieved the best results, with an accuracy of 98.58% on the test dataset.

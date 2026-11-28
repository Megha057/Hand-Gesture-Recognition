# Hand Gesture Recognition using SVM

## Project Overview
This project focuses on developing a Hand Gesture Recognition model using Machine Learning. It identifies and classifies five different hand gestures from images using a Support Vector Machine (SVM) classifier.

## Dataset
The dataset contains 1,287 hand gesture images across five categories.

- Fist: 195 images
- Left Hand: 286 images
- Negative: 165 images
- Open Hand: 337 images
- Right Hand: 304 images

## Technologies Used
- Python
- Google Colab
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn
- Scikit-image

## Methodology
1. Load the hand gesture dataset.
2. Organize images into five gesture categories.
3. Resize images to 64 × 64 pixels.
4. Convert images into grayscale.
5. Extract image features using Histogram of Oriented Gradients (HOG).
6. Split the dataset into training and testing sets.
7. Train the Support Vector Machine (SVM) classifier.
8. Evaluate the model using accuracy and a confusion matrix.
9. Test the model using a new hand gesture image.

## Model Details
- Algorithm: Support Vector Machine (SVM)
- Kernel: RBF
- Feature Extraction: HOG
- Training Images: 1,029
- Testing Images: 258
- Number of Classes: 5

## Model Performance
**Accuracy: 98.45%**

The model correctly classified 254 out of 258 test images.

## Gesture Categories
1. Fist
2. Left Hand
3. Negative
4. Open Hand
5. Right Hand

## Sample Prediction
The trained model successfully predicted a new uploaded hand gesture image as "Open Hand".

## Conclusion
This project demonstrates how Histogram of Oriented Gradients (HOG) and Support Vector Machine (SVM) can be combined to recognize and classify different hand gestures using image processing and Machine Learning.

# Medical Image Classification Using Niblack Thresholding and GLCM

## Project Overview

This project implements a medical image classification system using image processing and machine learning techniques to analyze chest X-ray images.

It combines **Niblack Adaptive Thresholding** for image segmentation and **Gray Level Co-occurrence Matrix (GLCM)** for texture feature extraction. Three machine learning classifiers are explored: Support Vector Machine (SVM), Random Forest and K-Nearest Neighbors (KNN).

An interactive Gradio interface allows users to upload chest X-ray images and view the image-processing results and model prediction.

## Objectives

- Preprocess and analyze chest X-ray images.
- Apply Niblack adaptive thresholding for image segmentation.
- Extract texture features using GLCM.
- Compare different machine learning classification algorithms.
- Develop an interactive image classification interface.

## Technologies Used

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- Scikit-learn
- Gradio
- KaggleHub

## Dataset

**NIH Chest X-ray Sample Dataset**

- Contains chest X-ray images and associated labels.
- Used for exploring Normal and Pneumonia image classification.
- Dataset is downloaded using KaggleHub.

Dataset: https://www.kaggle.com/datasets/nih-chest-xrays/sample

## Methodology

The project follows these steps:

1. **Dataset Collection:** Downloaded chest X-ray images and labels.
2. **Image Preprocessing:** Converted images into grayscale and resized them to a standard dimension.
3. **Niblack Thresholding:** Applied adaptive thresholding to generate binary segmentation maps.
4. **GLCM Feature Extraction:** Extracted texture features such as contrast, correlation, energy and homogeneity.
5. **Model Training:** Implemented SVM, Random Forest and KNN classifiers.
6. **Model Evaluation:** Compared classifiers using accuracy, precision, recall, F1-score and confusion matrix.
7. **Web Interface:** Developed an interactive Gradio application for uploading and analyzing X-ray images.

## Models Implemented

- Support Vector Machine (SVM)
- Random Forest Classifier
- K-Nearest Neighbors (KNN)

## Application Features

- Upload chest X-ray images.
- View preprocessed X-ray images.
- Visualize Niblack threshold maps.
- View binary and threshold-masked images.
- Extract and display GLCM texture features.
- View SVM-based classification predictions.

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/medical-image-classification.git
```

### 2. Navigate to the Project Folder

```bash
cd medical-image-classification
```

### 3. Install Required Libraries

```bash
pip install kagglehub scikit-image scikit-learn opencv-python-headless pandas numpy matplotlib gradio
```

### 4. Run the Notebook

Open the notebook using Google Colab or Jupyter Notebook and execute the cells sequentially.

The notebook downloads the dataset using KaggleHub, so configure Kaggle access if required.

## Project Structure

```text
medical-image-classification/
│
├── Medical_Image_Analysis_Niblack_3_Model_Comparison.ipynb
│
└── README.md
```

## Learning Outcomes

- Understanding medical image processing techniques.
- Implementing adaptive thresholding and image segmentation.
- Extracting texture features using GLCM.
- Applying and comparing machine learning classifiers.
- Developing an interactive application using Gradio.

## Future Improvements

- Address class imbalance in the dataset.
- Improve classification performance through feature selection and tuning.
- Explore CNN-based medical image classification.
- Use larger and more balanced datasets.

## Disclaimer

This project is developed for educational and academic purposes only. Its predictions are not intended for clinical diagnosis or medical decision-making.

## Author

**Raj Amarsing Rathod**

Artificial Intelligence and Machine Learning Engineering Student

[GitHub](https://github.com/RJ2151-crypto)

[LinkedIn](https://www.linkedin.com/)


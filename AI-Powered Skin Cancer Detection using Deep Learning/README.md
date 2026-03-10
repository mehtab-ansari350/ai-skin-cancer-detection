# AI-Powered Skin Cancer Detection using Deep Learning

## Overview

This project develops a deep learning system to detect skin cancer from dermoscopic images. Early detection of skin cancer is critical for improving patient survival rates. Artificial intelligence can assist clinicians by automatically identifying suspicious lesions from medical images.

The system uses convolutional neural networks (CNNs) such as **ResNet50** and **EfficientNet** to classify skin lesions into malignant or benign categories.

The project is inspired by the **ISIC 2024 Skin Cancer Detection Challenge** and explores the use of modern deep learning architectures for medical image classification.

<img width="601" alt="Skin Cancer Detection Example" src="https://github.com/user-attachments/assets/e6e31de4-4d49-4bda-88f2-226d30ccf2d8">

---

## Evaluation Metric

The primary evaluation metric used in this project is the **Partial Area Under the ROC Curve (pAUC)** above **80% True Positive Rate (TPR)**.

This metric emphasizes high sensitivity, which is crucial for medical diagnosis because failing to detect malignant cases can have serious consequences.

---

## Dataset

The dataset used in this project comes from the **ISIC 2024 Skin Cancer Detection Challenge**.

It contains dermoscopic images of skin lesions along with associated metadata including:

* Age
* Sex
* Anatomical location of lesion
* Lesion characteristics

Each image is labeled as **benign or malignant**, allowing the model to learn patterns associated with different types of skin lesions.

---

## Exploratory Data Analysis

The dataset contains **over 400,000 samples** with approximately **55 features** including demographic information and lesion characteristics.

Key preprocessing steps included:

* Handling missing values using **mode imputation**
* Exploring feature relationships
* Identifying correlations between metadata attributes
* Visualizing dataset distributions

Exploratory analysis helps improve feature understanding and supports better model design.

---

## Image Data

The dermoscopic images are stored in **JPEG format** and have varying resolutions.

These images include examples of both:

* **Benign skin lesions**
* **Malignant skin lesions**

Image preprocessing and augmentation techniques were applied to improve model generalization.

---

## Repository Structure

```
EDA/
    Notebooks for exploratory data analysis

FastAI/
    Deep learning models combining tabular metadata
    and image data using FastAI framework

PyTorch/
    CNN-based models for skin cancer classification
    and inference notebooks
```

---

## Notes

The notebooks were originally developed using the **Kaggle environment**.

To run this project locally:

1. Download the dataset from the ISIC challenge.
2. Update dataset file paths in the notebooks.
3. Install required dependencies.

---

## Model Comparison

The table below summarizes the performance of different models explored during the project.

| Oversampling | Image Model                                | Epochs       | Loss Function | Valid Score | pAUC  |
| ------------ | ------------------------------------------ | ------------ | ------------- | ----------- | ----- |
| 100k:10K     | ResNet50 + EfficientNetV2                  | 0 + 5, 0 + 5 | CrossEntropy  | 0.0025      | 0.140 |
| 100k:10K     | ResNet50 + EfficientNetV2                  | 0 + 1        | CrossEntropy  | 0.0050      | 0.134 |
| No           | ResNet                                     | 0 + 1        | CrossEntropy  | 0.0064      | 0.133 |
| 10k:1k       | ResNet50                                   | 5 + 2        | CrossEntropy  | 0.108       | 0.127 |
| 100k:10k     | ResNet50                                   | 7 + 3        | pAUC          | 0.962       | 0.018 |
| 100k:10k     | ResNet50 + EfficientNetV2                  | 5 + 2,5 + 2  | CrossEntropy  | 0.088       | 0.090 |
| No           | PyTorch ResNet50                           | 22           | FocalLoss     | 0.0043      | 0.126 |
| No           | PyTorch ResNet50 + EfficientNet (Ensemble) | 22,11        | FocalLoss     | -           | 0.126 |

---

## Deep Learning Architectures

This project experiments with several pretrained deep learning architectures:

* **ResNet50**
* **EfficientNet**
* **EfficientFormer**

These models were selected because of their strong performance in image classification tasks.

---

## Conclusion

The combination of **ResNet50 and EfficientNet models** achieved strong performance in detecting skin cancer lesions from dermoscopic images.

This project demonstrates how deep learning techniques can assist clinicians in **early detection of skin cancer**, potentially improving diagnostic efficiency and patient outcomes.

---

## Future Work

Future improvements may include:

* Exploring additional ensemble models
* Improving image preprocessing (e.g., hair removal techniques)
* Reducing memory usage in PyTorch training pipelines
* Investigating methods to reduce overfitting while maintaining high sensitivity

---

## Sources

International Skin Imaging Collaboration.
SLICE-3D 2024 Challenge Dataset.

Creative Commons Attribution-Non Commercial 4.0 International License.

The dataset was generated by the **International Skin Imaging Collaboration (ISIC)** with images from multiple medical institutions including:

* Hospital Clínic de Barcelona
* Memorial Sloan Kettering Cancer Center
* Hospital of Basel
* University of Queensland
* Melanoma Institute Australia
* Monash University
* University of Athens Medical School
* Medical University of Vienna

---

## Note

This project is inspired by the **ISIC 2024 Skin Cancer Detection Challenge** and builds upon publicly available datasets and open research in the field of medical image analysis.

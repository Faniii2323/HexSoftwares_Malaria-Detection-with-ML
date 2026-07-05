# HexSoftwares_Malaria-Detection-with-ML
Task 3, project 3 Malaria Detection with ML &amp; DL

# Malaria Detection with Machine Learning

This project is part of the **@HexSoftwares Internship** and focuses on detecting malaria from microscopic blood cell images using Machine Learning and Deep Learning techniques.

The system performs **binary image classification**:

- **Parasitized**: malaria-infected blood cell
- **Uninfected**: normal blood cell

## Project Overview

Malaria diagnosis usually requires microscopic examination of blood smear images. In this project, deep learning models are trained to classify cell images as infected or uninfected. The goal is to support early malaria detection by using automated image-based classification.

The notebook includes a complete end-to-end workflow: dataset download, image visualization, preprocessing, augmentation, model training, transfer learning, evaluation, confusion matrices, classification reports, and prediction on a new image.

## Dataset

**Dataset Name:** Cell Images for Detecting Malaria  
**Source:** Kaggle  
**Dataset Link:** https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria

The dataset contains microscopic blood cell images in two folders:

| Class | Meaning | Total Images in Dataset |
|---|---|---:|
| Uninfected | Normal cell | 13,779 |
| Parasitized | Malaria-infected cell | 13,779 |

Total images found in the notebook output: **27,558**.

For faster training in Google Colab, a balanced sample was used:

| Class | Images Used |
|---|---:|
| Uninfected | 1,500 |
| Parasitized | 1,500 |

Total training sample used: **3,000 images**.
---

## Models Applied

Four deep learning models were trained and compared:

1. **Custom CNN**
2. **MobileNetV2 Transfer Learning**
3. **ResNet50 Transfer Learning**
4. **DenseNet121 Transfer Learning**

## Data Preprocessing

The following preprocessing steps were applied:

- Image paths and labels were collected from the dataset folders.
- Images were resized to **128 × 128** pixels.
- Class labels were mapped as:
  - `Uninfected = 0`
  - `Parasitized = 1`
- Dataset was split into training, validation, and testing sets.
- Image augmentation was applied to improve generalization.

## Train/Validation/Test Split

The notebook used a balanced sample of 3,000 images and split it as follows:

| Split | Images | Class Balance |
|---|---:|---|
| Training | 2,100 | 1,050 Parasitized + 1,050 Uninfected |
| Validation | 450 | 225 Parasitized + 225 Uninfected |
| Testing | 450 | 225 Parasitized + 225 Uninfected |

## Image Augmentation

To reduce overfitting and improve model robustness, the training images were augmented using:

- Rotation
- Zoom
- Width shift
- Height shift
- Shear
- Horizontal flip

## Model Results

The models were evaluated using accuracy, precision, recall, and F1-score.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| ResNet50 | 0.8444 | 0.8475 | 0.8400 | 0.8438 |
| MobileNetV2 | 0.8422 | 0.9185 | 0.7511 | 0.8264 |
| DenseNet121 | 0.7978 | 0.7410 | 0.9156 | 0.8191 |
| Custom CNN | 0.5000 | 0.0000 | 0.0000 | 0.0000 |

## Best Model

The best model based on test accuracy was:

**ResNet50**

ResNet50 achieved the highest test accuracy of **84.44%** and was selected as the final model for new image prediction.

## Classification Report Summary

### ResNet50

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Uninfected | 0.84 | 0.85 | 0.85 | 225 |
| Parasitized | 0.85 | 0.84 | 0.84 | 225 |

Overall accuracy: **0.84**

### MobileNetV2

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Uninfected | 0.79 | 0.93 | 0.86 | 225 |
| Parasitized | 0.92 | 0.75 | 0.83 | 225 |

Overall accuracy: **0.84**

### DenseNet121

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Uninfected | 0.89 | 0.68 | 0.77 | 225 |
| Parasitized | 0.74 | 0.92 | 0.82 | 225 |

Overall accuracy: **0.80**

## Prediction on New Image

The notebook includes a function to upload or select a blood cell image and predict whether it is infected or uninfected.

Example output from the notebook:

```text
Predicted Class: Parasitized
Malaria Probability: 0.6316
```
---

## Final Conclusion

This project successfully demonstrates malaria detection using microscopic blood cell images. Among the tested models, **ResNet50** achieved the best test accuracy and was selected as the final model. The project shows how deep learning and transfer learning can be applied to medical image classification tasks.

---
## Author
Fani2323
@HexSoftware Internship Project
Computer Science


# Rice Seed Germination Classification Using Deep Learning

### A Comparative Study of Custom CNN and MobileNetV2 with Explainable AI and TensorFlow Lite Deployment

## Project Overview

This research presents a deep learning-based framework for automated rice seed germination classification.

The study compares a Custom Convolutional Neural Network (CNN) with MobileNetV2 to classify rice seeds into two categories: germinated and non-germinated.

The framework combines model comparison, 5-fold cross-validation, Grad-CAM explainability, and TensorFlow Lite quantization to support lightweight and practical agricultural applications.

## Problem Statement

Manual assessment of rice seed germination can be time-consuming and may lead to inconsistent evaluation.

This research explores how computer vision and deep learning can automate seed germination assessment while maintaining prediction accuracy, interpretability, and deployment efficiency.

## Research Objectives

- Develop an automated rice seed germination classification framework.
- Compare Custom CNN and MobileNetV2 architectures.
- Evaluate model performance using 5-fold cross-validation.
- Apply Grad-CAM to interpret model predictions.
- Convert the best-performing model into TensorFlow Lite format.
- Explore lightweight deployment for mobile and edge devices.

## Dataset

A customised rice seed image dataset was used, containing two classes:

- Germinated seeds
- Non-germinated seeds

The dataset was balanced to provide equal representation of both classes.

Images were collected under laboratory conditions and prepared for model training and evaluation.

## Methodology

### 1. Dataset Preparation
- Image resizing and normalization.
- Data augmentation using rotation, flipping, scaling, and brightness adjustments.
- Training, validation, and testing preparation.

### 2. Model Development
Two deep learning architectures were implemented:

- Custom CNN: Developed from scratch for seed-specific feature extraction.
- MobileNetV2: Transfer learning architecture fine-tuned for rice seed classification.

Both models were trained using categorical cross-entropy loss and the Adam optimizer.

### 3. Model Evaluation
5-fold cross-validation was used to assess model performance.

Evaluation metrics included:
- Accuracy
- Precision
- Recall
- F1-score

### 4. Explainable AI
Grad-CAM visualisations were used to highlight image regions contributing to model predictions and examine whether the models focused on relevant seed structures.

### 5. Model Deployment
The best-performing model, MobileNetV2, was converted into TensorFlow Lite format with quantization for lightweight mobile and edge deployment.

## Results & Model Comparison

| Evaluation Metric | Custom CNN | MobileNetV2 |
|---|---:|---:|
| Accuracy | 96.5% | 98.7% |
| Precision | 95.8% | 98.5% |
| Recall | 95.2% | 98.9% |
| F1-score | 95.5% | 98.6% |

MobileNetV2 achieved better overall performance than the Custom CNN in the reported comparison.

Both models achieved accuracy above 95% in the 5-fold cross-validation experiments.

## Key Contributions

- Comparative evaluation of two deep learning architectures.
- Cross-validation-based model assessment.
- Visual interpretability using Grad-CAM.
- Lightweight deployment using TensorFlow Lite quantization.
- Application of computer vision to agricultural seed quality assessment.

## Technologies & Tools

- Python
- TensorFlow
- Keras
- MobileNetV2
- Convolutional Neural Networks (CNN)
- Computer Vision
- Grad-CAM
- TensorFlow Lite
- Google Colab
- NumPy
- Matplotlib

## Conclusion

The research demonstrates the potential of combining deep learning, explainable AI, and lightweight model deployment for automated rice seed germination assessment.

MobileNetV2 demonstrated stronger classification performance than the Custom CNN in the reported experiments, while TensorFlow Lite conversion provided a pathway towards resource-efficient deployment.

## 📚 Project Documentation

- [Research Methodology](docs/methodology.md)
- [Results and Performance Analysis](docs/results.md)

## Researcher

**Thennarasi D.**

MSc Data Science | Gold Medallist

[GitHub](https://github.com/thennarasiin-droid) | [LinkedIn](https://www.linkedin.com/in/thennarasi)

---

*Academic research project in Deep Learning and Computer Vision.*


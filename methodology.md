# Research Methodology

## 1. Dataset Preparation
- Used a balanced rice seed image dataset.
- Classified images into two categories: Germinated and Non-Germinated.
- Applied image resizing and normalization.
- Used data augmentation techniques such as rotation, flipping, and brightness adjustments.

## 2. Model Development
Two deep learning architectures were developed and evaluated:

- Custom Convolutional Neural Network (CNN)
- MobileNetV2 with transfer learning

The models were trained using the Adam optimizer and categorical cross-entropy loss.

## 3. Model Evaluation
- Applied 5-fold cross-validation.
- Evaluated performance using accuracy, precision, recall, and F1-score.
- Compared the performance of both architectures.

## 4. Explainability
Applied Grad-CAM to generate visual explanations and identify image regions influencing model predictions.

## 5. Deployment
The best-performing MobileNetV2 model was converted to TensorFlow Lite with quantization to support lightweight deployment.

## 6. Key Finding
MobileNetV2 achieved 98.7% accuracy, outperforming the Custom CNN, which achieved 96.5%.

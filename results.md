# Results and Performance Analysis

## Model Performance Comparison

The Custom CNN and MobileNetV2 architectures were evaluated using accuracy, precision, recall, and F1-score.

| Metric | Custom CNN | MobileNetV2 |
|---|---:|---:|
| Accuracy | 96.5% | 98.7% |
| Precision | 95.8% | 98.5% |
| Recall | 95.2% | 98.9% |
| F1-Score | 95.5% | 98.6% |

## Key Findings

- MobileNetV2 achieved the highest accuracy of 98.7%.
- MobileNetV2 outperformed the Custom CNN across the reported evaluation metrics.
- Grad-CAM was used to visualize image regions influencing model predictions.
- The best-performing MobileNetV2 model was converted to TensorFlow Lite with quantization.

## Conclusion

The experimental results demonstrate the effectiveness of MobileNetV2 for rice seed germination classification in this study.

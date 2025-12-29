# KNN Classification on Diabetes Dataset

## Overview
This project applies the **K-Nearest Neighbors (KNN)** algorithm to predict diabetes outcomes using a structured medical dataset. The goal is to evaluate the suitability of KNN for a healthcare-related classification problem, with emphasis on clinically relevant metrics.

## Dataset
- Diabetes dataset
- Binary target variable (diabetic / non-diabetic)
- All features are numerical

## Methodology
- Data split into training and test sets
- Feature scaling performed using **StandardScaler**
- KNN classifier trained on scaled data
- Model evaluated using:
  - Confusion Matrix
  - Recall
  - Accuracy
  - F1-score

## Results
- Accuracy: ~76%
- Recall: ~0.49
- The confusion matrix showed a high number of **false negatives**

## Conclusion
Although KNN achieved moderate accuracy, its low recall indicates that many positive cases were misclassified as negative. Since false negatives are critical in medical diagnosis, KNN was found to be **unsuitable for this task**. This project highlights the importance of using appropriate evaluation metrics beyond accuracy.

## Tools & Libraries
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib / Seaborn

## Key Learning
Accuracy alone is not sufficient for evaluating models in high-risk domains such as healthcare; recall and confusion matrices provide more meaningful insights.

## preview
<img width="1586" height="981" alt="image" src="https://github.com/user-attachments/assets/a46df00f-fed6-4175-9a28-360bbabd230d" />

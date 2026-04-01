# Heart Disease Classification with Decision Tree

This project applies a Decision Tree classifier to predict the presence of heart disease in patients using clinical measurements.

## Dataset

The dataset used is the [Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset) from Kaggle. It contains 1025 patient records with 13 clinical features and a binary target variable indicating whether heart disease is present (1) or absent (0).

| Column | Description |
|--------|-------------|
| age | Age of the patient |
| sex | Sex (1 = male, 0 = female) |
| cp | Chest pain type (0-3) |
| trestbps | Resting blood pressure (mmHg) |
| chol | Serum cholesterol (mg/dl) |
| fbs | Fasting blood sugar > 120 mg/dl (1 = true) |
| restecg | Resting ECG results (0-2) |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina (1 = yes) |
| oldpeak | ST depression induced by exercise |
| slope | Slope of the peak exercise ST segment |
| ca | Number of major vessels colored by fluoroscopy |
| thal | Thalassemia type |
| target | Target variable (1 = disease present, 0 = absent) |

## Method

A Decision Tree classifier was trained using scikit-learn with the following configuration:

- Criterion: Gini impurity
- Maximum depth: 5
- Minimum samples to split a node: 10
- Train/test split: 80% / 20% with stratified sampling

## Results

| Metric | Value |
|--------|-------|
| Test Accuracy | 87.32% |
| Training Accuracy | 92.93% |
| Precision (No Disease) | 0.89 |
| Precision (Disease) | 0.86 |
| F1-Score (No Disease) | 0.87 |
| F1-Score (Disease) | 0.88 |

## Files

- `heart.csv` - Dataset file
- `heart_disease_classification.ipynb` - Jupyter notebook with full analysis
- `feature_importance.png` - Feature importance bar chart
- `decision_tree.png` - Visualization of the trained decision tree structure

## Requirements

```
pandas
numpy
scikit-learn
matplotlib
```

## Usage

1. Clone the repository
2. Place `heart.csv` in the same directory as the notebook
3. Open `heart_disease_classification.ipynb` and run all cells

# Directing Customers to Subscription through App Behavior Analysis

This project applies supervised machine learning algorithms to predict whether a user will subscribe based on their in-app behavior. It uses a publicly available dataset from Kaggle and compares the performance of Logistic Regression and Random Forest Classifier models.

## 📘 Project Overview

The goal of this project is to analyze mobile app usage behavior and predict user subscription likelihood. Two models were trained and evaluated using consistent preprocessing and performance metrics.

### Key Objectives:
- Clean and preprocess user behavior data
- Train and evaluate Logistic Regression and Random Forest models
- Compare model performance using accuracy, precision, recall, F1-score, and ROC-AUC
- Visualize results through confusion matrices and ROC curves

## 📊 Dataset

**Source:** [Kaggle – Customers to Subscription through App Behavior](https://www.kaggle.com/datasets/hamnakhalidkhan/customers-to-subscription-through-app-behavior)

The dataset contains user behavior information such as:
- Number of screens visited
- Time spent before enrollment
- Use of premium features
- Game interaction frequency

## ⚙️ Setup Instructions

1. Clone or download this repository:
   ```bash
   git clone https://github.com/mtmibjas/ml-assignment.git
   cd ml-assignment
   ```

2. Install dependencies (optional but recommended):
   ```bash
   pip install -r requirements.txt
   ```

3. Open and run the main notebook:
   ```bash
   jupyter notebook notebooks/Machine_Learning_Assignment.ipynb
   ```

4. Make sure the dataset file `clean_FineTech_appData.csv` is located inside the `data/` folder.

## 🧠 Algorithms Used

### Models Implemented:
- **Logistic Regression** (Baseline linear model)
- **Random Forest Classifier** (Non-linear ensemble model)

### Evaluation Metrics:
Each model was trained using identical preprocessed data and evaluated with:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Cross-Validation

> **Key Finding:** The Random Forest model performed better in most metrics, showing stronger predictive ability for non-linear relationships.

## 📁 Project Structure

```
ml-assignment/
├── data/
│   └── clean_FineTech_appData.csv
├── notebooks/
│   └── Machine_Learning_Assignment.ipynb
├── report/
│   └── Machine_Learning_Programming_Assignment.pdf
├── requirements.txt
└── README.md
```

## 📹 Presentation & Report

- **YouTube Presentation:** [https://www.youtube.com/watch?v=ivPQ5BlxuW0](https://www.youtube.com/watch?v=ivPQ5BlxuW0)
- **Full Report (PDF):** [Machine Learning Programming Assignment](./report/Machine_Learning_Programming_Assignment.pdf)
- **Project Repository:** [https://github.com/mtmibjas/ml-assignment](https://github.com/mtmibjas/ml-assignment)

## 👥 Group Members

- **M. T. M. Ibjas** – MS25942248 – mtmibjas@gmail.com

## 📚 References

1. H. K. Hamnakhalid, *Customers to Subscription through App Behavior*, Kaggle, 2024.
2. M. A. S. Begum et al., "Directing Customers to Subscription through App Behavior Analysis".
3. Scikit-learn Documentation: *Model Evaluation (Metrics and Scoring)*, 2024.
# Mini-project

# Mushroom Classification Using Machine Learning

## 1. Project Title

**Mushroom Edibility Prediction Using Machine Learning**

## 2. Objective

The objective of this project is to develop and evaluate machine learning classification models to predict whether a mushroom is **edible or poisonous** based on its physical characteristics.

The project involves data preprocessing, exploratory data analysis (EDA), feature engineering, feature selection, model training, and performance evaluation.

By comparing different classification algorithms, the project aims to identify models that can accurately distinguish between edible and poisonous mushrooms.

## 3. Dataset Used

**Dataset Name:** Secondary Mushroom Dataset

**Source:** UCI Mushroom Dataset / Mushroom Dataset Repository

**Original Dataset Source:**  
https://archive.ics.uci.edu/dataset/848/secondary+mushroom+dataset

The dataset contains 61,069 hypothetical mushroom observations belonging to 173 species, with 21 columns, including:

- **Target variable:** `class`
  - `e` – Edible
  - `p` – Poisonous
- **Numerical features:** Cap diameter, stem height, and stem width.
- **Categorical features:** Cap shape, cap surface, cap colour, gill attachment, gill colour, stem root, stem surface, ring type, habitat, season, and other mushroom characteristics.

**Note:** The secondary dataset consists of simulated/hypothetical mushroom observations rather than exclusively real-world field observations.

## 4. Models Used

The project applies several supervised machine learning classification algorithms to compare their predictive performance.

| Model | Reason for Selection |
|---|---|
| Logistic Regression | Provides a simple baseline model for binary classification. |
| Support Vector Machine (SVM) | Effective in identifying decision boundaries between different classes. |
| Decision Tree Classifier | Captures nonlinear relationships and is easy to interpret. |
| Random Forest Classifier | Combines multiple decision trees to improve predictive performance and reduce overfitting. |
| K-Nearest Neighbors (KNN) | Classifies observations based on similarities between their feature values. |
| Gradient Boosting Classifier | Builds an ensemble of models sequentially to improve prediction accuracy. |
| Gaussian Naive Bayes | Provides a probabilistic classification approach based on Bayes' theorem. |

## 5. Key Results

The models were evaluated using a test dataset. Accuracy and class-wise precision, recall, and F1-scores were used to assess their classification performance.

### Model Performance Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression | 87% |
| Decision Tree Classifier | 100% |
| Random Forest Classifier | 100% |
| Support Vector Machine (SVM) | 87% |
| K-Nearest Neighbors (KNN) | 100% |
| Gradient Boosting Classifier | 93% |
| Gaussian Naive Bayes | 78% |

### Best Performing Models

The Decision Tree, Random Forest, and K-Nearest Neighbors classifiers achieved the highest test accuracy of **100%**.

Gradient Boosting achieved an accuracy of **93%**, while Logistic Regression and SVM both achieved approximately **87%**.

Gaussian Naive Bayes recorded the lowest accuracy of approximately **78%**.

### Outcome

The results indicate that tree-based models and KNN performed particularly well on this dataset. However, the perfect accuracy obtained by multiple models should be investigated further through cross-validation and checks for duplicate or highly similar observations to ensure that the models generalize well to unseen data.

## 6. Conclusion

This project demonstrates the application of different machine learning classification techniques to predict mushroom edibility.

The models showed varying levels of performance, with Decision Tree, Random Forest, and KNN achieving the highest test accuracy.

The project also highlights the importance of data preprocessing, exploratory data analysis, feature selection, and appropriate model evaluation in developing reliable machine learning solutions.

**Future improvements** could include more extensive hyperparameter tuning, cross-validation, additional evaluation metrics such as ROC-AUC, and testing the models on independent datasets.

---
**Technologies Used:** Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

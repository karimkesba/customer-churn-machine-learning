#  Customer Churn Classification Using Machine Learning

A machine learning project for predicting customer churn using demographic information, services, contract details, and payment information.

##  Dataset

- Initial samples: **7,043**
- Initial features: **21**
- Final samples after cleaning: **7,032**
- Target: `Churn`

##  Workflow

1. Data Loading & Inspection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Preparation
5. Encoding & Scaling
6. Train/Test Split
7. Machine Learning Models
8. Hyperparameter Tuning
9. Class Imbalance Handling
10. Feature Selection
11. Dimensionality Reduction
12. Ensemble Learning
13. Model Comparison
14. Final Model Selection

##  Techniques Used

### Data Preprocessing
- Data Cleaning
- Missing Value Handling
- Duplicate Checking
- One-Hot Encoding
- StandardScaler
- Stratified Train/Test Split

### Exploratory Data Analysis
- Descriptive Statistics
- Box Plots
- Correlation Analysis
- IQR Outlier Detection

### Machine Learning Algorithms
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Random Forest
- XGBoost

### Hyperparameter Optimization
- GridSearchCV
- 5-Fold Cross-Validation

### Class Imbalance Techniques
- Class Weight
- Random Oversampling
- Random Undersampling
- SMOTE
- ADASYN
- Borderline-SMOTE
- SMOTE-Tomek

### Feature Selection
- RFE
- RFECV
- SelectKBest
- SelectFromModel

### Dimensionality Reduction
- PCA
- LDA
- Truncated SVD

### Ensemble Learning
- Hard Voting
- Soft Voting
- Stacking
- Stacking with Logistic Regression
- Stacking with Random Forest
- Stacking with XGBoost

##  Results

| Model / Technique | Test Accuracy |
|---|---:|
| **Logistic Regression — Best** | **80.67%** |
| **SVD (25) + Logistic Regression** | **80.67%** |
| **PCA (25) + Logistic Regression** | **80.60%** |
| Stacking + Logistic Regression | 80.17% |
| Stacking + XGBoost | 80.03% |
| Stacking + Random Forest | 79.53% |
| XGBoost | 79.46% |
| Hard Voting | 79.46% |
| Random Forest | 79.03% |
| SVM | 78.68% |
| Decision Tree | 78.46% |
| KNN | 76.05% |
| Gaussian Naive Bayes | 64.46% |

## 🏆 Top 3 Results

### 🥇 Logistic Regression — 80.67%

### 🥈 SVD (25) + Logistic Regression — 80.67%

### 🥉 PCA (25) + Logistic Regression — 80.60%

##  Final Model

The best overall test accuracy was **80.67%**, achieved by Logistic Regression.

##  Conclusion

The project compared multiple machine learning algorithms and applied different preprocessing, optimization, class imbalance, feature selection, dimensionality reduction, and ensemble techniques.

The best overall performance was **80.67% Test Accuracy**.

## 👨‍💻 Author

**Karim Kesba**

Faculty of Computers and Artificial Intelligence  
Artificial Intelligence Department  
Damietta University

**Machine Learning Project — 2026**

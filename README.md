# FIES 2012 Urban/Rural Classification Model

## Project Overview
This project analyzes household expenditure patterns from the **Philippine Statistics Authority (PSA) Family Income and Expenditure Survey (FIES) 2012** to predict whether households are located in **urban or rural** areas.

---

## Dataset

- **Source:** Philippine Statistics Authority (PSA) – FIES 2012  
- **Total Families Surveyed:** 21.416 million  
- **Dataset Size:** 40,171 rows (limited due to download constraints)  
- **Response Rate:** 90.1%  
- **Sampling Method:** Stratified multi-stage sampling from 2,835 Primary Sampling Units (PSUs)  

---

## Objective
Build classification models to predict **Urban/Rural (URB)** classification based on household expenditure patterns across various categories.

---

## Features Used
The model uses **11 household expenditure categories**:

- **T_FOOD:** Food expenditure  
- **T_CLOTH:** Clothing expenditure  
- **T_FURNISHING:** Household furnishings  
- **T_HEALTH:** Health services  
- **T_HOUSING_WATER:** Housing and water  
- **T_ACTRENT:** Actual rent  
- **T_TRANSPORT:** Transportation  
- **T_COMMUNICATION:** Communication services  
- **T_RECREATION:** Recreation and entertainment  
- **T_EDUCATION:** Education  
- **T_MISCELLANEOUS:** Miscellaneous goods and services  

---

## Key Findings

- Urban households consistently spend more across all expenditure categories  
- Housing rent shows the most significant difference between urban and rural areas  
- All expenditure features are right-skewed; log transformation was applied for normalization  
- Rural households are more prevalent in the dataset, resulting in class imbalance  

---

## Models Implemented

### 1. Logistic Regression
- **Initial Accuracy:** 71.84%  
- **Tuned Accuracy:** 72.92%  

**Best Hyperparameters**
- Solver: `saga`  
- C: `100`  
- max_iter: `300`  
- penalty: `l2`  

---

### 2. Neural Network
- **Initial Accuracy:** 61.63%  
- **Tuned Accuracy:** 71.74%  

**Best Hyperparameters**
- Units: `80`  
- Learning rate: `0.001`  
- L2 regularization: `0.000546`  
- Dropout: `0.1`  

---

### 3. Decision Tree Classifier
- **Initial Accuracy:** 71.97%  
- **Tuned Accuracy:** 72.24%  

**Best Hyperparameters**
- Criterion: `gini`  
- max_leaf_nodes: `30`  
- min_samples_split: `0.01`  

---

## Methodology

- **Data Preprocessing:** Log transformation to handle skewed distributions  
- **Train-Test Split:** 80/20 split, with an additional 20% validation split from training  
- **Class Balancing:** SMOTE (Synthetic Minority Over-sampling Technique)  
- **Hyperparameter Tuning:**  
  - GridSearchCV for Logistic Regression and Decision Tree  
  - Keras Tuner for Neural Network  
- **Cross-Validation:** 5-fold stratified cross-validation  

---

## Requirements

- `python`  
- `pandas`  
- `numpy`  
- `matplotlib`  
- `seaborn`  
- `scikit-learn`  
- `tensorflow`  
- `keras`  
- `keras-tuner`  
- `imblearn`  
- `graphviz`  

---

## Usage

1. Mount Google Drive (if using Google Colab)  
2. Load the FIES 2012 dataset  
3. Run data preprocessing and exploratory data analysis  
4. Train models with initial hyperparameters  
5. Perform hyperparameter tuning  
6. Evaluate model performance  

---

## Results Summary
All three models achieved approximately **72% accuracy** after tuning, with **Neural Networks** showing the most significant improvement (**+9.89%**) from the initial configuration. The results indicate that household expenditure patterns have **moderate predictive power** for determining urban or rural classification.

---

## Limitations

- Dataset is a sample (40,171 rows) of the full survey (21.4 million families)  
- Logistic Regression assumes linear relationships and may not capture complex patterns  
- Class imbalance favors rural households  
- Other factors such as income and demographics likely influence expenditure beyond location  

---

## Insights

- Urban living costs are generally higher across all categories  
- Rent is the strongest differentiator between urban and rural households  
- Food expenditure follows a normal distribution, unlike other skewed categories  
- Filipino households prioritize essential expenses (food) over non-essential items  

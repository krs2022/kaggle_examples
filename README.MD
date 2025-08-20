# Kaggle Examples

This repository contains machine learning projects and examples from Kaggle competitions and datasets.

## Wild Berry Yield Prediction with XGBoost

### Overview

The main project in this repository focuses on predicting wild berry yield using XGBoost regression. This is based on the Kaggle Playground Series S3E14 competition, where the goal is to predict berry yields based on various environmental and agricultural features.

**Kaggle Notebook:** [Testing XGBoost on Wild Berry Yield](https://www.kaggle.com/code/kc2001/testing-xgboost-on-wild-berry-yield)

### Notebook Structure

The `testing_xgboost_on_wild_berry_yield.ipynb` notebook is organized into the following sections:

#### 1. Data Loading and Environment Setup

- Imports essential libraries (numpy, pandas, scikit-learn, XGBoost)
- Sets up the Kaggle environment for data access
- Loads training and test datasets from the Playground Series S3E14

#### 2. Exploratory Data Analysis and Visualization

- **Data Summary**: Uses `summarytools` library to generate comprehensive dataset summaries
- **Correlation Analysis**:
  - Computes correlation matrix between all features
  - Creates correlation heatmap visualization to identify relationships
- **Missing Value Check**: Verifies data completeness
- **Pairwise Relationships**: Generates regression plots between each feature and the target variable (yield)

#### 3. Key Insights

The analysis reveals that the relationship between the dependent variable "yield" and input features is **non-linear**, making XGBoost an appropriate choice over linear regression models.

#### 4. Model Development

- **Data Preprocessing**: Separates features from target variable, removes ID columns
- **Train-Validation Split**: Uses 80/20 split for model validation
- **XGBoost Configuration**:
  - 1000 estimators with learning rate of 0.01
  - Early stopping with 10 rounds to prevent overfitting
  - Verbose training to monitor progress

#### 5. Prediction and Submission

- Generates predictions on the test dataset
- Creates submission file in the required Kaggle format
- Saves results to `submission.csv`

### Technical Stack

- **Python 3.x**
- **Core Libraries**: pandas, numpy, scikit-learn
- **Machine Learning**: XGBoost
- **Visualization**: matplotlib, seaborn
- **Data Analysis**: summarytools

### Key Features

- Early stopping implementation to optimize training
- Comprehensive exploratory data analysis
- Non-linear relationship detection and appropriate model selection
- Ready-to-submit Kaggle competition format

## Future Work

### Facial Similarity and Family Connection Prediction

The next project in development focuses on computer vision and facial recognition for family relationship prediction.

**Kaggle Notebook:** [Intro to Model Comparison for Facial Similarities](https://www.kaggle.com/code/kc2001/intro-to-model-comparison-for-facial-similarities)

This project is designed to:

- **Learn from family photos** using deep learning techniques
- **Predict the likelihood** that two randomly selected people have a family connection
- **Compare multiple model architectures** for facial similarity detection

**Current Status:** The foundational structure for fine-tuning is implemented, but the code requires debugging before sharing into this repository. This was a great introduction to computer vision applications beyond traditional tabular data prediction and defect classification.

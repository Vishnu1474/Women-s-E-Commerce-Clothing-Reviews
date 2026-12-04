# 👗 Women's E-Commerce Fashion Review Analysis | NLP & Machine Learning

## 📌 Project Overview

This project focuses on analyzing customer reviews from an online women's clothing store using Natural Language Processing (NLP) and Machine Learning.

The system processes customer reviews, extracts important textual features using TF-IDF, and predicts whether a customer recommends a clothing product.

The project compares three Machine Learning algorithms and deploys the best-performing model through an interactive Gradio web application.

## 🎯 Problem Statement

E-commerce platforms receive thousands of customer reviews, making it difficult to manually analyze customer opinions and product satisfaction.

This project aims to automate customer review classification by predicting whether a customer recommends a clothing product based on their written feedback.

## 🎯 Objectives

- Analyze customer reviews from an e-commerce fashion dataset.
- Perform text cleaning and preprocessing.
- Extract textual features using TF-IDF.
- Build and compare multiple Machine Learning models.
- Identify the best-performing model using Macro F1-score.
- Predict product recommendations from customer reviews.
- Deploy the trained model using Gradio.

## 📂 Dataset

**Dataset:** Women's Clothing E-Commerce Reviews

**Source:** Kaggle

The dataset contains customer reviews, product information, ratings, and recommendation labels.

**Target Variable:** `Recommended IND`

- `1` – Recommended
- `0` – Not Recommended

## 🛠️ Technologies & Tools

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF Vectorization
- NLP
- Joblib
- Gradio

## ⚙️ Project Workflow

### 1. Data Collection
- Loaded the Women's Clothing E-Commerce Reviews dataset.
- Examined dataset structure and dimensions.

### 2. Exploratory Data Analysis (EDA)
- Checked missing values.
- Analyzed recommendation distribution.
- Visualized recommended and non-recommended products.

### 3. Text Preprocessing
- Handled missing review titles and descriptions.
- Combined review titles and review text.
- Converted text into lowercase.
- Removed special characters and numbers.
- Removed unnecessary whitespace.
- Removed empty and duplicate reviews.

### 4. Feature Extraction
Implemented **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert textual reviews into numerical features.

### 5. Model Building

Implemented and compared three Machine Learning algorithms:

- Random Forest Classifier
- Logistic Regression
- Linear Support Vector Classifier (Linear SVC)

### 6. Model Evaluation

Used 3-fold cross-validation to compare model performance.

Evaluation metrics:

- Accuracy
- Macro F1-score
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

### 7. Best Model Selection

Selected the best-performing model based on its Macro F1-score obtained during cross-validation.

### 8. Model Deployment

Developed an interactive web application using **Gradio** that accepts customer reviews and predicts whether a clothing product is recommended or not.

## 📊 Machine Learning Models

| Model | Purpose |
|---|---|
| Random Forest | Classification |
| Logistic Regression | Binary Classification |
| Linear SVC | Text Classification |

## 🚀 How to Run the Project

**Step 1:** Open the project notebook in Google Colab.

**Step 2:** Upload the Women's Clothing E-Commerce Reviews dataset.

**Step 3:** Install the required libraries.

```python
!pip install pandas numpy matplotlib seaborn scikit-learn joblib gradio

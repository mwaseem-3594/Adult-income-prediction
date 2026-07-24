# Adult Income Prediction using Machine Learning

## 📌 Project Overview

This project predicts whether an individual's annual income exceeds **$50,000** based on demographic and employment-related information from the Adult Census Income dataset.

The project demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, and performance evaluation using multiple classification metrics.

---

## 🎯 Objectives

* Predict whether a person's income is **>50K** or **<=50K**.
* Perform comprehensive Exploratory Data Analysis (EDA).
* Compare the performance of multiple classification algorithms.
* Select the best-performing model based on evaluation metrics.

---

## 📂 Dataset

**Dataset:** Adult Census Income Dataset

### Features

* Age
* Workclass
* Education
* Marital Status
* Occupation
* Relationship
* Race
* Sex
* Capital Gain
* Capital Loss
* Hours per Week
* Native Country

**Target Variable**

* Income (`<=50K` or `>50K`)

---

## 🛠 Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📊 Project Workflow

### 1. Data Loading

* Imported dataset
* Inspected data types
* Checked dataset dimensions

### 2. Data Cleaning

* Replaced missing values
* Removed duplicate records
* Checked for null values

### 3. Exploratory Data Analysis (EDA)

* Histograms
* Count Plots
* Box Plots
* Correlation Heatmap
* Class Distribution

### 4. Data Preprocessing

* One-Hot Encoding
* Feature Selection
* Train-Test Split

### 5. Machine Learning Models

#### Decision Tree Classifier

* Model Training
* Prediction
* Evaluation

#### Random Forest Classifier

* Hyperparameter Tuning
* Model Training
* Prediction
* Feature Importance Analysis

---

## 📈 Model Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix
* Classification Report
* 5-Fold Cross Validation

---

## 🏆 Results

The tuned **Random Forest Classifier** achieved the best overall performance.

| Model         | Test Accuracy |
| ------------- | ------------: |
| Decision Tree |          ~85% |
| Random Forest |          ~86% |

The Random Forest model provided better generalization and outperformed the Decision Tree on the test dataset.

---

## 📁 Repository Structure

```text
Adult-Income-Prediction/
│
├── data/
│   └── adult.csv
│
├── notebooks/
│   └── Adult_income_prediction.ipynb
│
├── images/
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   ├── confusion_matrix_rf.png
│   └── confusion_matrix_dt.png
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Adult-Income-Prediction.git
```

Move into the project directory:

```bash
cd Adult-Income-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📸 Project Screenshots

You can include screenshots such as:

* Correlation Heatmap
* Confusion Matrix
* Feature Importance Plot
* Income Distribution

Store them inside the `images/` folder and reference them here.

---

## 💡 Key Learnings

During this project, I learned:

* Data cleaning and preprocessing techniques.
* Exploratory Data Analysis (EDA).
* Feature encoding using One-Hot Encoding.
* Building classification models using Decision Tree and Random Forest.
* Hyperparameter tuning.
* Evaluating machine learning models using multiple performance metrics.
* The importance of cross-validation for reliable model evaluation.

---

## 🔮 Future Improvements

* Implement XGBoost and LightGBM.
* Perform feature selection techniques.
* Deploy the model using Flask or Streamlit.
* Build an interactive web application.

---

## 👨‍💻 Author

**Muhammad Waseem**

If you found this project useful, feel free to ⭐ the repository and share your feedback.

---

## 📄 License

This project is licensed under the **MIT License**.

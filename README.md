# Predicting-Stellar-Class-

# 🌟 Predicting Stellar Class

A Machine Learning project that predicts the class of celestial objects (Star, Galaxy, or Quasar) using astronomical observation data. This project applies data preprocessing, exploratory data analysis (EDA), feature engineering, and classification algorithms to accurately identify stellar classes.

## 📌 Project Overview

Astronomical surveys generate massive amounts of observational data. Classifying celestial objects manually is time-consuming and prone to errors. This project leverages Machine Learning techniques to automate the classification process based on various astronomical features.

The model is trained on stellar observation data and predicts whether an object belongs to one of the following categories:

- ⭐ Star
- 🌌 Galaxy
- ☄️ Quasar

---

## 🎯 Objectives

- Perform data cleaning and preprocessing.
- Explore and visualize astronomical data.
- Train machine learning classification models.
- Evaluate model performance using standard metrics.
- Predict stellar classes with high accuracy.

---

## 📂 Dataset

The dataset contains various astronomical measurements and attributes used for classification.

### Features

Some common features include:

- Alpha
- Delta
- Redshift
- u, g, r, i, z magnitudes
- Run ID
- Rerun ID
- Camera Column
- Field ID
- Plate
- MJD
- Fiber ID

### Target Variable

- **Class**
  - Star
  - Galaxy
  - Quasar

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- CatBoost
- Google Colab

---

## 📊 Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Training
6. Model Evaluation
7. Prediction Generation
8. Submission File Creation

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Predicting-Stellar-Class.git
cd Predicting-Stellar-Class
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Open the notebook in Google Colab or Jupyter Notebook.

```bash
jupyter notebook
```

Run all cells to:

- Load the dataset
- Train the model
- Evaluate performance
- Generate predictions

---

## 📈 Model Evaluation

Evaluation metrics used:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix

Example:

| Metric | Score |
|----------|----------|
| Accuracy | 99%+ |
| Precision | High |
| Recall | High |
| F1 Score | High |

*(Results may vary depending on preprocessing and model parameters.)*

---

## 📁 Project Structure

```text
Predicting-Stellar-Class/
│
├── train.csv
├── test.csv
├── sample_submission.csv
├── notebook.ipynb
├── submission.csv
├── requirements.txt
└── README.md
```

---

## 🔍 Exploratory Data Analysis

The project includes:

- Class distribution visualization
- Correlation analysis
- Feature importance analysis
- Missing value inspection
- Data distribution plots

---

## 🤖 Machine Learning Models

Models that can be used:

- Random Forest Classifier
- XGBoost
- CatBoost Classifier
- LightGBM
- Gradient Boosting

### Best Performing Model

**CatBoost Classifier** achieved the best performance on the validation dataset.

---

## 📤 Output

The final output is a submission file:

```csv
id,Class
0,Galaxy
1,Star
2,Quasar
```

Generated as:

```bash
submission.csv
```

---

## 🔮 Future Improvements

- Hyperparameter tuning
- Ensemble learning
- Deep learning approaches
- Feature selection optimization
- Deployment using Streamlit

---

## 👩‍💻 Author

**Unnati Suple**

GitHub: https://github.com/your-username

---

## 📜 License

This project is open-source and available under the MIT License.

---

### ⭐ If you found this project useful, please consider giving it a star!

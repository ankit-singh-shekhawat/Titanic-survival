# 🟢 Titanic Survival Prediction

A machine learning project that predicts whether a passenger survived the Titanic disaster based on features like age, gender, socio-economic status (ticket class), and cabin details. 

This project demonstrates core data science workflows and machine learning fundamentals using the classic Kaggle Titanic dataset.

## 🚀 Skills & Tools Demonstrated
* **Data Cleaning & Engineering:** Handling missing values, encoding categorical variables, and feature scaling.
* **Exploratory Data Analysis (EDA):** Using `Pandas` to uncover survival trends based on demographics.
* **Predictive Modeling:** Implementing classification algorithms like `Logistic Regression`.
* **Model Evaluation:** Utilizing `scikit-learn` to measure accuracy, precision, and recall.

## 📦 Project Structure
* `titanic.ipynb` — Jupyter notebook containing the full EDA, data preprocessing, and model training.
* `download.py` — Script to acquire or load the dataset.
* `titanic.csv` — The raw passenger dataset.

## 📊 Key Insights Found (Sample)
* **Gender:** Female passengers had a significantly higher survival rate than male passengers.
* **Class:** Passengers in 1st class (higher socio-economic status) were prioritized during evacuation.

## ⚙️ How to Run Locally
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Install dependencies:
   ```bash
   pip install pandas scikit-learn jupyter
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook titanic.ipynb
   ```

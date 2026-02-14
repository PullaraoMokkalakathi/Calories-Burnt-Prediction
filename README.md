# 🏋️‍♂️ Calories Burnt Prediction using Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/Matplotlib-31103A?style=for-the-badge&logo=matplotlib&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-3A91A1?style=for-the-badge" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

Predicting calories burnt during exercises using Machine Learning models for more accuracy than traditional formulas (Harris-Benedict & Mifflin-St. Jeor).

This project processes real fitness data, trains multiple regression models, and identifies the most accurate algorithm for calorie estimation.

## 📊 Project Overview

Traditional calorie estimation uses formulas based on age, gender, height, and weight but does not consider exercise intensity or duration realistically.

This ML-based system improves calorie prediction by learning from real workout data, considering:

* ✅ Age, weight, height

* ✅ Exercise type & duration

* ✅ Body metrics

* ✅ Physiological factors

## 🧾 Features

* 🔍 Data preprocessing & merging

* 📈 EDA & feature analysis

* 🤖 Multiple ML regression models

* 🎯 Model evaluation (MAE, RMSE, R²)

* 🌟 Best model identified: Random Forest

* 🧠 Superior prediction accuracy than formulas

## 📂 Folder Structure

Calories-Burnt-Prediction/
│── Calories_Burnt_Prediction.ipynb     # Model building & evaluation
│── Data_Merging.ipynb                  # Data cleaning & merging
│── calories.csv                        # Raw calories data
│── exercise.csv                        # Exercise dataset
│── merged_data.csv                     # Final preprocessed dataset
└── CBP_Presentation.pptx               # Project presentation

## 🤖 Machine Learning Models Used

| Model | R² Score | RMSE | MAE | 
 | ----- | ----- | ----- | ----- | 
| Linear Regression | 0.966 | 11.53 | 8.45 | 
| Decision Tree | 0.980 | 8.88 | 6.30 | 
| KNN | 0.993 | 5.13 | 3.73 | 
| **Random Forest ✅** | **0.998** | **2.92** | **1.80** | 

📌 **Random Forest** outperformed all models.

## 🧠 Traditional Formulas Referenced

* **Harris-Benedict Equation (1919)**

* **Mifflin-St Jeor Equation (1990)** — Modern improvement

These formulas don't account for real exercise duration & intensity, so ML gives better results ✅

## 🛠️ Tech Stack

| Category | Tools | 
 | ----- | ----- | 
| **Language** | Python | 
| **Libraries** | Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn | 
| **Platform** | Jupyter Notebook | 
| **Data Source** | Kaggle Fitness Dataset | 

## ⚙️ Installation

1. Clone the repository:

git clone https://github.com/AdithyaKuncham/Calories-Burnt-Prediction.git


2. Navigate to the project directory:

cd Calories-Burnt-Prediction


3. Install the required libraries:

pip install pandas numpy scikit-learn matplotlib seaborn notebook


4. Run Jupyter Notebook:

jupyter notebook


5. Open `Calories_Burnt_Prediction.ipynb` to see the main project.

## ✅ Outputs

* Built ML pipeline for calorie estimation

* 98%+ accuracy achieved

* Visualization of performance metrics

* Clear improvement over traditional formulas

## ⭐ Support

If you like this project, don't forget to ⭐ the repo!

## 📬 Contact

For queries or collaboration:
**Adithya Kuncham**

* 📧 **Email:** <adikuncham06@gmail.com>

* 🔗 **GitHub:** <https://github.com/AdithyaKuncham>

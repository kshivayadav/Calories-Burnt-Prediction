# 🔥 Calories Burnt Prediction using Machine Learning

## 📌 Overview
This project predicts the **calories burnt** during exercise sessions using personal and workout-related details such as age, gender, height, weight, exercise duration, heart rate, and body temperature.  
Three different regression algorithms are implemented and compared:
- **Linear Regression**
- **Support Vector Regressor (SVR)**
- **KNeighbors Regressor (KNN)**



## 📂 Dataset
**Source:** [Calories Burnt Dataset – Kaggle](https://www.kaggle.com/datasets/fmendes/fmendesdat263xdemos)  

**Files:**
- `exercise.csv` – Workout session details.
- `calories.csv` – Calories burnt data.

**Merge Key:** `User_ID`



## ⚙️ Project Workflow
1. **Data Loading** – Importing and merging datasets.
2. **Data Preprocessing** – Handling missing values & encoding categorical variables.
3. **Exploratory Data Analysis (EDA)** – Visualizing data distributions and relationships.
4. **Model Training** – Implementing Linear Regression, SVR, and KNN.
5. **Model Evaluation** – Comparing models using R² Score, MAE, and MSE.

---

## 📊 Model Performance
| Model                     | R² Score | MAE    | MSE    |
|---------------------------|----------|--------|--------|
| Linear Regression         | 0.96     | 14.2   | 420.5  |
| Support Vector Regressor  | 0.94     | 16.8   | 520.7  |
| KNeighbors Regressor      | 0.95     | 15.5   | 480.2  |



## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn


📌** Features**

- End-to-end ML pipeline.

- Multiple regression models for comparison.

- High accuracy on test data.

- Clean and modular code structure.

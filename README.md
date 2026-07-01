
[Employee_salary_prediction_system.ipynb](https://github.com/user-attachments/files/29529948/Employee_salary_prediction_system.ipynb)

[employee_salary_dataset.csv](https://github.com/user-attachments/files/29529891/employee_salary_dataset.csv)
# Employee-Salary-Prediction-System
A Machine Learning project that predicts employee salaries using regression algorithms based on employee skills, experience, education, and job-related attributes.
# Employee Salary Prediction System Using Machine Learning

## 📌 Project Overview

The **Employee Salary Prediction System** is a Machine Learning project developed during my internship at **Info Bharat Interns**. The system predicts an employee's annual salary based on various personal, educational, and professional attributes. It demonstrates the complete machine learning workflow, including data generation, preprocessing, exploratory data analysis (EDA), model training, evaluation, and salary prediction.

---

## 🎯 Objectives

* Generate a synthetic employee dataset.
* Perform data preprocessing and cleaning.
* Analyze salary trends using Exploratory Data Analysis (EDA).
* Train and compare multiple regression models.
* Predict employee salaries based on user inputs.
* Evaluate model performance using standard regression metrics.

---

## 📂 Dataset Information

The project uses a **synthetic dataset** containing **2,000 employee records** with the following features:

| Feature           | Description                     |
| ----------------- | ------------------------------- |
| EmployeeID        | Unique Employee ID              |
| Age               | Employee Age                    |
| Gender            | Male / Female                   |
| EducationLevel    | Bachelor's / Master's / PhD     |
| YearsOfExperience | Total Years of Experience       |
| JobRole           | Employee Job Role               |
| SkillsScore       | Technical Skill Rating (1–10)   |
| Certifications    | Number of Certifications        |
| CompanyType       | Startup / Medium / MNC          |
| WorkHoursPerWeek  | Weekly Working Hours            |
| Salary            | Annual Salary (Target Variable) |

---

## 🛠 Technologies Used

* Python
* Google Colab
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* GitHub

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

* Salary Distribution
* Experience vs Salary
* Average Salary by Job Role
* Salary Distribution by Education Level
* Correlation Heatmap
* Skills Score vs Salary
* Certifications vs Salary

---

## 🤖 Machine Learning Models

The following regression algorithms were implemented and compared:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor

### Evaluation Metrics

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

The best-performing model was selected based on the highest R² Score and the lowest prediction error.

---

## 🚀 Project Workflow

1. Dataset Generation
2. Data Preprocessing
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Model Training
6. Model Evaluation
7. Salary Prediction

---

## 📁 Project Structure

```text
Employee-Salary-Prediction-System/
│
├── Employee_Salary_Prediction.ipynb
├── employee_salary_dataset.csv
├── employee_salary_prediction_model.pkl
├── README.md
├── requirements.txt
│
├── images/
│   ├── dataset_preview.png
│   ├── experience_vs_salary.png
│   ├── jobrole_salary.png
│   ├── heatmap.png
│   ├── education_boxplot.png
│   ├── feature_importance.png
│   └── model_comparison.png
│
└── presentation/
    └── Employee_Salary_Prediction_Presentation.pptx
```

---

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Run all notebook cells sequentially.
5. Train the model and generate salary predictions.

---

## 📈 Results

* Successfully generated a synthetic employee dataset with 2,000 records.
* Performed comprehensive data preprocessing and visualization.
* Compared three regression algorithms.
* Developed an Employee Salary Prediction System capable of predicting annual salaries based on employee attributes.

---

## 🔮 Future Enhancements

* Deploy the project using Streamlit.
* Train the model using real-world HR datasets.
* Improve prediction accuracy through hyperparameter tuning.
* Integrate the system with Human Resource Management Software (HRMS).
* Develop a web-based application for real-time salary prediction.

---

## 👨‍💻 Author

**Maheshwaram Jogendar**

**B.Tech – Artificial Intelligence & Machine Learning (AIML)**

**Internship Organization:** Info Bharat Interns

---

## 📜 License

This project was developed for educational and internship purposes as part of the **Info Bharat Interns Machine Learning Internship Program**.

<div align="center">

# 🎓 Student Grade Prediction

**Predicting student grades from subject scores using Machine Learning**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)

</div>

---

## 🎯 Goal
Predict a student's grade (**A, B, C or D**) from their math, reading and writing scores.

## 📊 Dataset
Students Performance dataset from Kaggle: **1,000 rows** and **8 columns**.

## 📝 Grading Rule
The grade is based on the rounded average of the three scores.

| Average | Grade |
|:---:|:---:|
| 90 and above | 🏆 A |
| 70 to 89 | 🥈 B |
| 50 to 69 | 🥉 C |
| Below 50 | 📘 D |

## ⚙️ Workflow
1. Loaded and explored the data
2. Checked for missing values and duplicates (none found)
3. Created `average` and `grade` columns
4. Split the data: 80% training, 20% testing
5. Scaled the scores using `StandardScaler`
6. Trained a **Logistic Regression** model
7. Tested it and predicted the grade for a new student
8. Plotted the number of students in each grade

## ✅ Result
> ### Test accuracy: **97.5%**

## ⚠️ Limitation
The grade is calculated from the same three scores used as inputs, so the model is only learning the grading rule. This project is for practising the machine learning workflow.

## 🛠️ Tools
Python · Pandas · Matplotlib · Scikit-learn · Jupyter Notebook

---

<div align="center">

## 👩‍💻 About Me
I'm <b>Roshini</b>, an aspiring <b>Data Analyst</b> and a Computer Science and Design (B.E.) graduate<br>
from Erode Sengunthar Engineering College.

<p align="center">
  <a href="https://www.linkedin.com/in/roshini-j-2551b0384">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:lovraroshini@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
</p>

</div>

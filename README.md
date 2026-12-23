# Student Grade Prediction

## Goal
Predict a student's grade (A, B, C or D) from their math, reading and writing scores.

## Dataset
Students Performance dataset from Kaggle: 1,000 rows and 8 columns.

## Grading Rule
The grade is based on the rounded average of the three scores.

| Average | Grade |
|---|---|
| 90 and above | A |
| 70 to 89 | B |
| 50 to 69 | C |
| Below 50 | D |

## Steps
1. Loaded and explored the data
2. Checked for missing values and duplicates (none found)
3. Created `average` and `grade` columns
4. Split the data: 80% training, 20% testing
5. Scaled the scores using StandardScaler
6. Trained a Logistic Regression model
7. Tested it and predicted the grade for a new student
8. Plotted the number of students in each grade

## Result
Test accuracy: **97.5%**

## Limitation
The grade is calculated from the same three scores used as inputs, so the model is only learning the grading rule. This project is for practising the machine learning workflow.

## Tools
Python, Pandas, Matplotlib, Scikit-learn, Jupyter Notebook

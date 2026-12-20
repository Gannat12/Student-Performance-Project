# Student Performance Analysis and Machine Learning Project

## Project Overview
This project analyzes student performance data and uses Machine Learning models to predict mathematics scores and classify students as Pass or Fail.

## Dataset
The project uses the Students Performance dataset, containing 1000 student records and information about:
- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch Type
- Test Preparation Course
- Math, Reading, and Writing Scores

## Data Preprocessing
The following steps were performed:
- Checked the dataset for missing values and duplicates.
- Removed 2 duplicate records.
- Applied One-Hot Encoding to categorical features.
- Applied feature scaling where needed.
- Created a new feature called `language_average`, calculated from reading and writing scores.

## Machine Learning Models

### Regression
- Linear Regression
- Random Forest Regressor

### Classification
- Logistic Regression
- Decision Tree Classifier

## Model Evaluation Results

### Regression
- Linear Regression: R² = 0.88, RMSE = 5.41
- Random Forest Regressor: R² = 0.84, RMSE = 6.18

### Classification
- Logistic Regression: Accuracy = 93.5%
- Decision Tree Classifier: Accuracy = 91%

## Business Recommendations
1. Provide additional reading and writing support because both scores have a strong positive correlation with mathematics performance.
2. Identify students at risk of failing early using the classification model so teachers can provide support.
3. Create individual learning plans based on students' performance to improve their academic results.

## GUI and Saved Models
A Gradio-based prediction interface was developed to predict mathematics scores and classify students as Pass or Fail.

The trained models and preprocessing files were saved using Pickle and uploaded to this repository.

## Project Files
- `Student_Performance_Project (1).ipynb`: Complete Google Colab notebook.
- `StudentsPerformance.csv`: Original dataset.
cleaned_dataset.csv :Cleaned dataset after preprocessing
modified_dataset.csv :Modified dataset before cleaning
- `linear_regression.pkl`
- `random_forest_regressor.pkl`
- `logistic_regression.pkl`
- `decision_tree_classifier.pkl`
- `scaler.pkl`

## How to Run
1. Open the notebook using Google Colab.
2. Run the notebook cells in order.
3. Install the required Python libraries if needed.
4. Use the Gradio interface to make predictions.

## Tools and Libraries
Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Joblib, and Gradio.

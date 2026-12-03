# Predicting Student Dropout and Academic Success with Machine Learning

## Project Overview

This project investigates the application of supervised machine learning to predict student dropout and academic success in higher education. The aim is to identify students who may require additional academic or financial support.

The models predict three possible student outcomes: Dropout, Enrolled and Graduate.

## Dataset

The project uses the Predict Students' Dropout and Academic Success dataset from the UCI Machine Learning Repository.

- 4,424 student records
- 36 original input features
- 2 engineered features
- Multiclass classification
- Creative Commons Attribution 4.0 licence

Dataset source: https://doi.org/10.24432/C5MC89

## Technologies Used

- Python
- Jupyter Notebook
- Visual Studio Code
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models

- Baseline Classifier
- Logistic Regression
- Decision Tree
- Random Forest
- Tuned Random Forest

## Methodology

- Exploratory data analysis
- Data cleaning and preprocessing
- Feature engineering
- 80/20 stratified training and testing split
- Five-fold cross-validation
- Model training and comparison
- Hyperparameter tuning using GridSearchCV
- Feature importance analysis
- Early-warning model development

## Model Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Baseline | 49.9% | 0.222 |
| Logistic Regression | 72.5% | 0.689 |
| Decision Tree | 69.5% | 0.660 |
| Random Forest | 77.7% | 0.701 |
| Tuned Random Forest | 74.5% | 0.695 |

The tuned Random Forest was selected as the final model based on its cross-validation macro F1 score of 0.723.

The early-warning model achieved a test macro F1 score of 0.687 without using second-semester academic data.

## Key Findings

- Academic pass rates were among the most important predictive features.
- Tuition fee status was strongly associated with student dropout.
- Random Forest achieved the highest test accuracy.
- The Enrolled category was the most challenging outcome to predict.
- Early intervention may help universities provide targeted student support.

## How to Run the Project

1. Download or clone this repository.
2. Open the student-dropout-project folder in Visual Studio Code.
3. Install Python and the Jupyter extension.
4. Install the required Python libraries using the terminal:

`pip install pandas numpy matplotlib seaborn scikit-learn ipykernel`

5. Ensure the data.csv dataset is located inside the project folder.
6. Open student_dropout_model.ipynb.
7. Select the appropriate Python kernel.
8. Run all notebook cells in order.
9. Enter student information when prompted in the final prediction section.

## Limitations

The dataset originates from a single institution in Portugal. Therefore, the findings may not generalise to other universities. Class imbalance, potential demographic bias and the availability of academic data are additional limitations.

The predictions should support human decision-making rather than replace it.

## Academic Information

Module: CMP6202 – Artificial Intelligence and Machine Learning

Course: BSc (Hons) Computer Science

Academic Year: 2026–2027

## Author

Jibril Yusuf

## AI Acknowledgement

ChatGPT was used to assist with drafting and structuring this README documentation.

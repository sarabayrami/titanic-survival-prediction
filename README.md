# Titanic Survival Prediction

## Overview

This project uses Machine Learning classification algorithms to predict whether a passenger survived the Titanic disaster based on passenger information.

## Dataset

- Number of records: 891
- Number of columns: 12
- Target variable: `Survived`

The dataset includes features such as:

- Passenger Class
- Age
- Sex
- Number of Siblings and Spouses
- Number of Parents and Children
- Ticket Fare
- Embarkation Port

## Data Preprocessing

- Explored missing values
- Removed irrelevant identification columns
- Handled missing numerical values using median imputation
- Handled missing categorical values using most frequent imputation
- Scaled numerical features
- Encoded categorical features using OneHotEncoder
- Used Scikit-learn Pipelines
- Applied stratified train-test splitting

## Machine Learning Models

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC AUC
- Confusion Matrix

## Results

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 80.45% | 72.44% |
| Decision Tree | 76.54% | 65.57% |
| Random Forest | 81.56% | 74.42% |

Random Forest achieved the best performance among the tested models.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
titanic-survival-prediction/
│
├── README.md
├── titanic-survival-prediction.ipynb
└── titanic.csv
```

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Place `titanic.csv` in the project directory.
4. Open the notebook and run all cells.

```bash
pip install pandas scikit-learn matplotlib seaborn jupyter
```

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*
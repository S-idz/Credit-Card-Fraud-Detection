**Credit Card Fraud Detection**

Description-
This project develops a machine learning model to detect fraudulent credit card transactions. The primary goal is to build a robust system that can accurately identify fraudulent activity with high precision and recall, helping financial institutions prevent financial losses and protect customers.

The solution uses a Random Forest Classifier and a resampling technique called SMOTE to handle a severely imbalanced dataset, a common challenge in fraud detection. The project demonstrates a complete machine learning workflow, from data analysis and model training to evaluation and a plan for real-time deployment.

**Key Features**
-Data Analysis: Analyzed a large dataset of credit card transactions to understand feature distribution and class imbalance.

-Imbalanced Data Handling: Implemented SMOTE to oversample the minority class (fraudulent transactions), creating a balanced dataset for effective model training.

-Model Building: Developed a robust Random Forest Classifier to predict fraudulent transactions.

-Performance Evaluation: Used a classification report to evaluate the model's performance with key metrics like precision and recall, demonstrating a strong ability to identify fraud.

-Model Interpretability: Identified the most important features for fraud detection, providing insights into the model's decision-making process.

-Deployment Plan: Outlined a strategy for deploying the trained model as a real-time API.

**How to Run the Project**
To run this project, you will need to set up a Python environment with the required libraries and download the dataset.

Clone the Repository:
Bash

git clone https://github.com/S-idz/Credit-Card-Fraud-Detection.git
cd Credit-Card-Fraud-Detection
Install Dependencies:
You can install the necessary Python libraries using pip.

Bash

pip install pandas numpy scikit-learn imblearn matplotlib seaborn joblib
Download the Dataset:
The creditcard.csv file is not included in this repository due to GitHub's file size limits. You can download the dataset from Kaggle. Once downloaded, place the creditcard.csv file in the project's root directory.

**Run the Jupyter Notebook:**
Open the Main2.ipynb notebook in your Jupyter environment and run all the cells. The notebook contains the full code, analysis, and results.

**Results & Findings**
The Random Forest model, trained on resampled data, demonstrated strong performance on the imbalanced test set, achieving:

Precision: 87%

Recall: 80%

These scores show that the model is highly effective at identifying fraudulent transactions while keeping false alarms to a minimum. The feature importance analysis highlighted that V10, V4, and V14 were the most significant features for predicting fraud.

**Technologies Used**
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Imbalanced-learn
Joblib

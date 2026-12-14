🏭 Tata Steel – Machine Failure Prediction Using Machine Learning

An End-to-End Predictive Maintenance and Machine Learning Project

<p align="center">

Predict machine failure before it happens using sensor data and machine learning.






</p>

🚀 Live Application

Try the deployed machine failure prediction application:

👉 Open Tata Steel Machine Failure Prediction Dashboard

The application allows users to enter machine sensor readings and receive:

Machine operating condition.

Predicted machine failure probability.

Failure-risk classification.

Maintenance recommendation.

📌 1. Project Overview

Unexpected machine failures in manufacturing industries can cause production downtime, maintenance expenses, equipment damage, and operational inefficiencies.

Traditional maintenance approaches often rely on scheduled inspections or responding after equipment failure.

This project demonstrates how Machine Learning can support Predictive Maintenance by analyzing machine sensor readings and estimating the risk of machine failure.

A Random Forest classification model is trained using the publicly available AI4I 2020 Predictive Maintenance Dataset.

The trained model is integrated into an interactive Streamlit application and deployed on Streamlit Community Cloud.

Dataset disclaimer: This is a Tata Steel-inspired predictive maintenance case study. It uses the public AI4I 2020 synthetic dataset, not confidential or actual Tata Steel production records.

🎯 2. Project Objectives

Analyze machine sensor data to identify failure-related patterns.

Perform Exploratory Data Analysis (EDA).

Clean and preprocess the dataset.

Engineer meaningful machine-related features.

Handle imbalanced classification data.

Train and compare multiple Machine Learning algorithms.

Optimize model hyperparameters using cross-validation.

Optimize the classification threshold.

Evaluate model performance using classification metrics.

Develop an interactive prediction dashboard.

Deploy the application to the cloud.

📊 3. Dataset Information

Dataset: AI4I 2020 Predictive Maintenance Dataset

Source: UCI Machine Learning Repository

Download / View Dataset

Dataset characteristics:

Property

Description

Total records

10,000

Total original columns

14

Problem type

Binary Classification

Target variable

Machine failure

Normal operation

0

Machine failure

1

Important Sensor Features

Feature

Description

Type

Machine quality category (L, M, H)

Air temperature

Ambient air temperature (K)

Process temperature

Machine process temperature (K)

Rotational speed

Machine rotational speed (rpm)

Torque

Machine torque (Nm)

Tool wear

Tool wear duration (min)

🛠️ 4. Technologies Used

Technology

Purpose

Python

Programming language

Pandas

Data manipulation

NumPy

Numerical operations

Matplotlib

Data visualization

Seaborn

Statistical visualization

Scikit-learn

Machine Learning and preprocessing

XGBoost

Gradient boosting model

Random Forest

Final selected model

GridSearchCV

Hyperparameter tuning

RandomizedSearchCV

Hyperparameter optimization

Streamlit

Interactive web application

Joblib

Model serialization

GitHub

Version control and project hosting

Streamlit Community Cloud

Cloud deployment

🔍 5. Project Workflow

The project follows an end-to-end Machine Learning workflow.

Business problem definition.

Dataset collection and loading.

Exploratory Data Analysis.

Data cleaning and preprocessing.

Train-test splitting.

Feature engineering.

Feature selection using Mutual Information.

Model development.

Model evaluation.

Hyperparameter tuning using cross-validation.

Classification threshold optimization.

Final model selection.

Model serialization.

Prediction function development.

Interactive Streamlit dashboard development.

Cloud deployment.

⚙️ 6. Feature Engineering

Three additional features were engineered to capture machine operating relationships.

1. Temperature Difference

Process temperature minus air temperature.

2. Mechanical Power Proxy

Torque multiplied by rotational speed.

3. Torque-Wear Interaction

Torque multiplied by tool wear.

These engineered features help represent relationships between sensor measurements that may be useful for identifying machine failure patterns.

🤖 7. Machine Learning Models

Four classification algorithms were developed and compared:

Logistic Regression

Decision Tree

Random Forest

XGBoost

Model Comparison – Cross-Validation Average Precision

Model

Average Precision

Logistic Regression

0.486522

Decision Tree

0.867144

Random Forest

0.890078

XGBoost

0.863779

Selected Model: Random Forest Classifier

Random Forest achieved the highest five-fold cross-validation Average Precision among the four tuned algorithms.

🏆 8. Final Model Performance

The selected Random Forest model was evaluated on 2,000 test records.

Evaluation Metric

Score

Accuracy

99.15%

Precision

90.48%

Recall

83.82%

F1 Score

87.02%

Specificity

99.69%

PR-AUC

87.62%

Matthews Correlation Coefficient

0.8665

Confusion Matrix

Actual / Predicted

Normal

Failure

Normal

1,926

6

Failure

11

57

Interpretation

1,926 normal operating records were correctly classified.

57 actual machine failures were correctly detected.

6 normal records were incorrectly flagged as failures.

11 actual machine failures were missed.

The model achieved 83.82% recall for the machine failure class.

Recall is particularly important in predictive maintenance because missed failures may result in unexpected equipment downtime.

🎚️ 9. Classification Threshold Optimization

The default classification threshold of 0.50 was compared with an optimized threshold of approximately 0.4178.

Metric

Default 0.50

Optimized 0.4178

Precision

96.36%

90.48%

Recall

77.94%

83.82%

F1 Score

86.18%

87.02%

False Negatives

15

11

False Positives

2

6

The optimized threshold improved recall and reduced missed machine failures, with an increase in false alarms.

The threshold was selected using out-of-fold predictions on the training data and F2-score optimization.

🖥️ 10. Interactive Streamlit Dashboard

The trained model is integrated into an interactive web application.

Dashboard Features

Machine type selection.

Air temperature input.

Process temperature input.

Rotational speed input.

Torque input.

Tool wear input.

Machine failure probability prediction.

Machine condition classification.

Maintenance recommendations.

Model performance information.

Input validation.

Try the Application

👉 Launch Live Streamlit Dashboard

☁️ 11. Cloud Deployment

The application is deployed using Streamlit Community Cloud.

Deployment architecture:

User
  |
  v
Streamlit Dashboard
  |
  v
Machine Sensor Inputs
  |
  v
Feature Engineering
  |
  v
Saved Random Forest Model
  |
  v
Failure Probability
  |
  v
Optimized Threshold
  |
  v
Prediction and Maintenance Recommendation

📁 12. Project Structure

tata-steel-machine-failure-prediction/
│
├── app.py
│
├── tata_steel_machine_failure_model.joblib
│
├── requirements.txt
│
├── README.md
│
└── .gitignore

💻 13. Run the Project Locally

Step 1: Clone the repository

git clone https://github.com/YOUR_USERNAME/tata-steel-machine-failure-prediction.git

Step 2: Navigate to the project

cd tata-steel-machine-failure-prediction

Step 3: Create a virtual environment

python -m venv venv

Activate it:

Mac/Linux

source venv/bin/activate

Windows

venv\Scripts\activate

Step 4: Install dependencies

pip install -r requirements.txt

Step 5: Run the Streamlit application

streamlit run app.py

Open the local URL displayed in your terminal.

📈 14. Business Impact and Potential Applications

Predictive maintenance can help manufacturing organizations:

Identify potentially failing equipment earlier.

Prioritize machine inspections.

Reduce avoidable downtime.

Support maintenance planning.

Improve equipment monitoring.

Make data-driven maintenance decisions.

The prototype demonstrates the potential of Machine Learning for industrial predictive maintenance. Actual financial savings and operational improvements would require validation using real production data and maintenance records.

⚠️ 15. Limitations and Future Improvements

Current Limitations

The model uses a public synthetic dataset rather than real industrial sensor data.

The test dataset was used during earlier model comparisons and threshold evaluation, so it is not a completely untouched final benchmark.

The probability outputs have not been independently calibrated.

The application is an educational prototype, not a certified industrial safety system.

Future Improvements

Validate with real manufacturing sensor data.

Introduce time-series predictive models.

Implement model monitoring and drift detection.

Calibrate probability estimates.

Improve explainability using SHAP.

Add historical sensor trend visualization.

Integrate real-time IoT sensor streams.

Evaluate maintenance costs and operational benefits.

👨‍💻 16. Author

Chandra Akash Kiran

Machine Learning | Data Science | Python | Predictive Analytics | Generative AI

Project Links

Live Application: Streamlit Dashboard

GitHub Repository: Add your repository URL here.

⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

This project is developed for educational and portfolio purposes using the publicly available AI4I 2020 Predictive Maintenance Dataset.

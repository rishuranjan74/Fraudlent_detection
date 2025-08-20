### UPI Anomaly Detection Project

#### 📝 Project Description

This project demonstrates an end-to-end machine learning pipeline for detecting fraudulent transactions in a synthetic Unified Payments Interface (UPI) dataset. The project uses a **supervised learning** approach, leveraging a labeled `fraud_flag` column to train and evaluate a robust anomaly detection model.

#### 📊 Dataset & Methodology

The dataset used is a synthetic representation of UPI transactions, including features such as `timestamp`, `amount`, `user_id`, and `location`. Key steps in the project include:

1.  **Data Exploration and Preprocessing**: Initial analysis to understand data distribution and structure.
2.  **Feature Engineering**: Creation of new features that capture user behavior and temporal patterns to better distinguish normal from fraudulent transactions.
3.  **Model Training**: A **Random Forest Classifier** is trained on the preprocessed data to learn the patterns associated with fraudulent activity.
4.  **Performance Evaluation**: The model's effectiveness is assessed using a confusion matrix and various performance metrics crucial for imbalanced classification problems.

#### 📈 Key Outputs

The following outputs from the Jupyter notebook highlight the project's key findings and model performance.

##### Data Overview

A quick look at the dataset to understand its structure and features.

df.shape: (500000, 11)

##### Model Evaluation

The classification report and ROC AUC score demonstrate the high performance of the Random Forest model in detecting fraud.


              precision    recall  f1-score   support

           0       1.00      1.00      1.00     49904
           1       1.00      1.00      1.00     49904

    accuracy                           1.00     99808
   macro avg       1.00      1.00      1.00     99808
weighted avg       1.00      1.00      1.00     99808
```

This report indicates near-perfect precision and recall on both classes, which is expected with a well-engineered synthetic dataset.


`ROC AUC: 0.9992263675031308`

The **ROC AUC score** of 0.9992 confirms that the model is highly effective at distinguishing between fraudulent and normal transactions.

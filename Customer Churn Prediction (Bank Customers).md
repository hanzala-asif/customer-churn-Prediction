# Customer Churn Prediction (Bank Customers)

## Task Objective
This project aims to identify customers who are likely to leave a bank (churn) using their demographic and financial data. The primary objective is to build a machine learning model that can accurately predict customer churn and to understand the key factors that influence a customer's decision to exit the bank.

## Approach
1.  **Data Collection and Initial Exploration:** The `Churn_Modelling.csv` dataset was loaded and inspected for its structure, column types, and missing values.
2.  **Data Cleaning and Preparation:**
    *   Irrelevant columns such as `RowNumber`, `CustomerId`, and `Surname` were dropped.
    *   Categorical features (`Gender` and `Geography`) were encoded. `Gender` was transformed using Label Encoding, while `Geography` was converted using One-Hot Encoding to avoid introducing ordinal relationships.
3.  **Exploratory Data Analysis (EDA):**
    *   The distribution of the target variable (`Exited`) was analyzed to understand the churn rate.
    *   Visualizations (histograms, count plots, correlation heatmaps) were generated to explore relationships between features and the target variable.
4.  **Model Training:**
    *   The dataset was split into training and testing sets (80% train, 20% test) with stratification to maintain the proportion of churned customers.
    *   Numerical features were scaled using `StandardScaler`.
    *   A **Random Forest Classifier** was chosen for its robustness and ability to handle various data types and provide feature importance.
5.  **Model Evaluation:** The model's performance was assessed using standard classification metrics:
    *   Accuracy Score
    *   Confusion Matrix
    *   Classification Report (Precision, Recall, F1-Score)
6.  **Feature Importance Analysis:** The importance of each feature in predicting churn was extracted from the trained Random Forest model to identify the most influential factors.

## Results and Insights

### Model Performance
The Random Forest Classifier achieved an **accuracy of approximately 86%** on the test set, demonstrating its effectiveness in predicting customer churn.

### Key Drivers of Churn
Based on the feature importance analysis, the following factors were identified as significant influencers of customer churn:
*   **Age:** Older customers tend to have a higher propensity to churn.
*   **Number of Products (`NumOfProducts`):** Customers with a specific number of products (e.g., only one product) showed a higher likelihood of churning.
*   **Balance:** The customer's account balance also played a role, with certain balance ranges correlating with higher churn rates.
*   **Active Member Status (`IsActiveMember`):** Inactive members were significantly more likely to churn compared to active members.

### Recommendations
To mitigate customer churn, the bank should consider:
*   Developing targeted retention strategies for **older customer segments**.
*   Encouraging **inactive members** to engage more with the bank's services and products.
*   Analyzing product offerings to understand why customers with a certain number of products are more prone to leaving.

This analysis provides actionable insights for the bank to improve customer retention efforts.

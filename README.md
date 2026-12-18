<img width="2688" height="1512" alt="Gemini_Generated_Image_091386bb6547fa5e" src="https://github.com/user-attachments/assets/f750f92c-ff78-4526-943d-ac8a9f1cdaf1" />

# Loan Default Prediction and Risk Analysis Using Machine Learning

### An End-to-End Data Analytics Project Using Python and Microsoft Fabric

## Project Overview

This project explores the application of machine learning to loan risk assessment in the banking industry. The objective is to analyse borrower characteristics, identify patterns associated with loan outcomes and develop classification models that could support data-driven lending decisions.

Three machine learning models were developed and evaluated:

- Logistic Regression
- Random Forest Classifier
- Gradient-Boosted Trees (GBT) Classifier

The project covers the complete data analytics lifecycle, from exploratory data analysis and data preprocessing to machine learning, model evaluation, business recommendations and cloud-based data storage using Microsoft Fabric Lakehouse.

## Business Problem

Financial institutions face significant risks when assessing loan applications. Incorrect lending decisions can result in financial losses, missed business opportunities and inconsistent customer assessments.

This project investigates how machine learning can help financial institutions identify potentially high-risk loan applications and support more informed lending decisions.

## Project Objectives

- Explore and understand borrower and financial characteristics.
- Identify patterns and relationships associated with loan status.
- Clean and preprocess the dataset for machine learning.
- Train and evaluate three classification models.
- Compare model performance using accuracy and confusion matrices.
- Identify the most suitable predictive model.
- Store prediction results in Microsoft Fabric Lakehouse.
- Provide actionable business insights and recommendations.

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Data analysis and machine learning |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Machine learning and model evaluation |
| Apache Spark | Distributed data processing |
| PySpark | Spark DataFrame operations |
| Microsoft Fabric | Cloud-based analytics platform |
| Delta Lake | Persistent table storage |
| SQL | Data querying and verification |

## Dataset Overview

The dataset contains approximately 45,000 loan application records and 14 variables representing borrower characteristics, financial information and loan outcomes.

| Feature | Description |
|---|---|
| person_age | Age of the borrower |
| person_gender | Gender of the borrower |
| person_education | Educational attainment |
| person_income | Annual income |
| person_emp_exp | Years of employment experience |
| person_home_ownership | Home ownership status |
| loan_amnt | Requested loan amount |
| loan_intent | Purpose of the loan |
| loan_int_rate | Loan interest rate |
| loan_percent_income | Loan amount relative to income |
| cb_person_cred_hist_length | Length of credit history |
| credit_score | Borrower's credit score |
| previous_loan_defaults_on_file | Previous loan default history |
| loan_status | Target classification variable |

The project follows the assignment's interpretation of Class 0 as approved or non-default and Class 1 as default or rejected. The precise distinction between loan rejection and actual repayment default requires confirmation before real-world implementation.

## Project Workflow

1. Data collection and loading
2. Dataset exploration
3. Data quality assessment
4. Exploratory data analysis
5. Correlation analysis
6. Data cleaning and preprocessing
7. Machine learning model training
8. Model evaluation
9. Model comparison
10. Microsoft Fabric Lakehouse integration
11. Business insights and conclusion

## Exploratory Data Analysis

### Loan Amount Distribution

![Loan Amount Distribution](distribution-of-loan-amounts.jpg)

The distribution of loan amounts was positively skewed, with most borrowers requesting smaller to moderate loan amounts and fewer borrowers requesting larger amounts.

This indicates that larger loan applications represent a smaller proportion of the dataset.

### Credit Score Distribution

![Credit Score Distribution](distribution-of-credit-score.jpg)

Credit scores were primarily concentrated between 600 and 700, with relatively fewer observations at the extreme ends of the distribution.

### Loan Status Distribution

![Loan Status Distribution](distribution-of-loan-status.jpg)

The dataset demonstrated class imbalance:

| Loan Status | Approximate Proportion |
|---|---:|
| Class 0 | 77.8% |
| Class 1 | 22.2% |

This finding highlights the importance of evaluating classification performance beyond accuracy alone.

### Correlation Analysis

![Correlation Analysis](correlation-matrix.jpg)

| Feature | Correlation with Loan Status |
|---|---:|
| Loan-to-income ratio | 0.38 |
| Loan interest rate | 0.33 |
| Personal income | -0.14 |
| Loan amount | 0.11 |
| Credit score | -0.01 |

Loan-to-income ratio and interest rate demonstrated the strongest positive linear correlations with loan status among the numerical variables examined.

Strong correlations were also observed between age, employment experience and credit history length, indicating potential multicollinearity.

Correlation does not establish causation, and additional nonlinear relationships may exist within the dataset.

## Data Preprocessing

The dataset was prepared for machine learning through the following processes:

- Assessment of missing values and inconsistent records.
- Encoding of categorical variables.
- Separation of independent features and the target variable.
- Division of the dataset into training and testing sets.
- Preparation of data for classification models.

The models were evaluated using the same testing observations to ensure a consistent comparison.

## Machine Learning Models

### Logistic Regression

Logistic Regression was selected as the baseline model because of its simplicity, interpretability and suitability for binary classification.

### Random Forest Classifier

Random Forest was implemented to capture nonlinear relationships and interactions between borrower characteristics by combining multiple decision trees.

### Gradient-Boosted Trees Classifier

GBT was selected as the additional classification model because of its sequential learning approach, where each new tree attempts to improve the predictions of the existing model.

## Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- False positives
- False negatives

Considering the class imbalance, particular attention was given to Class 1 recall and false negatives.

## Model Performance Comparison

![Model Performance Comparison](model-performance.jpg)

![Model Accuracy Comparison](model-accuracy-comparison.jpg)

![Model Misclassification Comparison](model-misclassification-comparison.jpg)

The final reported evaluation results were:

| Metric | Logistic Regression | Random Forest | GBT Classifier |
|---|---:|---:|---:|
| Accuracy | 89.94% | 92.92% | **93.37%** |
| Class 1 Recall | 74.80% | 76.85% | **79.45%** |
| False Positives | 401 | **174** | 186 |
| False Negatives | 504 | 463 | **411** |

### Best-Performing Model: Gradient-Boosted Trees

The GBT Classifier demonstrated the strongest overall performance, achieving the highest accuracy and Class 1 recall while producing the fewest false negatives.

Compared with Logistic Regression, GBT reduced missed Class 1 cases by approximately 18.45%.

Compared with Random Forest, GBT reduced missed Class 1 cases by approximately 11.23%.

Although Random Forest produced fewer false positives, GBT demonstrated a stronger ability to identify Class 1 observations.

## Microsoft Fabric Lakehouse Integration

The final Actual vs Predicted results were prepared for storage in Microsoft Fabric Lakehouse.

The integration process included:

1. Creating a Pandas DataFrame containing actual and predicted loan statuses.
2. Converting the Pandas DataFrame into a Spark DataFrame.
3. Creating a temporary Spark SQL view.
4. Saving the results as a persistent Delta table.
5. Verifying the saved table and record count.

Lakehouse: `Mission_ready_data_lakehouse`

Team table: `PT_Group_2_Mission6_Table`

This integration enables prediction results to be accessed for future analysis, SQL queries, reporting and potential Power BI integration.

## Key Business Insights

- Loan affordability and interest rates showed notable relationships with loan outcomes.
- Ensemble learning models demonstrated stronger predictive performance than the Logistic Regression baseline.
- GBT identified more Class 1 observations and produced fewer missed cases.
- Accuracy alone is insufficient when evaluating imbalanced classification datasets.
- Machine learning could help loan officers prioritise applications requiring further investigation.

## Business Recommendations

The GBT Classifier could potentially support financial institutions by:

- Improving credit risk assessment.
- Identifying potentially high-risk applications.
- Reducing potential financial losses associated with missed defaults.
- Supporting more consistent lending assessments.
- Improving operational efficiency.
- Providing data-driven insights to loan officers.

The model should be used as a decision-support tool rather than an automated replacement for professional judgement.

## Project Limitations

- The dataset contains class imbalance.
- The precise definition of the target variable requires confirmation.
- Model performance may vary when applied to real-world banking data.
- Predictive relationships do not establish causation.
- Further fairness and bias assessments are required.
- Financial benefits have not been quantified using actual banking costs.

## Future Improvements

- Cross-validation and hyperparameter tuning.
- Classification threshold optimisation.
- Class imbalance treatment.
- Feature importance and model explainability analysis.
- Fairness and bias assessment.
- Model performance monitoring.
- Power BI dashboard development.

## Conclusion

The GBT Classifier demonstrated the strongest overall predictive performance among the three evaluated models, achieving a reported accuracy of 93.37% and a Class 1 recall of 79.45%.

The results demonstrate the potential of machine learning to support credit risk assessment and data-driven decision-making within the banking industry.

The integration of Microsoft Fabric Lakehouse further demonstrates how machine learning outputs can be incorporated into a modern cloud-based analytics workflow.

Before real-world implementation, further validation, fairness assessment and confirmation of the target variable are necessary.

## Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Statistical interpretation
- Data visualisation
- Machine learning classification
- Model performance evaluation
- Business analysis
- Python programming
- Apache Spark and SQL
- Microsoft Fabric Lakehouse
- Data storytelling

## About the Author

**Lou Buzmion**

Data Analyst | Career Changer | Excel | SQL | BI | Python | Machine Learning

With approximately a decade of experience in warehouse operations, I am transitioning into data analytics and developing practical skills in data analysis, business intelligence, machine learning and cloud-based analytics.

This project demonstrates my ability to apply analytical techniques to business problems, interpret results and communicate actionable insights.


![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-117865)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Classification-blue)

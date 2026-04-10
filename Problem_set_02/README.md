# Bank Term Deposit Prediction using Logistic Regression

## Problem Statement  
Predict whether a customer will subscribe to a term deposit using Logistic Regression based on banking and demographic data.

## Dataset  
Bank Marketing dataset with 17 attributes including age, job, marital status, balance, loan status, and campaign details. Target: subscription (yes/no).

## Methodology  
- Loaded dataset using pandas  
- Converted target (yes → 1, no → 0)  
- Encoded categorical variables  
- Train-test split (80/20, stratified)  
- Feature scaling using StandardScaler  
- SMOTE applied for class imbalance  
- Logistic Regression model trained with class_weight='balanced'  
- Probability threshold set to 0.55  

## Evaluation  
- Accuracy score  
- Confusion matrix  
- Classification report  
- ROC curve and AUC score  

## Results
Accuracy: 83%  
SMOTE and threshold tuning improved model performance. 
ROC curve shows good class separation.

## Visualizations  
- Confusion matrix heatmap  
- ROC curve  

## Conclusion  
Logistic Regression with proper preprocessing gives a strong baseline for predicting term deposit subscription.

## Future Work  
- Try advanced models (Random Forest, XGBoost)  
- Feature selection  
- Hyperparameter tuning  
- Cross-validation
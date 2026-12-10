# ORAL B 2027 Store Selection
LUISS group project X ORAL B 

From 480 Italian stores which ones should ORAL B activate in 2027? 
We used the results of 170 stores from the 2026 campaign to predict which stores will succeed, and built a supply and marketing plan for each one.

## Business logic
A campaign costs €1.5k, and a success brings €2.5k in sales. A store is worth activating when its chance of success is **60% or higher**.

## What we did
1. Prepared the store data and added ISTAT region borders
2. Grouped stores into clusters and personas (k-Means)
3. Compared logistic regression, decision tree and random forest with 10-fold cross-validation to avoid overfitting
4. Scored all 480 stores with the final random forest
5. Created a message and channel for each store, and exported the results to Power BI

## Results
- **Random forest: 88.8% accuracy**
- **Activate 293 stores**, for about **€257k expected profit**, against €15k in 2026
- Distance from a dentist is the biggest driver: **93%** of stores near a dentist succeeded, against **13%** of those far away

## Files
- ORAL B KNIME WORKFLOW.knwf
-  ORAL B Presentation PDF

Input data is no included due to it being confidential company data

## Tools

KNIME - Machine learning - Power BI - Canva


  

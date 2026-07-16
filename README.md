# Superstore---Kaggle-Project

**Summary

What I did:

-Loaded Superstore data from kaggle (9994 customers, 25 columns).
-Cleaned data — no duplicates, no missing value, fixed outliers and wrong data types.
-Explored distributions and relationships using charts.
-Applied stats normal test to identify normal data or not normal data.
-Applied pearsonr and p_value to identify relationship is real or coincidence.
-Moved to Feature and Target selection to apply feature scaling before Model Selection.
-Applied Linear Regression model and review the r2_score and rmse.
-Applied Random forest regressor model and used feature importance to identify which feature impacted most.

Key finding: 

In EDA: In Discount segment, above 20% discount affects the Profit Margin. In Sub-category segment, Office supplies underperforms the most. In Sub-category segment, Top 2 underperformers are Binders and Appliances, but Appliances are not affected by discount.

In Stats: Used Normaltest to identify the data is normal data. Used Pearsonr to identify Discount and profit margin (r=-0.798, p=0.0000) are having a strong negative relationship.

In ML: Used Random forest model, which scores 74% which is great than Linear Regression model. Used feature importance and found Discount is impacted 91% on Profit margin.

Stats used: Normaltest,Pearsonr (Stats) Model used: Linear Regression,Random Forest Regressor (Scikit-learn) Evaluation metric: r2_score, rmse Dataset: Superstore - Kaggle

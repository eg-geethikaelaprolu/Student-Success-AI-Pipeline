# Student Success AI Pipeline

A demonstration of the ML pipeline I built at Fort Hays State University 
to support student retention, at-risk identification, and enrollment planning.

## What it does

Three models working together:

- **Enrollment forecasting** — ARIMA time series model predicting next-term 
  headcount by program and cohort
- **At-risk flagging** — XGBoost and Logistic Regression running in parallel 
  to identify students showing early warning signs (grade drops, disengagement, 
  financial holds)
- **Retention prediction** — XGBoost predicting likelihood of re-enrollment, 
  with SHAP explainability so advisors understand why a student is flagged

## Data

All data in this notebook is synthetic. No real student records are used 
or referenced. In production, data was ingested from Workday, Helio, 
Blackboard, and Qualtrics via ETL pipelines into a central data warehouse.

## Stack

Python, scikit-learn, statsmodels, XGBoost, SHAP, pandas

## Context

Built as a work sample, 
showing how this pipeline would translate onto Microsoft Fabric, Dataverse, 
Azure AI Foundry, and Copilot Studio.

# Loan Default Prediction – Model Comparison

This project compares multiple machine learning models to predict customer default risk, with a focus on minimizing false negatives and evaluating real-world usability.

## Models Evaluated

- Logistic Regression  
- Random Forest  
- Gradient Boosting  

## Key Findings

- Logistic Regression achieved the highest AUC (~0.94) with a stable threshold (~0.42)
- Gradient Boosting achieved similar AUC (~0.93) but required an extremely low threshold (~0.001), leading to higher false positives
- Random Forest showed lower recall (~0.71), missing more defaulters

## Key Insight

AUC measures ranking, not usability.

Although Gradient Boosting ranked customers well, its probability outputs were poorly calibrated, making it less practical for decision-making.

Logistic Regression provided more stable and interpretable outputs, making it more suitable for real-world applications.

## Business Application

The model can be used to classify customers into:

- High risk → manual review  
- Medium risk → additional checks  
- Low risk → auto-approval  

## Conclusion

A model with stable probability outputs and usable thresholds is more valuable than a more complex model with similar AUC but unstable decision behavior.

## Notebook

See the full analysis here:
`loan-default-prediction.ipynb`

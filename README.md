
# Customer Churn Prediction using Artificial Neural Network (ANN)

This project predicts whether a customer is likely to churn (leave the service) using an Artificial Neural Network. The dataset used is the Telco Customer Churn Dataset. The focus of this model is to identify high-risk customers early and provide interpretability using SHAP values.

## Objective

Customer churn directly impacts business revenue. The goal of this model is to identify customers likely to churn, enabling proactive intervention strategies. This model prioritizes recall on the churn class, which is essential for capturing customers at risk.

## Model Information

- Model Type: Artificial Neural Network (ANN)
- Framework: TensorFlow / Keras
- Loss Function: Binary Crossentropy
- Class Handling: Class Weighting to address imbalance
- Explainability: SHAP for interpreting predictions

## Performance Metrics

| Metric | Score |
|--------|-------|
| Accuracy | 74% |
| Recall (Churn Class) | 79% |

Recall is a key metric here because it measures how effectively the model identifies customers who are likely to churn.

## SHAP Insights

The SHAP (SHapley Additive exPlanations) method was used to interpret the model. Insights include:

- Customers with month-to-month contracts are more likely to churn.
- Higher monthly charges correlate with higher churn.
- Lack of support services increases churn risk.
- Customers with lower tenure are more likely to churn.

These insights can guide business strategies for proactive retention.

## Workflow

1. Data Loading and Cleaning
2. Data Preprocessing (Encoding and Scaling)
3. Model Training with Class Weighting
4. Evaluation (Focusing on Recall)
5. SHAP Analysis for Interpretability

## Technologies Used

- Python
- Pandas, NumPy
- Scikit-Learn
- TensorFlow / Keras
- SHAP
- Matplotlib, Seaborn



## Future Enhancements

- Deploy using Streamlit or FastAPI
- Add recommendation engine for customer retention strategies
- Model comparison with XGBoost / LightGBM

## Contact

If you'd like to discuss improvements or collaborations, feel free to reach out!


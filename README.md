# AI-Based Loan Approval Decision Support System

An AI-powered loan approval system that combines **rule-based reasoning**, **Bayesian inference**, **Best-First Search**, and a **Random Forest classifier** for accurate and transparent loan predictions.

## Features

* Rule-based expert system for quick decisions
* Bayesian probability analysis for uncertain cases
* Best-First Search for applicant ranking
* Random Forest model with 82.1% accuracy
* Hybrid ensemble decision-making
* Ethical bias and fairness analysis
* Full audit trail with confidence scores

## Dataset

* **Source:** Kaggle Loan Prediction Dataset
* **Records:** 614 applicants
* **Target:** Loan_Status (Approved/Rejected)
* **Key Features:** Credit History, Income, Loan Amount, EMI, Property Area

## Workflow

```text
Data Preprocessing
        ↓
Rule Engine
        ↓
Bayesian Reasoning
        ↓
Best-First Search
        ↓
Random Forest Classifier
        ↓
Hybrid Decision + Ethical Audit
```

## Results

| Metric    | Random Forest |
| --------- | ------------- |
| Accuracy  | 82.1%         |
| Precision | 84.6%         |
| Recall    | 91.8%         |
| F1-Score  | 88.0%         |
| ROC-AUC   | 0.893         |

## Technologies

Python, Scikit-Learn, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Future Improvements

* SHAP explainability
* XGBoost and LightGBM integration
* Flask/FastAPI deployment
* Real-time prediction support

## License

Licensed under the MIT License.

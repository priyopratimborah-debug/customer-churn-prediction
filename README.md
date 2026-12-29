# Customer Churn Prediction using Machine Learning

A Logistic Regression classification project that predicts whether a customer is likely to leave a service based on customer demographics, subscription details and usage patterns.

## Project overview

- **Problem:** Identify potential churn cases using historical customer information.
- **Task:** Binary classification (0 = No churn, 1 = Churn).
- **Dataset:** 64,374 records; 12 original columns; 10 input features after removing CustomerID and the target.
- **Model:** Logistic Regression using scikit-learn.
- **Evaluation:** Stratified 80/20 holdout split, random state 42.

## Workflow

1. Load and inspect customer data.
2. Remove CustomerID; separate input features and target.
3. Split into training (51,499) and test (12,875) records.
4. Learn categorical encoding on training data only.
5. Fit StandardScaler on training data only.
6. Train Logistic Regression and evaluate the holdout predictions.
7. Predict churn for two illustrative customer profiles.

## Verified results

| Metric | Score |
| --- | ---: |
| Accuracy | 82.57% |
| Precision (churn) | 81.23% |
| Recall (churn) | 82.19% |
| F1-score (churn) | 81.71% |

The corrected notebook was executed with the supplied dataset and reproduced the original confusion matrix. Of 12,875 test records, 10,631 were classified correctly. The model missed 1,086 churn cases and incorrectly flagged 1,158 retained customers.

![Confusion matrix for the holdout split](results/confusion_matrix.png)

## Dataset

The dataset contains age, gender, tenure, usage frequency, support calls, payment delay, subscription type, contract length, total spend, last interaction, CustomerID and Churn. No missing values were detected in the supplied file. There are 33,881 retained customers and 30,493 churned customers.

**The raw dataset is not distributed with this repository.** See [dataset setup and provenance](dataset/README.md) for the required filename, possible source, and limitations. The filename suggests this may be a pre-existing test partition. The reported results are from a new internal split of that file, not validation against an independent official test set.

## Run in Google Colab

1. Download or open `customer_churn_prediction.ipynb` in Google Colab.
2. To reproduce the verified package versions, run `%pip install pandas==2.2.3 numpy==2.3.5 matplotlib==3.10.8 seaborn==0.13.2 scikit-learn==1.8.0` in a separate first cell and restart the runtime if prompted. Alternatively, try the preinstalled libraries.
3. Upload your authorized copy of `customer_churn_dataset-testing-master.csv.zip` using Colab's Files panel.
4. Select Runtime → Run all. The notebook creates the confusion matrix image in `results/`.

## Run locally

Use Python 3.12 (verified), then open a terminal in this repository folder:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

Place the authorized dataset ZIP inside `dataset/`, open the notebook and run cells from top to bottom.

## Repository structure

```text
customer-churn-prediction/
├── customer_churn_prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── dataset/
│   └── README.md
└── results/
    ├── confusion_matrix.png
    └── metrics.json
```

## Limitations and future improvements

- Integer label encoding preserves the original baseline but can impose artificial ordering on nominal categories. Compare one-hot encoding in a future experiment.
- The data source and usage rights are not verified. Do not redistribute the raw data until permission is confirmed.
- Obtain the original training partition and evaluate on independent data before making generalization claims.
- Compare other models using cross-validation; assess ROC-AUC, precision-recall, probability calibration and subgroup performance.
- This educational model is not a production decision system.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Google Colab

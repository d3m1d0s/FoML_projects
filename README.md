# FoML Projects

Semester projects for Fundamentals of Machine Learning (Jan Platoš) at VŠB-TUO, winter 2026/27.
Author: Demid Ostiakov (OST0059)

| Part | Topic | Dataset | Notebook | Status |
|---|---|---|---|---|
| 1 | Exploratory and cluster analysis | [Credit Card Customers](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers) | [bankchurners_eda_clustering.ipynb](project_1/bankchurners_eda_clustering.ipynb) | done |
| 2 | Classification | [Bank Account Fraud (NeurIPS 2022)](https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022) | [bank_fraud_classification.ipynb](project_2/bank_fraud_classification.ipynb) | done |

## Part 1: Credit Card Customers

An exploratory analysis of 10,127 credit card customers, followed by a segmentation by behaviour with k-means and hierarchical clustering (Ward linkage). Demographics and churn are left out of the clustering and used only to describe the result. The main segmentation, from k-means, has four clusters:

- Heavy users of a small limit
- Low users of a large limit
- High spenders with few products
- Customers with low and declining activity, 42% of whom closed their account, against 16% of all customers

Hierarchical clustering confirms the high spenders and the low-activity customers, and splitting its clusters into their sub-groups shows where the churn is concentrated. Among the top spenders, for example, a group of 213 customers left almost entirely (86%), while the 667 most active ones hardly left at all (2%).

All details are in the notebook, which can also be opened in [Google Colab](https://colab.research.google.com/github/d3m1d0s/FoML_projects/blob/main/project_1/bankchurners_eda_clustering.ipynb).

Tools: Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib and Seaborn.

## Part 2: Bank Account Fraud

A classification of 1,000,000 applications to open a bank account, of which 1.1% are fraudulent. The data are `Base.csv` from the Bank Account Fraud dataset suite, synthetic data generated from a real fraud detection dataset. A bank can only afford to flag a limited share of its honest customers, so the models are compared by the recall at a 5% false positive rate, the metric of the dataset's authors: the share of frauds caught when 5% of the legitimate applications are flagged.

The evaluation follows how a bank would use the model: it learns from past applications and judges new ones. Months 0 to 5 are the development data, and months 6 and 7 are the test set, used once at the end. Inside the development months, every model is trained on the earlier months and judged on month 3, 4 or 5, and each of these three folds is repeated on five sub-folds to see how much of a result is chance. Scaling is learned on the training months of each fold only. Missing values are stored as -1 or as negative amounts and carry information about fraud, so every application is kept and the missing values are marked in their own columns.

| Model | Recall at 5% FPR, mean of the three validation months |
|---|---|
| Dummy (same score for all) | 0.00% |
| Random ranking | 3.95% |
| Ranking by the bank's own risk score | 21.30% |
| Plain logistic regression | 53.20% |
| Logistic regression with class weights and a column for credit limits of 1900 or more | 53.96% |
| Random forest | 53.68% |
| Gradient boosting, settings chosen by hand | 55.57% |
| Gradient boosting, tuned with Optuna | 56.35% |

The tuned model stayed ahead of the one set by hand in every validation month on the sub-folds as well. On the test months, it finds 54.52% of the frauds at 5% FPR, below its validation result but close to the 54.85% on a held-back tenth of the development data. With the threshold set on the development data, it catches 58.27% of the frauds but flags 5.86% of the legitimate applications instead of 5%, so a bank would have to watch this share and set the threshold again on recent months.

The error analysis with permutation importance shows that the model relies most on the housing status and the operating system of the device. A legitimate applicant of 50 or older is flagged almost three times as often as a younger one, 12.87% against 4.50%. Shuffling the age column itself changes the recall very little, so the gap comes from other columns that go together with age.

All details are in the notebook, which can also be opened in [Google Colab](https://colab.research.google.com/github/d3m1d0s/FoML_projects/blob/main/project_2/bank_fraud_classification.ipynb). Slow results are saved on Google Drive, so later runs load them instead of training everything again.

Tools: Python, pandas, NumPy, scikit-learn, Optuna, Matplotlib and Seaborn.

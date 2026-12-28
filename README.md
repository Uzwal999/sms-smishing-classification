# SMS Smishing Classification

Sorts SMS messages into three classes: **ham** (normal), **spam** (unwanted advertising) and **smishing** (SMS phishing).

Coursework for CC6057NI Applied Machine Learning, Islington College / London Metropolitan University.

## Contents

| Path | What it is |
| --- | --- |
| `SMS_Smishing_Classification.ipynb` | Data cleaning, exploration, models, evaluation and LIME explanations |
| `data/Dataset_5971.csv` | The dataset, unmodified |
| `figures/` | Charts and result tables saved by the notebook |

## Models

- TF-IDF with Multinomial Naive Bayes (baseline)
- TF-IDF with Logistic Regression
- DistilBERT, fine-tuned (code included, results not yet reported)

## Test-set results so far

| Model | Accuracy | Macro-F1 | F1 ham | F1 spam | F1 smishing |
| --- | --- | --- | --- | --- | --- |
| Naive Bayes | 0.968 | 0.891 | 0.991 | 0.810 | 0.872 |
| Logistic Regression | 0.971 | 0.903 | 0.993 | 0.830 | 0.887 |

## How to run

1. `pip install -r requirements.txt`
2. Open the notebook in Jupyter and run all cells.

The DistilBERT section needs a GPU and is skipped without one. On Google Colab, choose a T4 GPU and upload `data/Dataset_5971.csv` when asked.

## Dataset

Mishra, S. and Soni, D. (2022) *SMS Phishing Dataset for Machine Learning and Pattern Recognition*, Mendeley Data, V1, doi: [10.17632/f45bkkt8pr.1](https://doi.org/10.17632/f45bkkt8pr.1). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The messages are real spam and scam texts. Some contain offensive language, phone numbers and links. Do not call the numbers or open the links.

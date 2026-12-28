# SMS Smishing Classification Using Machine Learning and DistilBERT

Sorts SMS messages into three classes: **ham** (normal), **spam** (unwanted advertising) and **smishing** (SMS phishing).

Coursework for CC6057NI Applied Machine Learning, Islington College / London Metropolitan University.

## Contents

| Path | What it is |
| --- | --- |
| `SMS_Smishing_Classification.ipynb` | Data cleaning, exploration, models, evaluation and LIME explanations |
| `data/Dataset_5971.csv` | The dataset, unmodified |
| `figures/` | Charts and result tables from the notebook, plus the three report diagrams |
| `requirements.txt` | Package versions used for the Colab run |

## Models

- TF-IDF with Multinomial Naive Bayes (baseline)
- TF-IDF with Logistic Regression
- DistilBERT, fine-tuned (one run on a Colab T4 GPU, stopped after 3 epochs, epoch 2 kept)

## Status

| Part | Status |
| --- | --- |
| Cleaning, exploration, preprocessing, TF-IDF | Done |
| Naive Bayes and Logistic Regression | Trained and tuned on the validation set |
| DistilBERT | One training run done |
| Model comparison, LIME interpretation, ethics, conclusions | Milestone 2 |

## Validation macro-F1 (used to choose settings)

| Model | Best setting | Macro-F1 |
| --- | --- | --- |
| Naive Bayes | alpha = 0.1 | 0.898 |
| Logistic Regression | C = 5 | 0.900 |
| DistilBERT | epoch 2 | 0.913 |

## Test-set results so far

One run each, seed 42. The gaps are small, so they do not show a clear winner.

| Model | Accuracy | Macro-F1 | F1 ham | F1 spam | F1 smishing |
| --- | --- | --- | --- | --- | --- |
| Naive Bayes | 0.968 | 0.891 | 0.991 | 0.810 | 0.872 |
| Logistic Regression | 0.971 | 0.903 | 0.993 | 0.830 | 0.887 |
| DistilBERT | 0.969 | 0.891 | 0.994 | 0.794 | 0.886 |

## How to run

1. `pip install -r requirements.txt`
2. Open the notebook in Jupyter and run all cells.

The DistilBERT section needs a GPU and is skipped without one. On Google Colab, choose a T4 GPU and run all cells. The notebook downloads the dataset from this repository if it is not there.

## Dataset

Mishra, S. and Soni, D. (2022) *SMS Phishing Dataset for Machine Learning and Pattern Recognition*, Mendeley Data, V1, doi: [10.17632/f45bkkt8pr.1](https://doi.org/10.17632/f45bkkt8pr.1). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The messages are real spam and scam texts. Some contain offensive language, phone numbers and links. Do not call the numbers or open the links.

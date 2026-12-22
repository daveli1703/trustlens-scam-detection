# TrustLens scam detection tests

Two small feasibility tests for TrustLens, a student project proposal about explainable scam warnings for Vietnamese messages. They compare a fixed list of risky phrases with a simple text classifier (character TF-IDF and logistic regression).

These tests do not show that TrustLens works in real life. Do not use them to decide whether a message is safe.

## Notebooks

| Notebook | Question |
|---|---|
| `TrustLens_Small_Test.ipynb` | Can a simple classifier spot scams better than a phrase list? |
| `TrustLens_Real_SMS_Test.ipynb` | Does a classifier trained on public SMS data also work on student situations? |

## Results so far

| Test | Method | Spam or scams caught | Genuine wrongly flagged |
|---|---|---|---|
| 50 fictional pairs | Phrase list | 22 of 50 (44%) | 5 of 50 (10%) |
| 50 fictional pairs | Classifier trained on the other pairs | 35 of 50 (70%) | 10 of 50 (20%) |
| 50 fictional pairs | Same classifier, cutoff chosen to limit false alarms | 25 of 50 (50%) | 5 of 50 (10%) |
| Public SMS data | Classifier | 501 of 530 (95%) | 115 of 1,270 (9%) |
| 50 fictional pairs | Classifier trained on public SMS data | 40 of 50 (80%) | 39 of 50 (78%) |

## Limits

- **All 100 test messages and the phrase list were written by AI**, so this is not an independent test.
- The public dataset's "scam" label also covers ordinary spam, and some of its labels look wrong.
- The notebooks list further limits beside each result.

## Run it

```
pip install notebook scikit-learn pandas numpy scipy matplotlib openpyxl
```

The saved results came from Python 3.13 and scikit-learn 1.7.2.

**First notebook:** keep it in the same folder as `Test_Messages.csv` and `Risky_Phrases.csv`, then choose **Run All**.

**Second notebook:** the SMS dataset is not included here, because some of its messages still contain personal details.

1. Download `full_dataset.csv` from the [dataset page](https://huggingface.co/datasets/trannguyenthaituan/vietnamese_sms_dataset).
2. Put it in a folder called `Real SMS Data`, next to the notebook.
3. Choose **Run All**. The notebook saves its list of mistakes in that folder. Do not share it, because it contains messages from the dataset.

## Data credit

Tran, N. T. T., Le, H. K., Nguyen, M. T., Nguyen, V. T., & Mai, H. D. (2026). *Vietnamese Quality-Assured SMS Scam Dataset*. Hugging Face. https://huggingface.co/datasets/trannguyenthaituan/vietnamese_sms_dataset. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). For the test, repeated messages were removed, and links and numbers were replaced.

# SMS Spam Detection

Classifies SMS messages as **spam** or **ham** using TF-IDF and Naive Bayes.

## Dataset
[SMS Spam Collection (UCI, on Kaggle)](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset): 5,572 messages (4,825 ham, 747 spam).

The notebook reads `spam.csv` if it is in the same folder. Otherwise it downloads a public copy of the same data.

## Steps
1. Load the dataset
2. Explore the message and label columns
3. Split into training (80%) and testing (20%) sets
4. Convert text to numerical features using TF-IDF (fitted on training data only)
5. Train a Multinomial Naive Bayes model
6. Predict spam or ham
7. Evaluate the model

## Results
| Metric | Score |
|---|---|
| Accuracy | 97.04% |
| Precision (spam) | 100% |
| Recall (spam) | 77.85% |

Confusion matrix:

| | Predicted ham | Predicted spam |
|---|---|---|
| **Actual ham** | 966 | 0 |
| **Actual spam** | 33 | 116 |

No genuine message was marked as spam, but 33 spam messages were missed.

## How to run
```
pip install notebook pandas scikit-learn matplotlib
python -m notebook
```
Open `spam_detection.ipynb` and run all cells.

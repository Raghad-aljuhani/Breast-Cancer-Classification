# Spam Email Classifier

DS363 AI course project. A machine learning model that classifies SMS messages as spam or ham (not spam).

## Model

Multinomial Naive Bayes, implemented using Python and Scikit-learn. Trained on the SMS Spam Collection dataset (5572 messages, 80/20 train/test split).

## Files

- `model.py` - main script (loads, cleans, trains, predicts)
- `spam.csv` - the SMS Spam Collection dataset
- `requirements.txt` - Python libraries needed
- `README.md` - this file

## How to run

1. Install the required libraries:

   ```
   pip install -r requirements.txt
   ```

2. Make sure `spam.csv` is in the same folder as `model.py`.

3. Run the script:

   ```
   python model.py
   ```

## What the script does

1. Loads `spam.csv` and keeps only the label and message columns.
2. Converts the labels (ham = 0, spam = 1).
3. Cleans the text (lowercase, removes punctuation, removes extra spaces).
4. Turns the text into numeric features using CountVectorizer.
5. Splits the data into 80% training and 20% testing.
6. Trains the Multinomial Naive Bayes model.
7. Predicts the labels of the test messages.
8. Prints the accuracy and tests the model on 3 sample messages.

## Dataset source

SMS Spam Collection Dataset, available on Kaggle.

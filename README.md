# KKBOX Churn Analysis

[Open the Jupyter notebook](kkbox_churn_analysis.ipynb)

## What I wanted to find out

If KKBOX can contact only 10% of eligible subscribers, can recent transactions help decide who to contact first? I looked at which subscribers did not renew within 30 days of their subscription expiring. For this first pass, I used transaction history only.

## What I found

I trained a logistic regression model on 100,000 subscribers from the earlier group and tested it on 100,000 different subscribers from the later group.

One pattern that stood out was auto-renew. In my training sample, 29.2% of subscribers whose recent transactions never showed auto-renew did not renew, compared with 3.0% for those whose transactions always showed it. That difference does not tell me whether turning on auto-renew would prevent churn.

The model had an average precision of 0.481, compared with 0.090 for a baseline that gave everyone the same score. Of the 10,000 subscribers the model ranked highest, 4,752 actually churned. That is 47.52% of the people on the list and 52.84% of all churners in the test group. A random list of the same size would be expected to capture about 10% of all churners.

## What I would do next

This test used historical data. Some of the training outcomes might not have been known when KKBOX would have needed to score the later group. For Module 24.1, I would first test with only the outcomes known at each scoring date. Then I would compare logistic regression with a nonlinear model and check whether earlier listening activity improves the ranking. If the ranking holds up, I would test it against the current outreach process in a randomized pilot with the same contact budget.

## How to run the notebook

Download `train.csv.7z`, `train_v2.csv.7z`, `transactions.csv.7z`, and `transactions_v2.csv.7z` from the [KKBOX competition Data tab](https://www.kaggle.com/competitions/kkbox-churn-prediction-challenge/data). Keep the four archives compressed in a local `data/` folder next to the notebook. The raw files are not included in this repository.

Open the notebook in Jupyter and run all cells. It uses pandas, NumPy, scikit-learn, Matplotlib, seaborn, and macOS `tar`.

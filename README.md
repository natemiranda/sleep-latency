# Predicting time to fall asleep

This project uses bedtime habits, mostly phone use, to predict how many minutes someone takes to fall asleep. It was a five-person project for an Advanced AI class at UT Arlington, Fall 2026.

The dataset is simulated, so the results don't say anything about real people.

## Results

| Model | Average error on test data (minutes) |
| --- | --- |
| Always guessing the average | 14.74 |
| Linear regression (our pick) | 6.23 |
| Random forest, tuned | 6.18 |
| XGBoost | 6.12 |

![Error of each model](images/model-comparison.png)

XGBoost was slightly more accurate, but only by about 0.1 minutes. We went with linear regression because it's easier to explain.

Phone time had the biggest effect. In this data, 30 more minutes on the phone went with about 12.6 more minutes to fall asleep. TikTok and Reels had the longest times, and news and reading had the shortest.

![Effect of each app](images/app-weights.png)

## How we did it

We used Python with pandas, scikit-learn, XGBoost and SHAP. The data was 2,232 records for ages 18 to 25, split 80/20, with 5-fold cross-validation.

## Running it

1. Download [the dataset from Kaggle](https://www.kaggle.com/datasets/samartalwar/sleep-debt-and-screen-time-late-night-phone-habits).
2. Save the CSV next to the notebook as `02-bedtime-screentime-sleep-debt.csv`.
3. Run `pip install -r requirements.txt`, then open the notebook and run all cells.

## My part

I built the notebook (data prep, models, evaluation and interpretation) and helped write the report.

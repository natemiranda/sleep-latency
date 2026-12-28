# Predicting how long it takes to fall asleep

Can bedtime phone habits predict how many minutes someone takes to fall asleep? This Python project compares ten models with a simple baseline. It was a five-person project for an Advanced AI course at UT Arlington, Fall 2026.

**The data is simulated.** The results describe patterns in that simulation, not real people.

## Result

The final model misses by about **6 minutes** on average. Guessing the average misses by about 15.

![Error of each model](images/model-comparison.png)

| Model | Test error (minutes) |
| --- | --- |
| Guess the average | 14.74 |
| **Linear regression (chosen)** | **6.23** |
| Random forest, tuned | 6.18 |
| XGBoost | 6.12 |

We chose linear regression because the more complex models were barely better and it is much easier to explain.

- **Phone time mattered most:** 30 more minutes went with about 12.6 more minutes to fall asleep.
- **The app mattered too:** TikTok and Reels went with the longest times, news and reading with the shortest.

![Effect of each app](images/app-weights.png)

## How it was done

Python, pandas, scikit-learn, XGBoost and SHAP. We used 2,232 records of ages 18 to 25, an 80/20 split and 5-fold cross-validation, with all preparation done on the training data only.

## Run it

1. Download [the dataset from Kaggle](https://www.kaggle.com/datasets/samartalwar/sleep-debt-and-screen-time-late-night-phone-habits). It is not included here.
2. Save the CSV next to the notebook as `02-bedtime-screentime-sleep-debt.csv`.
3. Run `pip install -r requirements.txt`, open the notebook and choose **Run All**.

## My part

I built the analysis notebook (preparation, modeling, evaluation and interpretation) and worked on the report.

## Limits

The models may only be finding rules built into the simulation. The next step would be a real survey.

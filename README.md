# Soccer Expected Goals (xG) Model

Expected goals (xG) is the chance that a shot becomes a goal. This project estimates it from where the shot was taken, how it was hit, and who was in the way.

**Result:** the best models here reached 0.811 AUC. StatsBomb's commercial model reached 0.826 on the same shots.

## Results

Tested on a held-out 20% of the shots.

| Model | AUC | Total xG minus actual goals |
| --- | ---: | ---: |
| StatsBomb (benchmark) | 0.826 | -5.6 |
| Logistic regression | 0.811 | -2.0 |
| **LASSO logistic regression** | **0.811** | **-1.6** |
| Elastic net | 0.811 | -1.6 |
| Ridge | 0.810 | -1.5 |
| XGBoost | 0.804 | 7.7 |
| Random forest (best of two) | 0.793 | 28.1 |
| Bagging | 0.781 | 40.1 |

We picked LASSO. It matched the full model while dropping most of the features. The simpler models also beat the tree models here.

## Data

About 20,000 shots from the 2015/16 Premier League and La Liga seasons, from [StatsBomb's free data](https://github.com/statsbomb/open-data). Penalties and free kicks are left out. Features include distance and angle to goal, defenders in the way, goalkeeper position, body part and shot technique.

## Limits

- Two top leagues in one season, so it may not carry over to other levels.
- It ignores who is shooting and who is in goal.
- Only about 10% of shots are goals, so it is built to give probabilities, not yes/no calls.

## Files

- [`xg_report.pdf`](xg_report.pdf): the full report
- [`xg_model.Rmd`](xg_model.Rmd): the R code, from data download to evaluation

## Credits

Team project for STOR 565 (Machine Learning) at UNC-Chapel Hill, December 2023, by Jarod Godwin, Dennis Perumov, Neo Zhu, Katie Dixon and Rawad Nasrallah. Data from StatsBomb.

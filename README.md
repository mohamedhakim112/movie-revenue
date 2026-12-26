# Shubbak · Movie revenue prediction

Open the downloaded [index.html](index.html) in a browser. Pick a genre, set a production budget and try **Compare all 7 models**. The page includes the model data and runs the prediction locally.

## Recorded test results

XGBoost scored highest on log revenue and had the lowest mean absolute error in dollars on the saved test split. The two metrics use different scales. R² describes performance across the test set and does not give a confidence level for one film.

| Training notebook | R² on log revenue | Mean absolute error in USD |
| --- | ---: | ---: |
| [XGBoost](06-xgboost.ipynb) | 0.8524 | $30,581,400 |
| [Decision tree](03-decision-tree.ipynb) | 0.8487 | $31,805,384 |
| [Random forest](04-random-forest.ipynb) | 0.8477 | $34,221,498 |
| [Lasso](02-lasso.ipynb) | 0.8444 | $34,467,438 |
| [Linear regression](01-linear-regression.ipynb) | 0.8376 | $38,983,425 |
| [Support vector regression](05-svr.ipynb) | 0.8170 | $38,838,169 |
| [K-nearest neighbors](07-knn.ipynb) | 0.6258 | $40,622,958 |

## Reproduce training

The original `preprocessed_data.pkl` is missing from the coursework files. The browser demo and stored notebook outputs are usable without it. To retrain, place a trusted copy in this directory. Each notebook loads a joblib dictionary containing sparse feature matrices `X_train` and `X_test` and log-transformed pandas series `y_train` and `y_test` with their original row indices.

From this directory, run the following in a dedicated Python environment.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Run any model notebook from top to bottom. Each fits its own parameter grid with three-fold cross-validation, selects a configuration, predicts on the held-out set and converts log predictions back to dollars with `expm1`.

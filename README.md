# Appliance Energy Prediction with Machine Learning

Comparison of regression models and hyperparameter optimization techniques for predicting household appliance energy consumption using environmental measurements.

Developed for COMP-4730 (Advanced AI Concepts I), Project 1, University of Windsor, Fall 2023.

- [Project report](4730%20Report%201.pdf)
- [UCI Appliances Energy Prediction dataset](https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction)

## Methodology

The project prepares the original 19,735-row dataset, compares five regression approaches, tunes their hyperparameters using five-fold grid search and evaluates the resulting models on a held-out 20% test split.

Models: linear regression, k-nearest neighbors, Bayesian ridge, multilayer perceptron (MLP) neural network and decision tree regressor. Evaluation uses mean squared error (MSE), mean absolute error (MAE) and the coefficient of determination (R²).

## Results

Selected saved test-set results from [reg_algos.ipynb](reg_algos.ipynb). Lower MSE is better; higher R² is better.

| Model | Default MSE | Tuned MSE | Default R² | Tuned R² |
| --- | ---: | ---: | ---: | ---: |
| Linear regression | 8,318.2 | 8,317.4 | 0.169 | 0.169 |
| K-nearest neighbors | 5,963.2 | 4,295.1 | 0.404 | 0.571 |
| MLP neural network | 7,453.6 | 6,132.4 | 0.255 | 0.387 |
| Bayesian ridge | 8,317.5 | 8,317.5 | 0.169 | 0.169 |
| Decision tree | 8,686.7 | 7,707.2 | 0.132 | 0.230 |

The tuned k-nearest neighbors model achieved the best saved MSE, MAE and R² in this run. Regression R² is not classification accuracy. These values are recorded notebook outputs, not new reproduction results.

## Repository contents

| File | Purpose |
| --- | --- |
| [data/energydata_complete.csv](data/energydata_complete.csv) | Original UCI dataset |
| [data/DataEnergyClean.csv](data/DataEnergyClean.csv) | Cleaned dataset |
| [data_prep.ipynb](data_prep.ipynb) | Data preparation and feature processing |
| [grid_search_code.ipynb](grid_search_code.ipynb) | Cross-validated hyperparameter search |
| [reg_algos.ipynb](reg_algos.ipynb) | Baseline and optimized models, saved results and visualizations |
| [requirements.txt](requirements.txt) | Original package versions |

## Getting started

The notebooks use Python 3, pandas, scikit-learn and Matplotlib. Python 3.11 is a reasonable starting point for the original package versions.

```bash
python -m venv .venv
# Activate the environment for your operating system.
python -m pip install -r requirements.txt jupyter
python -m jupyter notebook
```

Run from the repository root. Execute `data_prep.ipynb` to regenerate the cleaned data if needed, `grid_search_code.ipynb` to explore hyperparameter settings, and `reg_algos.ipynb` to reproduce the model comparison. The latter already contains configured baseline and tuned models, so rerunning the search is optional. Model outputs can vary with software versions and randomness.

## My contribution and attribution

Matthew Muscedere focused on neural network modeling, hyperparameter optimization and report sections discussing the methodology and results.

This was a collaborative course project; see the [original team repository](https://github.com/CadenQ/comp4730-p1). Source code is distributed under the existing [MIT license](LICENSE). The dataset is attributed to its original UCI source; check its separate terms when redistributing it.

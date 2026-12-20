# LightGBM: early stopping vs. tuning the number of trees

Code for my Towards Data Science article [Gradient Boosting: To Early Stop or Not To Early Stop](https://towardsdatascience.com/gradient-boosting-to-early-stop-or-not-to-early-stop-5ea67ac09d83/).

The notebook runs two Optuna random searches over LightGBM hyperparameters: one tunes the number of trees, the other uses early stopping. Early stopping performed about the same and more than halved training time.

It uses the [Bank Account Fraud dataset](https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022) (NeurIPS '22). The notebook was written for Kaggle, so it reads the data from `/kaggle/input/`. You can also [run it on Kaggle](https://www.kaggle.com/code/diogoleitao/lightgbm-with-early-stopping/), where the outputs are saved.

# epifforma 2.0
This repo extends the method implemented in the epifforma repo to incorporate better component models. The goal of this extension is to ultimately generate a forecasting model that may be competitive with the leading methods in absolute terms. This repo is still in development mode. 

The workflow needs to be reorganized at some point. Here is the current workflow:

1. Train Component Models
  1a. Make synthetic training data (train_mat.csv) using /train_components/make_mltraining_run.R
  1b. Train ML component models using /train_components/train_ml.R

2. Train Epifforma2.0
  2a. Make real training data using /process_data/prep_real.R
  2b. Make synthetic training data using /process_data/make_data_darwin_run.R
  2c. Train epifforma2.0 using /fit_model/fit_lightgbm_darwin_run.R 

3. Evaluate Epifforma2.0 using /evaluate_model/eval_darwin_run.R# flusight2025

# Air Quality Prediction Using Machine Learning and Deep Learning Techniques

How well can we forecast the next hour's PM2.5 at Kuril, Uttara and Tongi in Bangladesh? We compared nine methods on the same hours, using the latest observed PM2.5 value as a baseline.

| Target years | Purpose | Eligible forecasts |
|---|---|---:|
| 2017–2020 | Training | 102,602 |
| 2021 | Validation | 26,280 |
| 2022 | Final test | 23,935 |

Each example requires a full 24-hour history at one station and a target exactly one hour later. We left gaps unfilled. The 2022 test used the models fitted on 2017–2020. The supplementary comparison of 16 and 21 inputs used 2021 records.

## Results on the 2022 test set

| Method | Metric | Persistence | Model | Change |
|---|---|---:|---:|---:|
| XGB-AE | MAE | 5.2802 | 5.0027 | -5.26% |
| RF21 | RMSE | 13.6406 | 11.0250 | -19.17% |

Negative changes mean smaller errors than repeating the latest reading. MAE averages the size of the errors. RMSE gives larger errors more weight.

## Workflow

![One-hour PM2.5 forecasting workflow](figures/PM25_Workflow.png)

## Reproduce the analysis

1. Open the project root in VS Code. Use Python 3.12 and a new virtual environment. Run `python -m pip install -r requirements.txt` and select that environment as the notebook kernel.
2. Run the numbered notebooks in order. Notebook 02 builds the hourly pairs from `data/raw/my_ap_dataset.csv`. Notebooks 03–05 explore the training data, establish the baseline and prepare the inputs. Notebooks 06–12 build and compare models.
3. For a fresh reproduction, set `RUN_FINAL_TEST = False` in Notebook 13 for the 2021 rehearsal. After the checks pass, use `True` for the fixed test plan. Notebook 14 estimates uncertainty and Notebook 15 checks the contribution of five other pollutants.
4. Original tables and the final predictions are in `reported_results/`. New runs write to `results/`, `data/processed/` and `models/`. Charts are in `figures/` and may be regenerated in place. Training can vary across software versions and hardware.

## Scope

The scores cover these three stations and eligible hours. Most missing hours in 2022 also occurred at matching calendar times in 2019. The cause is unresolved, which limits generalization to independently collected data.

## Data and attribution

Md Monirul Islam and Shalah Uddin Perbhez Shakil (2024). [A Real-time Dataset of Air Pollution Monitoring Generated Using IoT](https://data.mendeley.com/datasets/4r25x9sc7k/1), version 1, Mendeley Data. [DOI 10.17632/4r25x9sc7k.1](https://doi.org/10.17632/4r25x9sc7k.1). The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The raw CSV is copied byte for byte from the study's input. The notebooks parse dates, check gaps, construct features and forecast pairs, and generate derived scores and plots. The dataset licence covers the source data.

Raw CSV SHA-256: `33a97bd43f0120917b91418ed88be9b08f10617f1a0d8f917a7bc0c3ffcb2988`

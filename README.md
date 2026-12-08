# Exploratory Data Analysis Assignment

This repository contains Part 1 of the exploratory data analysis assignment.

## Part 1 deliverables

| Assignment | Dataset | Task | Notebook |
|---|---|---|---|
| 1A | Titanic tabular dataset | EDA, cleaning, imputation, clustering, anomaly detection, feature processing, feature selection, classification and AutoVIML extension | [`part1/titanic_eda_modeling.ipynb`](part1/titanic_eda_modeling.ipynb) |
| 1B | Daily Minimum Temperatures in Melbourne | Time-series EDA, calendar repair, imputation, anomaly detection, clustering, lag/rolling features, chronological validation, regression and AutoVIML extension | [`part1/daily_temperature_timeseries.ipynb`](part1/daily_temperature_timeseries.ipynb) |

## Part 2 deliverable

| Assignment | Approach | Notebook |
|---|---|---|
| 2 | Agentic EDA on Titanic using observe → plan → act → validate orchestration | [`part2/agentic_eda_titanic.ipynb`](part2/agentic_eda_titanic.ipynb) |

Part 2 uses a reproducible local EDA agent that selects profiling, target-comparison, visualization, clustering and anomaly tools from the observed schema. It records its execution trace and independently validates candidate insights. An optional PandasAI/LLM handoff is documented, but the executed notebook does not require an API key.

## What is covered

Both executed notebooks include:

- data-quality audit, descriptive statistics and manual visualizations;
- duplicate, missing-value and outlier treatment;
- imputation and feature engineering;
- K-means clustering and Isolation Forest anomaly detection;
- feature processing and model-ready pipelines;
- multiple machine-learning models with cross-validation or chronological holdout evaluation;
- an optional AutoVIML section with installation and execution guidance.

The time-series notebook keeps the chronological order intact. It does not use a random train/test split because that would leak future information into the past.

## Data sources

- Titanic: [seaborn-data Titanic CSV](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv)
- Daily minimum temperatures: [Jason Brownlee / Datasets CSV](https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv)

Raw datasets are downloaded at runtime and are not committed to the repository.

## Running locally or in Google Colab

```bash
pip install -r requirements.txt
jupyter notebook
```

Open either notebook under `part1/` and run all cells. The notebooks were executed successfully with Python 3.13 in the development environment. Generated charts are saved under `part1/figures/`.

## AutoVIML

The notebooks document the AutoVIML integration in a guarded cell. To run it in Colab, install it first:

```python
!pip install autoviml
RUN_AUTOVIML = True
```

The default executed workflow uses transparent scikit-learn pipelines so that the notebooks remain reproducible in standard Colab runtimes. AutoVIML output should still be checked on the held-out test data, especially for the time-series notebook.

Note: AutoVIML 0.2.2 currently depends on older NumPy constraints. In the Python 3.13 development environment, its legacy NumPy build could not be installed, so the executed notebooks retain the reproducible scikit-learn comparison as the default and keep AutoVIML as a documented Colab extension.

## Walkthrough videos

The assignment requires detailed YouTube walkthroughs showing the code snippets and the user journey. Replace the placeholders below with the final unlisted/public YouTube URLs after recording:

- Part 1A — Titanic code and user journey: [Watch on YouTube](https://youtu.be/HLcXaYX1khI)
- Part 1B — time-series code and user journey: [Watch on YouTube](https://youtu.be/1iV29-Aij3s)
- Part 2 — Agentic EDA code and user journey: [Watch on YouTube](https://youtu.be/MPx46zaNA-0)

The videos should demonstrate opening the notebook, loading data, running EDA, reviewing cleaning decisions, running clustering/anomaly detection, comparing models, and interpreting the final results.

## Repository layout

```text
part1/
├── titanic_eda_modeling.ipynb
├── daily_temperature_timeseries.ipynb
└── figures/
part2/
├── agentic_eda_titanic.ipynb
└── figures/
requirements.txt
README.md
```

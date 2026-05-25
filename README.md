# HDB Resale Price Predictor

End-to-end machine learning project that predicts resale prices of HDB flats in
Singapore using historical transaction data from
[data.gov.sg](https://data.gov.sg/), enriched with geospatial features derived
from the [OneMap API](https://www.onemap.gov.sg/apidocs/).

## Why this project

HDB resale prices are a public-policy-relevant problem in Singapore, the data
is publicly available, and the modelling challenge is non-trivial: prices have
a strong temporal trend, a spatial structure that is not captured by raw
addresses, and important non-linear interactions (storey range x flat type x
remaining lease, for example). This makes it a good test bed for a proper
end-to-end data science workflow rather than a toy regression exercise.

## Goals

- Build a predictive model for HDB resale prices with credible generalisation
  performance (time-aware evaluation, not random split).
- Engineer geospatial features: distance to nearest MRT, distance to nearest
  primary/secondary school, density of amenities within a radius.
- Compare a linear regression baseline against gradient boosting
  (LightGBM / XGBoost) and a simple feed-forward neural network.
- Explain model predictions using SHAP values so the model's behaviour is
  defensible, not a black box.
- Deploy the trained model behind a small web app (Streamlit or FastAPI) and
  containerise it with Docker.

## Methodology notes

- **Time-aware split.** Train/validation/test is split chronologically, not
  randomly, because resale prices drift over time and a random split leaks
  future information into the training set.
- **Geospatial features via OneMap.** Raw addresses are geocoded to
  lat/lon, then distances to MRT stations, schools, and amenities are computed
  and used as continuous features.
- **Model comparison rather than a single model.** A linear baseline anchors
  the comparison; tree-based gradient boosting is the expected strong
  performer; a neural net is included to test whether the extra complexity is
  worth it on tabular data of this size.
- **Interpretability.** SHAP values are computed on the best model to surface
  which features drive predictions and to sanity-check the model against
  domain intuition (e.g. floor area, remaining lease, town).

## Project structure

```
HDB_ResalePredictor/
├── data/             # raw and processed datasets (gitignored; see data/README.md)
├── notebooks/        # exploratory and reporting notebooks
├── src/              # reusable code (feature engineering, models, utilities)
├── pyproject.toml    # dependencies, managed by uv
└── README.md
```

## Stack

- **Language / env:** Python 3.14, managed with [uv](https://docs.astral.sh/uv/)
- **Data:** pandas (polars planned for larger joins)
- **Modelling:** scikit-learn, LightGBM, XGBoost
- **Interpretability:** SHAP
- **Experiment tracking:** MLflow
- **Serving / deployment:** FastAPI, Streamlit, Docker
- **Cloud:** AWS (basic deployment)

## Setup

```bash
# clone, then from the project root:
uv sync
```

Place the HDB resale dataset from
[data.gov.sg](https://data.gov.sg/datasets?query=resale+flat+prices) into
`data/hdb_resale.csv`. See [data/README.md](data/README.md) for which dataset
to download and how it's expected to look.

To launch a Jupyter kernel using this project's environment:

```bash
uv run jupyter lab
```

## Status

Work in progress — currently doing initial data exploration. See
[notebooks/](notebooks/) for the latest.

## Author

Amanda Halim — Diploma in Information Technology (Year 3), Nanyang Polytechnic.
This is one of two portfolio projects for university Data Science applications.

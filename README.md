# E-Commerce Intelligence & Recommendation Platform

An end-to-end Data Science and Machine Learning project built on the
[UCI Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
(Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5CG6D, licence CC BY 4.0).

> Status: **Phase 1, Lesson 3** (sheet overlap, duplicates, cancellations and returns).
> This README grows with the project. The full portfolio README is written in Phase 12.

## Business scenario

We work as Data Scientists for a UK-based online retailer. The company wants to:

1. Predict customer spending.
2. Identify customers at risk of becoming inactive.
3. Classify products from their descriptions.
4. Identify customer purchasing patterns.
5. Segment customers into meaningful groups.
6. Discover products frequently purchased together.
7. Recommend personalised products.
8. Present insights in an interactive dashboard.

## Project structure

```
data/raw/          original, untouched data (not committed to Git)
data/interim/      typed but not yet cleaned data, Parquet (not committed to Git)
data/processed/    cleaned analytical datasets (not committed to Git)
notebooks/         one notebook per phase, written as learning material
src/               reusable Python modules (functions move here when stable)
tests/             automated tests for the code in src/
models/            saved trained models (not committed to Git)
dashboard/         the Streamlit/Dash application (Phase 11)
reports/figures/   charts exported for the README and reports
docs/lessons/      lesson guides for each step of the project
```

## Setup (Windows + Anaconda)

```bash
conda create -n ecom-ml python=3.12 -y
conda activate ecom-ml
pip install -r requirements.txt
python -m ipykernel install --user --name ecom-ml --display-name "Python (ecom-ml)"
jupyter lab
```

Then open `notebooks/01_data_cleaning_eda.ipynb` and run the cells in order.
The notebook downloads the dataset into `data/raw/` the first time it runs.

## Lessons

- [Phase 1 · Lesson 1 — Project setup and first look at the data](docs/lessons/phase1_lesson01_setup_and_first_look.md)
- [Phase 1 · Lesson 2 — Data types and missing values](docs/lessons/phase1_lesson02_types_and_missing_values.md)
- [Phase 1 · Lesson 3 — Sheet overlap, duplicates, cancellations and returns](docs/lessons/phase1_lesson03_overlap_duplicates_cancellations.md)

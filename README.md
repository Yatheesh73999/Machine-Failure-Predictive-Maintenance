# Machine Failure Predictive Maintenance

This project analyzes the UCI AI4I 2020 Predictive Maintenance dataset and builds classification models to identify machine failures from operating measurements. The notebook covers exploratory analysis, outlier and failure-rate comparisons, feature engineering, preprocessing, model comparison, and repeated MLP experiments.

## Repository contents

- `machine_failure_predictive_maintenance.ipynb` — the main analysis and modeling notebook.
- `data/ai4i2020.csv` — the bundled 10,000-row dataset.
- `assignment_brief.docx` — the assignment brief.

The notebook saves its fitted preprocessing pipeline as `preprocessor.pkl`; generated artifacts are ignored by Git.

## Setup and run

Use Python 3.10 or later:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

Open `machine_failure_predictive_maintenance.ipynb` from the repository root and run the cells in order. The notebook reads the bundled dataset from `data/ai4i2020.csv`.

## Dataset source and license

The dataset is the [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset), DOI [10.24432/C5HS5C](https://doi.org/10.24432/C5HS5C). UCI describes it as synthetic data that reflects real predictive-maintenance data and lists it under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/).

Please retain this attribution when sharing or adapting the dataset:

> AI4I 2020 Predictive Maintenance Dataset [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C.

This is an educational project and its predictions should not be treated as operational maintenance advice without independent validation.

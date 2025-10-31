## IMDB Sentiment Classification with DVC Pipelines

A small, reproducible machine learning pipeline that trains a sentiment classifier on the IMDB reviews dataset using DVC. The pipeline is split into clear stages: prepare data, make features, train, and evaluate. Parameters are centralized in `params.yaml` so you can experiment without editing code.

### Why this project
- **Reproducible**: Same data + params + code → same results.
- **Modular**: Each step has a single responsibility and can be swapped independently.
- **Cached**: DVC re-runs only stages affected by changes.
- **Beginner‑friendly**: Simple baseline with `LogisticRegression` and TF‑IDF features.

---

## Project structure
```
archive/
  imdb-dataset.csv      # raw input (not versioned by Git by default)
  train.csv             # prepared training split (generated)
  test.csv              # prepared test split (generated)
  train.joblib          # vectorized train features (generated)
  test.joblib           # vectorized test features (generated)
  model.joblib          # trained scikit-learn model (generated)
  results.yaml          # evaluation metrics (generated)
dvc.yaml                # pipeline definition (stages, deps, outs, metrics)
params.yaml             # configuration for data, features, training, evaluation
prepare_data.py         # stage 1: split and label data
make_features.py        # stage 2: vectorize text (Count/TF‑IDF)
train.py                # stage 3: train classifier
evaluate.py             # stage 4: compute metrics
```

---

## Requirements
- Python 3.8+
- Packages: `pandas`, `scikit-learn`, `joblib`, `omegaconf`, `dvc`

Install with pip:
```bash
pip install pandas scikit-learn joblib omegaconf dvc
```

> If you use conda:
```bash
conda create -n dvc-pipelines python=3.10 -y
conda activate dvc-pipelines
pip install pandas scikit-learn joblib omegaconf dvc
```

---

## Dataset
- Expected path: `archive/imdb-dataset.csv`
- Expected columns (minimum):
  - `review` (text)
  - `sentiment` (e.g., `positive`/`negative`)

Place the raw CSV at `archive/imdb-dataset.csv` before running the pipeline. The prepare step will create a numeric `label` column and split into train/test.

---

## How to run
1) Review or update parameters in `params.yaml` (see below).
2) Ensure `archive/imdb-dataset.csv` exists.
3) Reproduce the pipeline:
```bash
dvc repro
```

Useful commands:
- Show the pipeline graph:
```bash
dvc dag
```
- Show metrics across runs:
```bash
dvc metrics show
```
- Compare two experiments or Git revisions:
```bash
dvc metrics diff HEAD~1
```

Outputs of a successful run:
- `archive/train.csv`, `archive/test.csv`
- `archive/train.joblib`, `archive/test.joblib`
- `archive/model.joblib`
- `archive/results.yaml` (e.g., `f1_score: 0.90`)

---

## Pipeline stages

### 1) prepare_data
Command: `python ./prepare_data.py`
- Reads `archive/imdb-dataset.csv`
- Creates `label` from `sentiment` using `pandas.factorize`
- Splits into train/test with stratification
- Saves: `archive/train.csv`, `archive/test.csv`

### 2) make_features
Command: `python ./make_features.py`
- Loads train/test CSVs
- Vectorizes `review` using either `CountVectorizer` or `TfidfVectorizer` (`stop_words='english'`)
- Saves sparse matrices: `archive/train.joblib`, `archive/test.joblib`

### 3) train
Command: `python ./train.py`
- Loads train features and labels
- Trains `sklearn.linear_model.LogisticRegression`
- Saves model: `archive/model.joblib`

### 4) evaluate
Command: `python ./evaluate.py`
- Loads test features and labels
- Computes metric (`accuracy` or `f1_score`)
- Writes `archive/results.yaml`

---

## Configuration (`params.yaml`)
```yaml
data:
  csv_file_path: ./archive/imdb-dataset.csv
  test_set_ratio: 0.3
  train_csv_save_path: ./archive/train.csv
  test_csv_save_path: ./archive/test.csv

features:
  vectorizer: tfidf-vectorizer   # options: count-vectorizer | tfidf-vectorizer
  train_features_save_path: ./archive/train.joblib
  test_features_save_path: ./archive/test.joblib

train:
  penalty: l2
  C: 1.0
  solver: lbfgs
  model_save_path: ./archive/model.joblib

evaluate:
  metric: f1_score               # options: accuracy | f1_score
  results_save_path: ./archive/results.yaml
```

Change values here and re-run `dvc repro`. DVC will re-execute only the impacted stages.

---

## Typical experiments
- Switch vectorizer:
  - `features.vectorizer: count-vectorizer` vs `tfidf-vectorizer`
- Adjust regularization strength:
  - `train.C: 0.5`, `1.0`, `2.0`
- Change penalty/solver:
  - `train.penalty: l1` with `train.solver: liblinear`
- Use a different metric:
  - `evaluate.metric: accuracy`

After each change:
```bash
dvc repro
dvc metrics show
```

---

## Notes on reproducibility
- `random_state` is fixed where applicable for consistent splits.
- Data and parameters are declared in `dvc.yaml` and `params.yaml` so DVC knows when to re-run.
- Large, derived artifacts are cached and not stored in Git history.

---

## Troubleshooting
- "No such file or directory: archive/imdb-dataset.csv"
  - Ensure the raw dataset exists at `archive/imdb-dataset.csv`.
- "ModuleNotFoundError"
  - Install dependencies: `pip install pandas scikit-learn joblib omegaconf dvc`.
- Pipeline won’t re-run after changes
  - Verify you edited `params.yaml` (not the Python code), or run `dvc repro -f` to force.

---

## License
This project is provided as-is for educational purposes. Add a specific license here if needed.


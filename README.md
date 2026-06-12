# German Credit Risk — Multi-Model Benchmark Suite

FinTech Credit Scoring: Side-by-side benchmark across linear, bagging, and boosting families on the German Credit Risk dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`RandomForest`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.705, f1=0.6995 |
| RandomForest | accuracy=0.76, f1=0.7562 |
| ExtraTrees | accuracy=0.725, f1=0.7229 |
| HistGradientBoosting | accuracy=0.735, f1=0.7284 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-06-09`) represent a synthetic retrospective demonstration timeline.

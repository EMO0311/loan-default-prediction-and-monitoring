# Loan Default Prediction and Model Monitoring

An academic credit-risk analytics project comparing classification approaches for loan-default prediction, explaining a Random Forest model with SHAP, and proposing post-deployment monitoring.

## Project scope

The work is organized into three stages:

| Stage | Artifact | Focus |
|---|---|---|
| Model comparison | [`reports/h2o_glm_random_forest.html`](reports/h2o_glm_random_forest.html) | H2O GLM and Random Forest, validation, gains/lift, and K-S analysis |
| Sampling and AutoML | [`reports/h2o_automl_sampling.html`](reports/h2o_automl_sampling.html) | Over- and under-sampling, H2O AutoML, and model comparison |
| Model explanation | [`notebooks/random_forest_shap.ipynb`](notebooks/random_forest_shap.ipynb) and [`reports/random_forest_shap_final.html`](reports/random_forest_shap_final.html) | Executable scikit-learn Random Forest and SHAP notebook, plus its final rendered HTML report |

The monitoring proposal is in [`reports/model_monitoring_proposal.pdf`](reports/model_monitoring_proposal.pdf). **It is a proposed dashboard, not an implemented or deployed service.**

## Dataset and task

The local dataset used in this project has **80,000 observations** and **86 columns**, including a binary target (`loan_default`). The scikit-learn notebook uses **15 selected original predictors**, with a 60,000/20,000 train/test split and one-hot encoding into 581 model inputs. Data origin and redistribution rights must be confirmed before sharing the source CSV. See [`data/README.md`](data/README.md).

## scikit-learn Random Forest: held-out test results

| Metric | Result |
|---|---:|
| ROC-AUC | 0.6449 |
| Accuracy | 61.02% |
| Recall | 59.66% |
| Precision | 26.42% |
| F1 | 0.3662 |

Model settings include 100 trees, maximum depth 10, minimum leaf size 5, and `class_weight='balanced'`. These results reflect the **15-feature historical model**, not the eight-feature monitoring proposal. Predictive performance is limited, so the model should not be represented as production-ready.

## Explainability

Tree SHAP is used to inspect global feature contributions (summary/bar/beeswarm) and individual explanations (dependence and waterfall plots). The most influential encoded variables in the notebook discussion include `AP003_1` and `CR015_6`. SHAP explains model behavior; it does not establish model validity or causal effects.

## Proposed monitoring framework

The separate proposal narrows to eight candidate variables: `AP001`, `AP003`, `AP008`, `CR009`, `CR015`, `PA022`, `PA023`, `TD005`. It calls for:

- **Model:** AUC, recall, precision, confusion matrix, prediction shifts, feature PSI.
- **System:** CPU and memory utilization.
- **Service:** API latency, availability, and error rate.
- **Cost:** Monthly spend and cost per 1,000 scores.

Illustrative PSI values and alert thresholds in the slides are **not empirical production results**. Loan-default outcomes may take time to mature; performance checks should use appropriately labeled cohorts.

## Reproduce the scikit-learn notebook

1. Install Python and create a virtual environment.
2. Run `pip install -r requirements.txt`.
3. Place a permitted copy of `XYZloan_default.csv` in `data/`.
4. From this repository's root, run `jupyter lab` or `jupyter notebook`.
5. Open `notebooks/random_forest_shap.ipynb` and run the cells in order. SHAP on 20,000 test examples may take substantial time and memory.

A9 and A10 are provided as exported HTML analyses, not reconstructed executable H2O notebooks. A11 includes both the executable notebook and final exported HTML report. Their original source notebooks and any H2O runtime configuration are not included.

## Tools

Python, pandas, NumPy, scikit-learn, SHAP, Matplotlib; H2O for the earlier model comparisons. The monitoring dashboard proposes Python, Flask, and Plotly, but implementation is outside the scope of this repository.

## Limitations

- Moderate discrimination and a substantial false-positive burden in the historical model.
- Model monitoring is conceptual and has not been independently validated or deployed.
- Dataset provenance and permission to redistribute require confirmation.
- Potential future work: time-based validation, leakage checks, calibration, sensitivity analysis, and a working monitoring prototype.

# Loan Default Prediction and Model Monitoring

An academic credit-risk analytics project exploring loan-default classification through model comparison, sampling methods, H2O AutoML, and Random Forest explainability, followed by a proposed post-deployment monitoring framework.

## Project overview

The project is organized into three modeling stages and one monitoring proposal:

| Stage | Notebook | Rendered report | Focus |
|---|---|---|---|
| Model comparison (A9) | [`h2o_model_comparison.ipynb`](notebooks/h2o_model_comparison.ipynb) | [`h2o_glm_random_forest.html`](reports/h2o_glm_random_forest.html) | H2O GLM and Random Forest, model comparison, gains/lift, and K–S analysis |
| Sampling and AutoML (A10) | [`h2o_automl_sampling.ipynb`](notebooks/h2o_automl_sampling.ipynb) | [`h2o_automl_sampling.html`](reports/h2o_automl_sampling.html) | Over-sampling, under-sampling, H2O AutoML, and model comparison |
| Random Forest and SHAP (A11) | [`random_forest_shap.ipynb`](notebooks/random_forest_shap.ipynb) | [`random_forest_shap_final.html`](reports/random_forest_shap_final.html) | scikit-learn Random Forest, performance evaluation, and SHAP explanations |
| Monitoring proposal | — | [`model_monitoring_proposal.pdf`](reports/model_monitoring_proposal.pdf) | Proposed dashboard for model, system, service, and production-cost monitoring |

> **Status:** The monitoring dashboard is a design proposal, not an implemented or deployed system.

## Dataset and availability

The coursework uses `XYZloan_default.csv`, containing 80,000 observations and 86 columns, including the binary loan-default outcome (`loan_default`). The dataset is **not included** in this public repository because its redistribution permissions and privacy status have not been confirmed. See [`data/README.md`](data/README.md) for local setup instructions.

The A11 scikit-learn analysis uses 15 original predictors and a 60,000/20,000 train/test split. One-hot encoding yields 581 model inputs. The monitoring proposal instead specifies eight candidate input variables and requires separate model validation.

## Historical Random Forest results (A11)

| Metric | Held-out test result |
|---|---:|
| ROC-AUC | 0.6449 |
| Accuracy | 61.02% |
| Recall | 59.66% |
| Precision | 26.42% |
| F1 score | 0.3662 |

These metrics describe the **historical 15-feature model**, not a validated eight-feature version. Its discrimination is limited, so it should not be presented as production-ready.

## Interpretability

A11 uses SHAP to inspect the Random Forest's global and local prediction explanations. SHAP describes how model features contribute to predictions; it does not demonstrate causality or establish that a model is safe for deployment.

## Proposed monitoring framework

The monitoring proposal selects eight candidate fields: `AP001`, `AP003`, `AP008`, `CR009`, `CR015`, `PA022`, `PA023`, and `TD005`. The dashboard concept covers:

- **Model:** ROC-AUC, recall, precision, confusion matrix, prediction scores, and feature PSI.
- **System:** CPU and memory utilization.
- **Service:** API latency, error rates, and availability.
- **Production cost:** Monthly cloud spend and cost per 1,000 loans.

The PSI figures and alert thresholds in the proposal are **illustrative**, not observed production measurements. Loan-default outcomes may be delayed; performance evaluations should use mature, labeled cohorts.

## How to explore or reproduce

1. Obtain an authorized copy of `XYZloan_default.csv`. Keep it locally under `data/XYZloan_default.csv`; do not commit it to this public repository.
2. Create a Python environment and install the Python packages in [`requirements.txt`](requirements.txt). The H2O notebooks additionally require a suitable working H2O setup (including Java, as required by the installed H2O version).
3. Start Jupyter from the repository root (`jupyter lab`) and open a notebook in [`notebooks/`](notebooks/).
4. The packaged A11 notebook reads `data/XYZloan_default.csv` relative to the repository root. The originally exported A9 and A10 notebooks may still reference `XYZloan_default.csv` directly; adjust those file paths to `data/XYZloan_default.csv` when running them from the repository root.
5. The [`reports/`](reports/) folder contains saved HTML outputs if you want to inspect the analyses without rerunning them.

Because the dataset is not shared, reproducing the experiments requires authorized access to it. Notebook execution may also depend on compatible library versions and computing resources.

## Limitations and future work

- Historical predictive performance is modest, with meaningful false-positive trade-offs.
- Different modeling stages explore different training approaches; results should not be assumed directly comparable without confirming their evaluation setups.
- Data redistribution rights have not been established.
- Model monitoring is proposed only; implementation and production validation remain future work.
- Potential improvements include temporal validation, leakage checks, model calibration, and a working monitoring prototype.

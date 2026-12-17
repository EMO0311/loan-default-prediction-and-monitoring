# Dataset Information

## Overview

This project uses `XYZloan_default.csv`, a loan default classification dataset containing approximately 80,000 observations and 86 columns.

The target variable is `Default`, where:
- `1` indicates loan default.
- `0` indicates non-default.

## Data Availability

The original dataset is not included in this public repository because its redistribution permissions have not been confirmed.

The notebooks and analysis reports are provided to demonstrate the modeling process, evaluation results, and model explainability techniques.

## Local Setup

To reproduce the analysis, obtain an authorized copy of `XYZloan_default.csv` and place it in the following directory:

```text
data/
└── XYZloan_default.csv
```

When running notebooks from the repository root, load the dataset using:

```python
import pandas as pd

df = pd.read_csv("data/XYZloan_default.csv")
```

When running notebooks from the `notebooks/` directory, use `../data/XYZloan_default.csv` instead.

## Data Privacy

The dataset is excluded from version control. Please ensure that any use or redistribution complies with the original data provider's permissions.

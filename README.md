# Anomaly Detection in Arkansas State Vendor Spending

A public-sector data science project applying unsupervised anomaly detection to State of Arkansas vendor-payment records. The goal is to surface transactions that warrant a closer audit look and present the findings in a form a non-technical state employee or legislator can act on.

> **Status:** In progress. Last updated: April 2026.

## Why this project

Public spending is a high-stakes, high-volume domain where a small percentage of transactions can carry an outsized risk. This project demonstrates a pattern any state agency can apply to its own data:

1. Ingest a public spending dataset.
2. Clean and engineer features that capture transaction risk signals.
3. Apply unsupervised models (Isolation Forest, Local Outlier Factor) to flag anomalies.
4. Validate flagged transactions against statistical baselines and a hand-written narrative review.
5. Communicate the result in plain language for decision-makers.

The point is not to accuse anyone of fraud — most anomalies in real data are explainable. The point is to demonstrate a defensible, auditable pipeline that triages a giant dataset down to a short list a human can review.

## Dataset

- **Primary:** Arkansas Open Checkbook / Transparency portal — vendor-payment records.
- **Backup:** Comparable open-checkbook data from another U.S. state, normalized to the same schema.

A data dictionary will be published in `/data/data_dictionary.md` once the dataset is loaded and profiled.

## Tech stack

- **Language:** Python 3.11
- **Core libraries:** Pandas, NumPy, scikit-learn (IsolationForest, LocalOutlierFactor, StandardScaler)
- **Visualization:** Plotly Express, Matplotlib
- **Notebook environment:** Jupyter
- **Reproducibility:** pinned versions in `requirements.txt`

## Repository structure

```
ar-vendor-anomalies/
├── README.md                       This file
├── LICENSE                         MIT license
├── TOOLS.md                        Disclosure of AI-assistant usage
├── requirements.txt                Python dependencies
├── .gitignore                      Files Git should not track
├── data/                           Raw and cleaned datasets (large files via Git LFS)
│   └── .gitkeep
└── notebooks/
    └── 01_eda.ipynb                Exploratory data analysis (initial profiling)
```

Future notebooks will follow a clear numeric prefix convention (`02_clean_engineer.ipynb`, `03_model.ipynb`, `04_evaluate.ipynb`, `05_visualize.ipynb`).

## How to run

```bash
# 1. Clone
git clone https://github.com/Chapadapa/ar-vendor-anomalies.git
cd ar-vendor-anomalies

# 2. Set up a clean Python environment
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Launch Jupyter
jupyter notebook notebooks/01_eda.ipynb
```

## Findings

A 1-page executive summary will live at `findings/executive_summary.pdf` once the analysis is complete. The same findings will be available as an interactive notebook on Kaggle (link forthcoming).

## Author

**Calvin Chapple Sr** — U.S. Army veteran, cybersecurity engineer, and analytical generalist pivoting toward public-sector data science.
LinkedIn: [linkedin.com/in/calvin-chapple-sr](https://linkedin.com/in/calvin-chapple-sr)

## License

MIT — see `LICENSE`.

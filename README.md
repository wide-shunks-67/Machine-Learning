# Machine Learning Practice

A collection of notebooks and a small Streamlit demo covering supervised learning and common model-development topics.

## Repository map

- `Machine-Learning-Part-1/` — heart and insurance data exploration notebooks and CSV files.
- `Machine-Learning-Part-3/` — a KNN heart-disease demo and its saved preprocessing/model artifacts.
- `Machine_learning_part4/` — notebooks on clustering, ensemble learning, grid search, and PCA.

## Run the Streamlit demo

From the repository root:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install streamlit pandas scikit-learn joblib
cd Machine-Learning-Part-3
streamlit run app.py
```

The demo loads the three `.pkl` files in `Machine-Learning-Part-3`. Run it only with model artifacts from a trusted source.

## Notes

This repository is a learning notebook archive, not one packaged ML application. The notebooks may have separate data and environment requirements; those should be documented alongside any notebook promoted as a standalone project. The heart-risk demo is educational and not for medical use.

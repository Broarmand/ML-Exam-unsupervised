# Unsupervised Learning CAT – Deployed Models

**RP Kigali College – ICT Department**
Armand Ikirezi (26RP01866) · Mariam Nyirarukundo (26RP01395)

A Streamlit web app that deploys the two clustering models from the CAT:

| Page | Model | What it does |
|---|---|---|
| Q1 – Isoko customers | K-Means (k = 4) on 7 standardised features | Assigns a customer to one of 4 segments and recommends a promotion |
| Q2 – Maize farms | K-Means (k = 3) on 6 standardised features (log farm size) | Assigns a farm to one of 3 segments and recommends extension advice |

Each page can predict **one record** (form), **segment a whole CSV file** (upload/download), and **show the segment profiles** with a PCA chart.

## Files
| File | Purpose |
|---|---|
| `streamlit_app.py` | The web app |
| `isoko_segment_model.joblib`, `maize_segment_model.joblib` | Saved models (scaler + K-Means + PCA) exported from the notebooks |
| `isoko_customers.csv`, `rwanda_maize_yield_simulated.csv` | Training data. If a saved model cannot be loaded (different scikit-learn version), the app retrains it from these with the notebook's exact steps |
| `Q1_…ipynb`, `Q2_…ipynb` | The analysis notebooks |
| `requirements.txt` | Python packages for the deployment |

## Run locally
```
pip install -r requirements.txt
streamlit run streamlit_app.py
```

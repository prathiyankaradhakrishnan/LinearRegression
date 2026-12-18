 Advertising Sales Prediction — Linear Regression

This Streamlit app is based on the uploaded `LinearRegression.ipynb` notebook.

## Files
- `linear_regression_streamlit.py` — Streamlit application
- `requirements.txt` — required Python packages
- `README.md` — project and deployment instructions

## Dataset
Upload `advertising.csv` when the app opens.

The CSV must contain these columns:
- `TV`
- `Radio`
- `Newspaper`
- `Sales`

The notebook reads `advertising.csv` from a local Windows path. The CSV was not included with the uploaded notebook, so this app asks the user to upload it.

## Model details
- Feature: `TV`
- Target: `Sales`
- Train/test split: 70% / 30%
- `random_state=42`
- Algorithm: `LinearRegression` from scikit-learn
- Evaluation: R² Score, Mean Squared Error, Mean Absolute Error
- Visualisations: pair plots, correlation heatmap, and actual-vs-predicted scatter plot

## Run locally
```bash
pip install -r requirements.txt
streamlit run linear_regression_streamlit.py
```

## Deploy on Streamlit Community Cloud
1. Upload `linear_regression_streamlit.py`, `requirements.txt`, and `README.md` to the root of your GitHub repository.
2. Go to https://share.streamlit.io/
3. Create a new app and select your GitHub repository.
4. Select branch `main`.
5. Set Main file path to `linear_regression_streamlit.py`.
6. Deploy. When the app opens, upload `advertising.csv`.

# Telescope ML Classifiers

This project explores binary classification on the MAGIC Gamma Telescope dataset. The goal is to distinguish between gamma rays and hadrons based on telescope signal features.
Several machine learning models are trained and compared, including KNN, Naive Bayes, Logistic Regression, SVM, and a small Neural Network.

---

## Project Structure

```
.
├── data/
│   └── telescope_data.csv              # actual dataset
├── notebooks/
│   └── Clean.ipynb                   # Original notebook 
├── src/
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Dataset

- **Name:** MAGIC Gamma Telescope
- **Task:** Binary classification (gamma = 1, hadron = 0)
- **Features (10):** `fLength, fWidth, fSize, fConc, fConc1, fAsym, fM3Long, fM3Trans, fAlpha, fDist`
- **Rows:** ~19k  
- **File expected at:** `data/telescope_data.csv`

---

## Approach

- Split into 60% train / 20% validation / 20% test
- Standardized features using StandardScaler
- Handled class imbalance with RandomOverSampler (train only)
- Trained multiple models for comparison

---

## Models & Results

| Model | Accuracy |
|---|---|
| KNN (k=3) | 0.80 |
| Gaussian Naive Bayes | 0.71 |
| Logistic Regression | 0.78 |
| SVM (RBF kernel) | 0.85 |
| Neural Net (2×32 ReLU, Adam) | 0.86 |

> Metrics are from the classification reports printed in the notebook on the **test** split. Add more metrics (precision/recall/F1, ROC‑AUC, confusion matrix) under `assets/plots/` if you export them.

---

## Setup

1) Clone the repo and create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

2) Place the dataset at `data/telescope_data.csv` (same filename the notebook expects).

3) Open the notebook and run all cells:
```bash
jupyter notebook notebooks/Clean-2.ipynb
```

---

## Roadmap / Ideas

- Add ROC and PR curves
- Hyperparameter tuning for SVM & Logistic Regression
- Save trained models with joblib
- Build a small API demo using FastAPI

---

## License

MIT — see `LICENSE` for details.

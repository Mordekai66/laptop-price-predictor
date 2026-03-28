# 💻 Laptop Price Predictor

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?style=flat-square&logo=scikitlearn)
![Gradio](https://img.shields.io/badge/Gradio-UI-yellow?style=flat-square&logo=gradio)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Views](https://visitor-badge.laobi.icu/badge?page_id=Mordekai66.laptop-price-predictor)

Regression pipeline that predicts laptop prices from hardware specifications and brand. Trains and compares Linear Regression, Decision Tree, and Random Forest regressors, tunes hyperparameters via GridSearchCV, and exposes a Gradio interface for real-time price estimation.

---

## Features

- Preprocessing: median imputation for numeric columns, mode imputation for categorical, `LabelEncoder` per column, `StandardScaler` for numeric features
- Model comparison: Linear Regression vs. Decision Tree vs. Random Forest (MSE, MAE, R²)
- Hyperparameter tuning via `GridSearchCV` on Random Forest (`n_estimators`, `max_depth`) with 3-fold cross-validation
- Visualizations: price distribution, RAM vs. price scatter, brand box plot, actual vs. predicted scatter
- Interactive Gradio UI for live price prediction

---

## Dataset

File: `laptop_prices.csv`

| Feature | Type |
|---|---|
| Brand | Categorical — Acer, Apple, Asus, Dell, HP, Lenovo |
| Processor Type | Categorical — AMD Ryzen 3/5/7, Intel Core i3/i5/i7 |
| RAM Size (GB) | Numeric |
| Storage (GB) | Numeric |
| Screen Size (inches) | Numeric |
| Operating System | Categorical — Linux, macOS, Windows |
| **Price ($)** | **Target — continuous** |

---

## Setup

```bash
pip install -r requirements.txt
```

Place `laptop_prices.csv` in the same directory as the notebook, then run all cells.

---

## Gradio Interface

After running the final cell, a local web UI launches. Select brand, processor, and OS from dropdowns, enter numeric specs, and the Random Forest model returns the predicted laptop price.

---

## Project Structure

```
.
├── laptop_prices.ipynb
├── laptop_prices.csv
├── LICENSE
├── .gitignore
├── requirements.txt
└── README.md
```

---

## License

MIT — see [LICENSE](LICENSE) for full terms.
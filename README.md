<div align="center">

# 📈 NSE Stock Closing-Price Forecasting

### Deep-learning models for predicting the closing prices of five Indian market companies

![Python](https://img.shields.io/badge/Python-3.11.9-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.22.0-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

</div>

---

## 📌 Project Overview

This project compares **LSTM**, **CNN**, and a **Hybrid CNN-LSTM** model using historical closing-price data.

| Dataset | Companies | Models | Validation |
|:---:|:---:|:---:|:---:|
| 4,274 rows per company | 5 | 3 | 80 / 20 split |

---

## 🏢 Companies in the Study

| Sector | Company | Symbol |
|---|---|---|
| 🏦 Banking | ICICI Bank | `ICICIBANK.NS` |
| 💊 Pharmaceuticals | Sun Pharma | `SUNPHARMA.NS` |
| 🧪 Petroleum & Chemicals | GSFC | `GSFC.NS` |
| 💻 Software | RS Software | `RSSOFTWARE.NS` |
| 🧵 Textiles | Vardhman Polytex | `VARDMNPOLY.NS` |

---

## 🧠 Model Architectures

| Model | Architecture |
|---|---|
| **LSTM** | `LSTM (50) → Dense (1)` |
| **CNN** | `Conv1D (32) → MaxPooling1D → Flatten → Dense (32) → Dense (1)` |
| **Hybrid CNN-LSTM** | `Conv1D (32) → MaxPooling1D → LSTM (32) → Dense (1)` |

**Sequence window:** 60 previous closing prices  
**Training:** Up to 10 epochs with early stopping  
**Batch size:** 64  
**Date alignment:** 2002-08-12 to 2019-10-29

---

## 🏆 Test RMSE Results

> Lower RMSE indicates better predictive performance.

| Sector | Company | LSTM | CNN | Hybrid CNN-LSTM | Best Model |
|---|---|---:|---:|---:|---|
| Banking | ICICI Bank | 11.692 | 20.144 | **9.448** | Hybrid CNN-LSTM |
| Pharma | Sun Pharma | **27.568** | 62.619 | 35.705 | LSTM |
| Petroleum | GSFC | **5.727** | 6.528 | 8.358 | LSTM |
| Software | RS Software | **3.970** | 11.227 | 5.266 | LSTM |
| Textiles | Vardhman Polytex | **0.353** | 1.570 | 1.069 | LSTM |

**Key finding:** LSTM performs best for four of the five companies, while the hybrid CNN-LSTM model performs best for ICICI Bank.

---

## 📊 Closing-Price History

The complete common-date period is compared across all five companies.

<p align="center">
  <img src="assets/price-chart.png" alt="Closing-price history" width="95%">
</p>

---

## 📉 Training and Validation Loss

These graphs show how the LSTM, CNN, and hybrid CNN-LSTM models learned during training.

<p align="center">
  <img src="assets/evaluate-models.png" alt="Training and validation loss" width="95%">
</p>

---

## 🔮 Actual vs. Predicted Closing Prices

The following graphs compare actual test-set closing prices with predictions from all three models.

<p align="center">
  <img src="assets/evaluate-models-2.png" alt="Actual versus predicted closing prices" width="95%">
</p>

---

## 🛠️ Run the Project

```bash
# 1. Create and activate a virtual environment
py -3.11 -m venv .venv
.venv\Scripts\activate

# 2. Install the required packages
pip install pandas numpy matplotlib scikit-learn tensorflow yfinance python-docx jupyter

# 3. Launch Jupyter in VS Code
code .
```

1. Open [`stock_market.ipynb.ipynb`](stock_market.ipynb.ipynb).
2. Select the **Python 3.11.9** kernel.
3. Run every cell from top to bottom.
4. Review the RMSE table and generated graphs.

---

## ⚠️ Disclaimer

This project is for **educational and academic purposes only**. It provides historical model comparisons, not investment recommendations or financial advice.

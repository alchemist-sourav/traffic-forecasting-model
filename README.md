# 🚦 Traffic Volume Forecasting & Toll Road Financial Risk Analysis

> An end-to-end data science project that combines **time series forecasting** with **financial risk modeling** to evaluate the feasibility of toll road infrastructure investments.

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge\&logo=python)
![Prophet](https://img.shields.io/badge/Prophet-Time%20Series-2E8B57?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge\&logo=pandas)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📖 Overview

Traffic demand forecasting plays a critical role in transportation planning and infrastructure financing. This project predicts future traffic volumes using the **Metro Interstate Traffic Volume Dataset** and applies the forecasts to estimate toll revenue, assess debt repayment capability, and analyze financial risk under multiple economic scenarios.

The project demonstrates how machine learning and financial analytics can be integrated to support data-driven infrastructure investment decisions.

---

## ✨ Features

* 📊 Exploratory Data Analysis (EDA)
* 📅 Time Series Forecasting using Prophet
* 🚗 90-Day Traffic Volume Prediction
* 💰 Toll Revenue Estimation
* 📈 Debt Service Coverage Ratio (DSCR) Analysis
* 🏦 Credit Rating Classification
* ⚠️ Financial Risk Scoring
* 📉 Stress Testing & Scenario Analysis
* 📊 Financial Visualization

---

## 🏗️ Project Architecture

```text
Metro Interstate Traffic Dataset
                │
                ▼
      Data Cleaning & Feature Engineering
                │
                ▼
      Exploratory Data Analysis (EDA)
                │
                ▼
      Prophet Time Series Model
                │
                ▼
      90-Day Traffic Forecast
                │
                ▼
      Revenue Estimation
                │
                ▼
      Financial Analysis
                │
     ┌──────────┴──────────┐
     ▼                     ▼
 DSCR Calculation     Credit Rating
     │                     │
     └──────────┬──────────┘
                ▼
      Stress Testing & Risk Analysis
```

---

## 📂 Repository Structure

```text
traffic-forecasting-model/
│
├── Traffic_Forecasting.ipynb      # Google Colab Notebook
├── traffic_forecast_model.pkl     # Trained Prophet Model
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## 🛠️ Tech Stack

| Category                | Technology             |
| ----------------------- | ---------------------- |
| Programming Language    | Python                 |
| Notebook Environment    | Google Colab / Jupyter |
| Time Series Forecasting | Prophet                |
| Data Processing         | Pandas, NumPy          |
| Visualization           | Matplotlib             |
| Model Serialization     | Joblib                 |
| Version Control         | Git & GitHub           |

---

## 📊 Dataset

**Metro Interstate Traffic Volume Dataset**

The dataset contains historical traffic observations collected from the Metro Interstate highway and includes traffic counts alongside weather and temporal attributes.

### Features

* Date & Time
* Temperature
* Rainfall
* Snowfall
* Cloud Cover
* Holiday Indicator
* Weather Condition
* Traffic Volume (Target)

---

## 🔬 Methodology

### 1. Data Preprocessing

* Loaded and cleaned historical traffic data.
* Converted timestamps into datetime format.
* Generated temporal features:

  * Year
  * Month
  * Day
  * Hour
  * Weekday
  * Holiday Indicator

### 2. Exploratory Data Analysis

* Daily traffic trends
* Seasonal behavior
* Distribution analysis
* Missing value inspection

### 3. Forecasting

A **Prophet** model was trained to capture:

* Trend
* Seasonality
* Holiday effects

The trained model forecasts traffic volume for the next **90 days**.

### 4. Financial Analysis

Predicted traffic volume is converted into projected toll revenue using a predefined toll rate.

Financial metrics include:

* Annual Revenue
* Operating Costs
* Debt Service
* Debt Service Coverage Ratio (DSCR)

### 5. Risk Assessment

Financial performance is translated into:

* Credit Ratings
* Risk Scores
* Project Viability Assessment

### 6. Stress Testing

The project evaluates resilience under multiple scenarios:

| Scenario            | Description                                |
| ------------------- | ------------------------------------------ |
| Base Case           | No financial shocks                        |
| Traffic Shock       | 20% reduction in traffic revenue           |
| Interest Rate Shock | 15% increase in debt service               |
| Cost Overrun        | 25% increase in operating expenses         |
| Recession           | Combined revenue decline and debt increase |

---

## 📈 Results

The analysis demonstrates that:

* The forecasting model effectively captures traffic trends and seasonality.
* Base-case financial performance indicates acceptable debt repayment capability.
* Revenue declines significantly impact DSCR and project creditworthiness.
* Stress testing highlights the importance of contingency planning for infrastructure investments.

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/Alchemist1910/traffic-forecasting-model.git
cd traffic-forecasting-model
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Notebook

Open the notebook in:

* Google Colab
* Jupyter Notebook
* VS Code Notebook

---

## 📚 Future Enhancements

* Deploy forecasting model using FastAPI
* Build an interactive Streamlit dashboard
* Compare Prophet with ARIMA, LSTM, and XGBoost
* Integrate real-time traffic APIs
* Implement dynamic toll pricing simulations
* Add Monte Carlo financial risk simulations

---

## 👨‍💻 Author

**Sourav S**

B.Tech – Artificial Intelligence & Data Science

* GitHub: https://github.com/Alchemist1910
* Portfolio: https://souravportfoli.vercel.app

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ **If you found this project useful, consider giving the repository a star!**

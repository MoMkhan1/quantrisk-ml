# quantrisk-ml

Quantitative Portfolio Risk Analysis with Machine Learning

---

## Project Overview

This repository provides a research-oriented framework for portfolio-level risk analysis using Machine Learning (ML) and quantitative finance techniques.  
It integrates ML-based return forecasting with classical risk measures such as Value-at-Risk (VaR), Monte Carlo simulation, and stress testing, reflecting workflows used in asset management, banking, and financial research.

The project is modular, reproducible, and professional, emphasizing clarity, visualization, and real-world relevance.

---

## Project Objectives

- ML-Based Portfolio Return Forecasting
  - Random Forest
  - LSTM (Deep Learning)
  - Extensible to ARIMA and other models
- Portfolio Value-at-Risk (VaR) Estimation
  - Historical Simulation
  - Monte Carlo Simulation using ML-predicted returns
- Stress Testing & Scenario Analysis
  - Mild, severe, and extreme market shocks
- Professional Implementation
  - Modular notebooks
  - Reproducible experiments
  - Clear separation of data, models, and outputs

---

## Skills Demonstrated

### Quantitative Finance & Risk Management
- Portfolio Value-at-Risk (VaR)
- Monte Carlo simulation
- Stress testing and tail risk analysis

### Machine Learning for Finance
- Random Forest regression
- LSTM time-series forecasting
- Feature scaling and train–test pipelines

### Scientific Python
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- TensorFlow / Keras

### Research & Engineering Practices
- Modular notebook workflow
- Reproducible experiments
- Clear separation of data, models, and outputs

---

## Repository Structure

quantrisk-ml/
│
├── notebooks/
│ ├── 01_data_preparation.ipynb # Data generation, cleaning, and return computation
│ ├── 02_ml_return_forecasting.ipynb # ML models for return prediction
│ ├── 03_var_historical.ipynb # Historical simulation VaR
│ ├── 04_var_monte_carlo.ipynb # Monte Carlo VaR using ML forecasts
│ └── 05_stress_testing.ipynb # Scenario analysis and stress testing
│
├── data/
│ ├── portfolio_prices.csv
│ ├── portfolio_returns.csv
│ └── predicted_returns.csv
│
├── charts/
│ ├── rf_returns_prediction.png
│ ├── lstm_returns_prediction.png
│ ├── var_historical.png
│ ├── var_monte_carlo.png
│ └── stress_testing.png
│
├── utils/
│ └── risk_metrics.py # Functions for VaR and risk metrics
│
├── requirements.txt
├── README.md
└── LICENSE


---

## Notebook Overview

1. 01_data_preparation.ipynb  
   - Generates synthetic multi-asset price data  
   - Computes daily portfolio returns  
   - Saves clean datasets for downstream analysis

2. 02_ml_return_forecasting.ipynb  
   - Trains Random Forest and LSTM models  
   - Forecasts one-step-ahead portfolio returns  
   - Saves predicted returns for risk modeling

3. 03_var_historical.ipynb  
   - Computes Historical Simulation VaR  
   - Visualizes empirical loss distribution  
   - Estimates tail risk at multiple confidence levels

4. 04_var_monte_carlo.ipynb  
   - Simulates portfolio returns using Monte Carlo methods  
   - Estimates forward-looking VaR  
   - Compares distributional properties with historical VaR

5. 05_stress_testing.ipynb  
   - Applies extreme market scenarios  
   - Evaluates portfolio robustness under stress  
   - Highlights nonlinear risk amplification

---

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/MoMkhan1/quantrisk-ml.git
cd quantrisk-ml

    Install dependencies:

pip install -r requirements.txt

    Launch Jupyter Notebook:

jupyter notebook

    Run notebooks in the following order:

01_data_preparation.ipynb
02_ml_return_forecasting.ipynb
03_var_historical.ipynb
04_var_monte_carlo.ipynb
05_stress_testing.ipynb

    Generated data will appear in:

data/

    Generated figures will appear in:

charts/

Results Preview
Machine Learning Return Forecasting

Random Forest Forecast
RF Returns Prediction

LSTM Forecast
LSTM Returns Prediction
Historical Value-at-Risk (VaR)

Empirical Loss Distribution
Historical VaR
Monte Carlo Value-at-Risk (VaR)

Simulated Portfolio Losses
Monte Carlo VaR
Stress Testing & Scenario Analysis

Portfolio Losses Under Extreme Scenarios
Stress Testing
Key Insights

    Machine learning enhances forward-looking risk estimation

    LSTM models capture temporal dependence in financial returns

    Monte Carlo VaR provides smoother tail estimates than historical methods

    Stress testing reveals nonlinear loss amplification under extreme conditions

Notes

    All risk metrics are computed at the portfolio level

    No accounting background is required; all methods are mathematically defined

    Synthetic data ensures full reproducibility

    Structure mirrors workflows used in professional quantitative risk teams

Project Status

    Core ML-driven portfolio risk pipeline implemented

    Planned extensions:

        Portfolio optimization

        Derivative Greeks (Delta, Gamma)

        Real market data integration

        Advanced tail risk models (EVT, CVaR)

Contact

Author: Mohammed Moniruzzaman Khan
Email: zaman.khan123rd@gmail.com
GitHub: MoMkhan1
LinkedIn: Mohammed Moniruzzaman Khan
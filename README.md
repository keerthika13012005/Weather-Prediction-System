# 🌡️ Weather Prediction System

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Machine Learning](https://img.shields.io/badge/Focus-Machine%20Learning-green?style=for-the-badge)](https://github.com/topics/machine-learning)

## 📌 Project Overview
Traditional weather forecasting often relies on complex physical models. This project demonstrates an **AI-driven approach** to meteorology. Using historical data, I built a predictive model that identifies patterns in atmospheric changes to forecast temperature and humidity levels.

**Key Achievement:** The model successfully reached an accuracy rate of **over 85%** during testing.

## 🚀 Features
- **Predictive Analytics:** Uses historical meteorological data to forecast future trends.
- **Regression Modeling:** Implemented advanced regression techniques to map the relationship between time, humidity, and temperature.
- **Data-Driven Insights:** Automates the pattern discovery process that traditional models often miss.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** - `Scikit-learn`: For implementing and tuning the regression model.
  - `Pandas`: For data cleaning and feature engineering.
  - `NumPy`: For numerical computations.
  - `Matplotlib/Seaborn`: For visualizing weather trends and model performance.
- **Environment:** Jupyter Notebook / Google Colab.

## 📊 Methodology
1. **Data Preprocessing:** Cleaned and normalized historical weather datasets to ensure model stability.
2. **Feature Engineering:** Selected key atmospheric indicators (like pressure and wind speed) to improve the prediction of temperature and humidity.
3. **Model Selection:** Experimented with various regression algorithms to find the best fit for time-series forecasting.
4. **Evaluation:** Used metrics like Mean Squared Error (MSE) and R-squared to validate the **85% accuracy** benchmark.

## 📂 Project Structure
```text
├── Data/               # Historical weather datasets
├── Notebooks/          # Jupyter notebooks with data analysis & model training
├── Models/             # Saved trained models (.pkl files)
├── README.md           # Project documentation
└── requirements.txt    # Necessary Python libraries

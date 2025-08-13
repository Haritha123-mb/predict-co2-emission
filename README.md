# CO₂ Emission by Cars  
End-to-end ML model predicting CO₂ emissions from cars using features like engine size, cylinders, vehicle class, and fuel consumption.  

## Overview  
This project builds and evaluates regression models to estimate CO₂ emissions and analyze feature impact.  


## Dataset  
- Source: [Government of Canada](https://www.kaggle.com/datasets/debajyotipodder/co2-emission-by-vehicles)  
- Cleaned data: [final_co2.csv](https://raw.githubusercontent.com/d0r1h/CO2-Emission-by-Cars/main/final_co2.csv)  
- Size: 7,385 rows × 12 columns  

## Notebooks  
| Notebook | Colab | Kaggle |
| --- | --- | --- |
| CO₂ Emission | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/d0r1h/CO2-Emission-by-Cars/blob/main/notebook/co2-emission-by-cars.ipynb) | [![Kaggle](https://kaggle.com/static/images/open-in-kaggle.svg)](https://www.kaggle.com/code/undersc0re/co2-emission-by-cars) |  

## Models  
- OLS Regression  
- Ridge Regression *(best, α=0.5, lowest RMSE)*  
- Lasso Regression  
- Elastic Net Regression  


## Tech Stack  
- **Python**: 3.7  
- **Libraries**: pandas, numpy, seaborn, sklearn, mlxtend, statsmodels  
- **Deployment**: Heroku  

| Model_Name | Alpha (Wherever Required) | l1-ratio | R-Squared | Adj. R-Squared | Train_RMSE | Test_RMSE | Test_MAPE |
|------------|---------------------------|----------|-----------|----------------|------------|-----------|-----------|
| Ridge Regression (with alpha = 0.5) | 0.500000 | - | 0.992608 | 0.992546 | 4.320100 | **4.942400** | **1.295323** |
| Elastic Net Regression (using GridSearchCV) | 0.000100 | 0.550000 | 0.992638 | 0.992576 | 4.314400 | 4.944500 | 1.298407 |
| Ridge Regression (with alpha = 0.1) | 0.100000 | - | 0.992642 | 0.992582 | 4.314000 | 4.946100 | 1.299821 |
| Ridge Regression (using GridSearchCV) | 0.010000 | - | 0.992643 | 0.992581 | 4.309900 | 4.948600 | 1.301376 |
| Lasso Regression (using GridSearchCV) | 0.001000 | - | 0.992646 | 0.992580 | 4.310200 | 4.949500 | 1.300885 |
| Ridge Regression (with alpha = 1) | 1 | - | 0.992512 | 0.992449 | 4.348300 | 4.952200 | 1.294861 |
| Linear Regression (using SGD) | - | - | 0.992431 | 0.992367 | 4.371600 | 4.985600 | 1.316064 |
| Ridge Regression (with alpha = 2) | 2 | - | 0.992207 | 0.992142 | 4.446000 | 5.010900 | 1.302842 |
| Lasso Regression | 0.05 | - | 0.904670 | 0.903902 | 4.905500 | 5.514400 | 1.458071 |
| Elastic Net Regression | 0.1 | 0.55 | 0.903067 | 0.902251 | 15.644600 | 15.569600 | 4.825320 |
| Elastic Net Regression | 0.1 | 0.1 | 0.852578 | 0.851336 | 19.293500 | 19.162600 | 6.153716 |
| Elastic Net Regression | 0.1 | 0.01 | 0.843006 | 0.841683 | 19.910000 | 19.774300 | 6.382421 |

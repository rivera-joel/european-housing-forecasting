# European Housing Supply Analysis & Forecasting

**Data Analytics | Machine Learning | Python**

## Project Overview

Housing availability is one of the major social challenges in Europe, particularly in Ireland.

This project explores the historical evolution of residential building permits across the European Union and evaluates whether historical data can be used to predict the number of homes authorised for construction in the following year.

## Objectives

- Analyse European residential construction trends.
- Identify differences and patterns across EU countries.
- Conduct a specific case study on Ireland.
- Develop and compare Machine Learning models.
- Generate predictions for 2026.

## Dataset

| Attribute | Details |
|---|---|
| Source | Eurostat |
| Original observations | 37,720 |
| Final observations | 567 |
| Countries analysed | 27 |
| Period analysed | 2005–2025 |
| Frequency | Annual |

[Eurostat — Original Dataset](https://ec.europa.eu/eurostat/databrowser/view/sts_cobp_a/default/table?lang=en)

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## Methodology

1. **Data Cleaning:** filtering, missing values, duplicates and variable selection.
2. **Exploratory Data Analysis:** descriptive statistics, distribution analysis, outlier detection and data visualisation.
3. **Feature Engineering:** creation of the target variable using consecutive annual observations.
4. **Machine Learning:** Linear Regression and Decision Tree Regression.
5. **Model Evaluation:** chronological 70/30 training and testing split, regression metrics and baseline comparison.
6. **Forecasting:** final model training and predictions for 2026.

## Key Findings

- European residential building permits remain considerably below their 2006 peak.
- Ireland experienced a 93.7% decrease in authorised homes between 2005 and 2012.
- Ireland recorded 35,000 authorised homes in 2025, approximately 65% below its 2005 level.
- A strong positive correlation of 0.9707 was identified between consecutive annual observations.

## Model Performance

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Baseline | 9.846 | 378.643 | 19.459 | 0.953 |
| Linear Regression | 9.939 | 359.571 | 18.962 | 0.956 |
| Decision Tree | 12.681 | 719.077 | 26.816 | 0.911 |

Linear Regression outperformed Decision Tree across all four evaluation metrics. However, the improvement compared to the baseline was limited.

## 2026 Forecast — Ireland

| Method | Authorised homes |
|---|---:|
| Actual 2025 | 35,000 |
| Linear Regression 2026 | 35,130 |
| Decision Tree 2026 | 38,170 |

These figures represent model estimates rather than confirmed construction activity.
## Data Visualisations

### European Housing Trends

![European Housing Trends](visualisations/eu_housing_trends.png)

### Predictions for 2026

![Housing Forecast](visualisations/housing_forecast_2026.png)

[View all project visualisations](visualisations/README.md)

## Future Development

- Automated data extraction through the Eurostat API.
- Integration of quarterly data.
- Additional demographic and economic variables.
- Advanced feature engineering.
- Hyperparameter optimisation.
- Additional Machine Learning models.
- Interactive forecasting application.

## Project Files

- [Analysis and Machine Learning Notebook](notebooks/european_housing_forecasting.ipynb)
- [Original Dataset](data/estat_sts_cobp_a_en.csv)
- [Dataset Documentation](data/README.md)

## Reproducing the Analysis

Open the notebook in Google Colab, download the original CSV from the data folder and upload it to the Colab session before running the cells.

## Author

**Joel Rivera**

Data Analytics | Business Intelligence | Machine Learning

[GitHub Profile](https://github.com/rivera-joel)

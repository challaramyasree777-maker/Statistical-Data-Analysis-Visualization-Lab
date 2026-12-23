# Statistical Data Analysis & Visualization Lab

**III Semester · B.E. Artificial Intelligence and Machine Learning · BMS Institute of Technology and Management**  
**Course code:** `1BAIL307A`

A collection of Python/Jupyter experiments for the Statistical Data Analysis & Visualization Laboratory. This repository contains the eight core lab programs (`Lab1.ipynb`–`Lab8.ipynb`) and six open-ended case studies (`OE1`–`OE6`).

The original eight lab notebooks are retained. The open-ended notebooks are adapted from the worked notebooks in the companion [SDAV workshop repository](https://github.com/challaramyasree777-maker/sdav-workshop); the workshop repository itself has not been changed.

## Open-ended laboratory programs

Open a notebook in GitHub to preview its code, explanations, tables and saved results. Use the Colab badge to run it.

| Program | Case study | Main statistical work | Notebook |
|---|---|---|---|
| OE1 | Spam Detection | Conditional probability, Bayes' theorem, Bag of Words, Multinomial Naive Bayes, confusion matrix, precision, recall and F1-score | [OE1 notebook](OE1_Spam_Detection.ipynb) |
| OE2 | Manufacturing Quality Control | Poisson and Normal distributions, goodness-of-fit tests, SECOM sensor data, Pass/Fail comparison, effect size and t-test | [OE2 notebook](OE2_Manufacturing_Quality_Control.ipynb) |
| OE3 | House Price Prediction | Exploratory analysis, Pearson and Spearman correlation, least-squares regression, prediction errors and residual diagnostics | [OE3 notebook](OE3_House_Price_Prediction.ipynb) |
| OE4 | Student Performance Analysis | Descriptive analysis, one-/two-sample and paired t-tests, confidence interval, Chi-square test, correlation and regression diagnostics | [OE4 notebook](OE4_Student_Performance_Analysis.ipynb) |
| OE5 | Stock Market Analysis | Simple and log returns, distribution and normality analysis, decomposition, stationarity, ADF, ACF/PACF, ARIMA forecasts and error metrics | [OE5 notebook](OE5_Stock_Market_Analysis.ipynb) |
| OE6 | COVID-19 Data Analysis | OWID country-level data preparation, cumulative and daily case plots, 7-day moving average, correlation and linear regression | [OE6 notebook](OE6_COVID_19_Data_Analysis.ipynb) |

### Run in Google Colab

Each notebook begins with an **Open in Colab** badge. Select it to open that notebook directly in Google Colab. Run the cells from top to bottom.

### Run locally

Use Python 3 with Jupyter Notebook or JupyterLab. The workshop source environment specifies Python 3.13.

```bash
python -m pip install jupyterlab numpy pandas scipy matplotlib seaborn scikit-learn statsmodels yfinance wordcloud
jupyter lab
```

Open the required `.ipynb` file and execute its cells in order. Some notebooks retrieve datasets from public sources, so an internet connection is required for the first data-loading step.

## Dataset sources

- **OE1 — SMS Spam:** UCI SMS Spam Collection; downloaded by the notebook from the UCI dataset archive.
- **OE2 — Manufacturing:** synthetic Poisson/Normal examples generated in the notebook, plus the SECOM sensor and label files loaded from the companion workshop repository.
- **OE3 — House prices:** Ames Housing `train.csv`, loaded from the companion workshop repository.
- **OE4 — Student performance:** UCI Student Performance mathematics dataset, loaded from the companion workshop repository.
- **OE5 — Stock market:** three years of Infosys (`INFY.NS`) daily market data retrieved through Yahoo Finance using `yfinance`. The downloaded CSV is saved beside the notebook when the relevant cell is run.
- **OE6 — COVID-19:** Our World in Data public COVID-19 dataset. The notebook uses India by default; the selected country can be changed in the code.

The notebooks retain saved execution results from the workshop wherever available. OE6 uses a live, regularly updated dataset and has no saved execution outputs in the source notebook; run it to generate current tables and plots. Live data can change, so numerical results may differ between runs.

## Core laboratory programs

The original core experiments remain in their existing notebooks:

| Program | Notebook |
|---|---|
| Lab 1 — Probability, conditional probability and Bayes' theorem | [Lab1.ipynb](Lab1.ipynb) |
| Lab 2 — Discrete probability distributions | [Lab2.ipynb](Lab2.ipynb) |
| Lab 3 — Continuous probability distributions and CLT | [Lab3.ipynb](Lab3.ipynb) |
| Lab 4 — Curve fitting by least squares | [Lab4.ipynb](Lab4.ipynb) |
| Lab 5 — Correlation and regression | [Lab5.ipynb](Lab5.ipynb) |
| Lab 6 — Sampling distributions, Z-test and confidence intervals | [Lab6.ipynb](Lab6.ipynb) |
| Lab 7 — t-tests and Chi-square tests | [Lab7.ipynb](Lab7.ipynb) |
| Lab 8 — Time-series analysis, smoothing and ARMA modelling | [Lab8.ipynb](Lab8.ipynb) |

## Important scope note

The OE6 notebook follows the current workshop implementation. That implementation includes data preparation, time-series visualisation, a 7-day moving average, correlation and simple linear regression. It does **not** currently implement Bayesian analysis, distribution fitting or hypothesis testing, although those topics appear in the OE6 evidence guide supplied for the lab report. They have not been added here so that this notebook remains faithful to the workshop source.

## Reproducibility

- Execute notebooks from top to bottom so that variables are defined in order.
- Check each notebook's dataset notes before interpreting results.
- Treat results from live sources (Yahoo Finance and Our World in Data) as retrieval-date dependent.
- Distinguish synthetic teaching data from external datasets when documenting findings.
- Use the notebook's plots, statistical outputs and discussion notes when preparing the corresponding lab record.

**Companion source:** [SDAV workshop — notebooks, datasets and student resources](https://github.com/challaramyasree777-maker/sdav-workshop).

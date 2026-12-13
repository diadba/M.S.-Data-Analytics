# D213 – Advanced Data Analytics

*Western Governors University, M.S. Data Analytics*

> Advanced Data Analytics prepares students for career-long growth in steadily advancing tools and techniques and provides emerging concepts in data analysis. This course hones the mental and theoretical flexibility that will be required of analysts in the coming decades while grounding their approach firmly in ethical and organizational-need-focused practice. Topics include machine learning, neural networks, randomness, and unconventional data sources.
>
> *WGU course description*

## Task 1: Time Series Forecasting

Forecasts hospital revenue from two years of daily data to help plan around readmission penalties.

- Checks stationarity, examines autocorrelation and seasonality, and splits the series into training and test sets.
- **Result:** an ARIMA(1, 0, 0) model with a test mean squared error of about 0.51, producing a 30-day forecast with 95% confidence intervals.

## Task 2: Sentiment Analysis with a Neural Network

Classifies Yelp restaurant reviews as positive or negative.

- Cleans and tokenizes the text (NLTK), pads the sequences, and trains a convolutional neural network with an embedding layer, using early stopping.
- **Result:** about 80% accuracy. The trained model is saved in both `.keras` and `.h5` formats.

**Built with:** Python, pandas, statsmodels, scikit-learn, TensorFlow/Keras, NLTK, matplotlib, seaborn, Jupyter.

## Files

| File | Description |
|---|---|
| [Task 1 - Time Series Modeling/D213PA1.ipynb](Task%201%20-%20Time%20Series%20Modeling/D213PA1.ipynb) | Time series notebook (also as [PDF](Task%201%20-%20Time%20Series%20Modeling/D213PA1.pdf)) |
| [Task 1 - Time Series Modeling/](Task%201%20-%20Time%20Series%20Modeling) `*.csv` | Training and test splits of the revenue series |
| [Task 2 - Sentiment Analysis Using Neural Networks/D213PA2.ipynb](Task%202%20-%20Sentiment%20Analysis%20Using%20Neural%20Networks/D213PA2.ipynb) | Sentiment analysis notebook (also as [PDF](Task%202%20-%20Sentiment%20Analysis%20Using%20Neural%20Networks/D213PA2.pdf)) |
| [Task 2 - Sentiment Analysis Using Neural Networks/Yelp_CNNs.keras](Task%202%20-%20Sentiment%20Analysis%20Using%20Neural%20Networks/Yelp_CNNs.keras) | Trained model (also as `Yelp_CNNs.h5`) |
| [Task 2 - Sentiment Analysis Using Neural Networks/yelp_labelled.txt](Task%202%20-%20Sentiment%20Analysis%20Using%20Neural%20Networks/yelp_labelled.txt) | Labeled Yelp reviews (also prepared as `prepared_yelp_dataset.csv`) |

## Competencies

- **Constructing neural networks** (4030.7.1): The graduate builds neural networks in the context of machine-learning modeling.
- **Time series analysis** (4030.7.2): The graduate applies time series models in generating forecasts.
- **Natural language processing** (4030.7.3): The graduate extracts insights from text data using effective and appropriate natural language processing (NLP) models.

---

[← All courses](../README.md)

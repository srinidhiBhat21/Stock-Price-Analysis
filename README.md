# Stock-Price-Analysis

Link; https://roadmap.sh/projects/stock-price-time-series
## Project Overview

I worked on analysing historical stock market data for **Apple (AAPL)** and **Microsoft (MSFT)** using Python.

The project focuses on exploring stock price movements, resampling time-series data, calculating moving averages, and comparing trading volumes.

Historical stock data was downloaded using the `yfinance` library, while Pandas was used for data manipulation and Matplotlib for visualisation.

## Objectives

- Download historical stock data for two companies.
- Explore and understand the stock datasets.
- Visualise daily closing prices.
- Resample daily data into weekly and monthly frequencies.
- Calculate 20-day and 200-day moving averages.
- Compare average and total trading volumes.
- Identify the highest and lowest closing prices.

## Technologies Used

- Python
- Pandas
- NumPy
- yfinance
- Matplotlib
- Jupyter Notebook

## Dataset

The historical stock data was retrieved using Yahoo Finance through the `yfinance` Python library.

| Company | Ticker |
|---|---|
| Apple | AAPL |
| Microsoft | MSFT |

- Period: 5 years
- Data range in the downloaded dataset: December 2021 – November 2026
- Records: 1,254 rows per company
- Stock fields: Open, High, Low, Close, Volume

The data was downloaded with `auto_adjust=True`, so the OHLC prices are adjusted historical prices.

## Project Workflow

### 1. Importing Libraries

Imported the required libraries:

- Pandas for data manipulation.
- NumPy for numerical operations.
- yfinance for downloading stock data.
- Matplotlib for creating visualisations.

### 2. Downloading Historical Stock Data

Used `yf.download()` to retrieve five years of historical stock data for Apple and Microsoft.

```python
apple = yf.download("AAPL", period="5y", auto_adjust=True)
microsoft = yf.download("MSFT", period="5y", auto_adjust=True)
```

### 3. Data Exploration

Explored the downloaded datasets using:

- `.head()` to view the first few records.
- `.shape` to check the number of rows and columns.
- `.index` to inspect the date index.
- `.info()` to understand data types and structure.
- `.isnull().sum()` to check missing values.
- `.describe()` to generate descriptive statistics.

The downloaded data contained 1,254 records for each company.

### 4. Daily Closing Price Comparison

Created a line chart to compare Apple's and Microsoft's daily closing stock prices over the five-year period.

This helped visualise how both companies' stock prices changed over time.

### 5. Weekly and Monthly Resampling

Used Pandas `.resample()` to convert daily stock data into weekly and monthly frequencies.

Weekly resampling:

```python
apple_weekly = apple.resample('W').last()
microsoft_weekly = microsoft.resample('W').last()
```

Monthly resampling:

```python
apple_monthly = apple.resample('ME').last()
microsoft_monthly = microsoft.resample('ME').last()
```

Selected the last available trading record in each period to represent the weekly and monthly closing prices.

Created separate line charts to compare weekly and monthly price movements.

### 6. Moving Average Calculation

Calculated 20-day and 200-day moving averages using Pandas `.rolling()`.

```python
apple['MA20'] = apple['Close'].rolling(window=20).mean()
apple['MA200'] = apple['Close'].rolling(window=200).mean()

microsoft['MA20'] = microsoft['Close'].rolling(window=20).mean()
microsoft['MA200'] = microsoft['Close'].rolling(window=200).mean()
```

- **20-Day Moving Average:** Helps observe shorter-term price trends.
- **200-Day Moving Average:** Helps observe longer-term price trends.

Visualised Apple's closing price along with its two moving averages.

### 7. Trading Volume Analysis

Compared the average and total trading volumes of Apple and Microsoft.

Average trading volume:

```python
apple['Volume'].mean()
microsoft['Volume'].mean()
```

Total trading volume:

```python
apple['Volume'].sum()
microsoft['Volume'].sum()
```

Created a bar chart to compare the average daily trading volume of both companies.

### 8. Highest and Lowest Closing Prices

Identified the maximum and minimum closing prices for both companies using:

```python
apple['Close'].max()
apple['Close'].min()

microsoft['Close'].max()
microsoft['Close'].min()
```

## Key Findings

Based on the downloaded historical data:

- Apple's average daily trading volume was approximately 62.48 million shares.
- Microsoft's average daily trading volume was approximately 26.88 million shares.
- Apple's total trading volume was approximately 78.35 billion shares.
- Microsoft's total trading volume was approximately 33.71 billion shares.
- Apple's highest closing price in the dataset was approximately $358.54.
- Apple's lowest closing price was approximately $122.73.
- Microsoft's highest closing price was approximately $554.73.
- Microsoft's lowest closing price was approximately $206.94.

These observations describe the downloaded historical dataset and are not predictions of future stock performance.

## Visualisations Created

1. Apple vs Microsoft Daily Closing Prices
2. Weekly Closing Price Comparison
3. Monthly Closing Price Comparison
4. Apple Stock Price with 20-Day and 200-Day Moving Averages
5. Average Daily Trading Volume Comparison

## How to Run the Project

1. Clone this repository:

```bash
git clone <your-repository-link>
```

2. Install the required libraries:

```bash
pip install pandas numpy yfinance matplotlib
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `StockMarket.ipynb` and run the cells.

**Note:** An internet connection is required to download historical stock data using yfinance.

## What I Learned

Through this project, I gained practical experience with:

- Retrieving financial data using Python.
- Working with time-series datasets.
- Handling date indexes and resampling data.
- Applying rolling window calculations.
- Calculating moving averages.
- Comparing stock prices and trading volumes.
- Creating financial data visualisations using Matplotlib.

## Conclusion

This project helped me understand how Python libraries such as Pandas, yfinance, and Matplotlib can be used together for historical stock market analysis.



#  Trader Performance vs Market Sentiment Analysis

## Overview

This project was completed as part of the **Primetrade.ai Data Science Intern Assignment**.

The objective of this project is to analyze whether **Bitcoin market sentiment (Fear & Greed)** influences trader behavior and trading performance on the Hyperliquid platform.

Using historical trading data and the Fear & Greed Index, I cleaned, merged, analyzed, and visualized the data to identify meaningful patterns that could help support better trading decisions.

---

## Project Objective

The main goals of this analysis were to:

- Clean and prepare both datasets
- Merge trader data with daily market sentiment
- Compare trader performance across different market sentiment conditions
- Analyze changes in trading behavior
- Identify different trader segments
- Suggest simple, data-driven trading strategies

---

## Dataset

### 1. Bitcoin Market Sentiment Dataset

Contains the daily Bitcoin Fear & Greed Index.

Columns include:

- timestamp
- value
- classification
- date

---

### 2. Hyperliquid Historical Trader Dataset

Contains historical trading records such as:

- Account
- Coin
- Trade Size
- Execution Price
- Size Tokens
- Size USD
- Side
- Timestamp IST
- Start Position
- Direction
- Closed PnL
- Transcation Hash
- Order ID
- Crossed
- Fee
- Trade ID
- Timestamp

---

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

The project was completed in the following steps:

1. Loaded both datasets
2. Performed data cleaning
3. Checked missing values and duplicates
4. Converted timestamps into a common date format
5. Merged both datasets using the trading date
6. Created required metrics such as:
   - Daily PnL
   - Win Rate
   - Average Trade Size
   - Number of Trades
   - Long vs Short Ratio
7. Compared trader performance across different market sentiments
8. Performed trader segmentation
9. Generated business insights and strategy recommendations

---

## Key Findings

Some interesting observations from the analysis include:

- Extreme Greed days showed the highest average realized PnL.
- Traders were most active during Fear periods.
- Average trade size was highest during Fear.
- Traders preferred Long positions during Fear and Short positions during Greed.
- Trader behavior clearly changed with market sentiment.

---

## Project Structure

```
Trader_Sentiment_Analysis/
│
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── Trader_Sentiment_Analysis.ipynb
├── README.md
└── requirements.txt
```

---

## How to Run

### 1. Clone this repository

```bash
git clone <repository-link>
```

### 2. Open the project folder

```bash
cd Trader_Sentiment_Analysis
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Trader_Sentiment_Analysis.ipynb
```

Run the notebook from top to bottom.

---

## Note

The provided trading dataset did not contain a **Leverage** column, so leverage-based analysis could not be performed. Instead, the analysis focused on the available trading behavior metrics.

---

## About Me

I am currently learning Data Analytics and Data Science, and this project helped me gain hands-on experience with real-world data cleaning, feature engineering, exploratory analysis, and presenting insights from data.

This assignment was a great opportunity to apply Python, Pandas, and data visualization to solve a practical business problem.
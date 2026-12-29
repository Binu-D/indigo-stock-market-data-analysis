# indigo-stock-market-data-analysis

# IndiGo Stock Market Data Analysis (2021–2026)

## Project Overview
This project focuses on analysing the historical stock market data of IndiGo (InterGlobe Aviation) using Python. The objective is to perform comprehensive Exploratory Data Analysis (EDA), identify stock price trends, examine trading activity, analyse volatility, and derive meaningful insights from historical market data.

## Dataset
- **Company:** IndiGo (InterGlobe Aviation)
- **Dataset Period:** November 2021 – November 2026
- **Data Format:** CSV
- **Records:** 1,252
- **Features:** 15 original columns

The dataset includes opening price, closing price, highest price, lowest price, traded quantity, turnover, number of trades, deliverable quantity and delivery percentage.

## Tools and Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Objectives
1. Load and understand historical IndiGo stock market data.
2. Clean and preprocess the dataset.
3. Handle missing values and duplicate records.
4. Convert data types and create derived analytical features.
5. Analyse historical stock price movements.
6. Examine daily returns and market volatility.
7. Study trading volume, turnover and delivery percentages.
8. Perform correlation and statistical analysis.
9. Create meaningful visualizations.
10. Generate key insights from the analysis.

## Project Workflow

### 1. Data Loading and Initial Overview
Imported the dataset using Pandas and examined its structure, dimensions, data types and descriptive statistics.

### 2. Data Cleaning and Preprocessing
- Standardised column names.
- Converted date and numerical columns into appropriate data types.
- Checked missing values and duplicate records.
- Separated equity-series records for the main analysis.
- Sorted observations chronologically.

### 3. Feature Engineering
Created additional analytical features, including:
- Daily price change
- Daily percentage return
- Intraday price range
- Intraday range percentage
- Year, month and quarter
- Turnover in crore rupees
- 20-session moving average
- Rolling return volatility

### 4. Exploratory Data Analysis
Performed:
- Univariate analysis
- Bivariate analysis
- Multivariate analysis
- GroupBy analysis
- Pivot table analysis
- Correlation analysis
- Statistical summaries

### 5. Data Visualization
Created visualizations using Matplotlib and Seaborn, including:
- Stock closing price distribution
- Daily return distribution
- Trading quantity distribution
- Closing price trends
- Moving average trends
- Yearly price comparisons
- Monthly price heatmap
- Weekday return analysis
- Trading volume trends
- Turnover trends
- Delivery percentage distribution
- Correlation heatmap
- Volatility analysis

## Key Insights
The project generates data-driven insights covering:

1. Overall historical closing-price movement.
2. Highest and lowest daily percentage returns.
3. Trading sessions with the highest traded quantity.
4. Trading sessions with the highest turnover.
5. Highest delivery percentage.
6. Yearly price and volatility comparisons.

## Conclusion
This project demonstrates an end-to-end data analytics workflow using Python and Jupyter Notebook. Through data cleaning, preprocessing, exploratory analysis, statistical summaries and visualizations, the project provides an understanding of IndiGo's historical stock market behaviour and trading activity.

## Repository Contents
- `IndiGo_Stock_Market_Data_Analytics_Project.ipynb` – Complete Python analysis and visualizations.
- `28-11-2021-TO-28-11-2026-INDIGO-ALL-N.csv` – Original dataset.

## Disclaimer
This project is intended for educational and analytical purposes only. The findings are based on historical dataset observations and should not be considered financial or investment advice.

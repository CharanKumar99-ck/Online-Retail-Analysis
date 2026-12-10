# Online Retail Analysis

Exploratory data analysis of one year of online retail transactions, answering six business questions about countries, customers, timing, seasonality and product bundles.

*Coursework project (M504 AI & Applications, MSc Data Science, AI & Digital Business, Gisma University of Applied Sciences).*

## Problem
RetailCo, an online retailer selling to customers in many countries, has a lot of transaction data but no one to analyse it. This project acts as a data science consultant and turns the data into insights for stocking, marketing and customer retention.

## Data
- Source: [Online Retail II (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- 525,461 rows and 8 columns (invoice, product, quantity, date, price, customer ID, country)
- After cleaning and filtering to 2010: 461,277 transactions from 40 countries
- The data file is not included in this repository.

## Data cleaning
- Removed duplicates, missing product descriptions, cancelled orders (invoices starting with "C") and rows with zero or negative quantity or price
- Created a Revenue column (Quantity × Price) and extracted month and hour from the invoice date
- Kept only 2010 transactions; used rows with a customer ID for customer-level analysis

## Business questions and findings
| # | Question | Key finding |
|---|---|---|
| 1 | Which countries generate the most revenue? | The UK dominates (about £8.06M), far ahead of EIRE (£0.36M), the Netherlands and Germany |
| 2 | Which customers generate the most revenue? | A small number of customers bring in a large share of revenue |
| 3 | At what time of day is revenue highest? | Revenue rises in the morning and peaks around 12:00 |
| 4 | Which countries show seasonal patterns? | The UK peaks in November and is weakest in August; other markets differ |
| 5 | Which products are bought together? | Top pairs appear together in 500–740 orders, useful for bundles and recommendations |
| 6 | Can a model predict revenue? | A Random Forest reached R² 0.99 (see limitations) |

## Recommendations
- Keep investing in the UK while growing EIRE, Germany and France
- Create loyalty offers for high-value customers
- Time campaigns and support staff around the midday peak
- Align promotions with each country's seasonal peak
- Use frequent product pairs for bundles and recommendations

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn

## How to run
1. Download `online_retail_II.xlsx` from the UCI link above.
2. Change the file path in the first code cell to where you saved it.
3. Install the libraries: `pip install pandas openpyxl matplotlib seaborn scikit-learn jupyter`
4. Run all cells (loading the Excel file can take a minute).

## Limitations
- **The revenue model in Question 6 is not a real prediction.** Revenue is calculated as Quantity × Price, and the model uses Quantity and Price as inputs, so it mostly learns that formula. The R² of 0.99 does not show real predictive power.
- About 108,000 rows have no customer ID, so the customer analysis covers only part of the data.
- Only one year (2010) was analysed, and most transactions come from the UK.

## Planned improvements
- Replace Question 6 with a meaningful task, such as forecasting next month's revenue or predicting which customers will buy again
- Customer segmentation (RFM analysis)

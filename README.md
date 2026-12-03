# 📈 Historical Stock Price Downloader (NSE)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vrinda-sekhsaria/stock-price-downloader/blob/main/Stock_Price_Downloader.ipynb)

A Google Colab tool that downloads **Adjusted Close** prices for any list of stocks from Yahoo Finance and saves them to one clean CSV file. You enter everything through a simple form, so no code changes are needed.

## Features
- **Input form:** tickers, start date, end date and output file name
- **Frequency drop-down:** daily, weekly or monthly data
- Columns follow the order of your ticker list, with a `Date` index
- Values are numeric and rounded to 2 decimals, ready for return and portfolio analysis

## How to use
1. Click **Open in Colab** above.
2. Fill in the form on the right side of the code cell.
3. Run the cell. The CSV appears in the Colab file panel (📁), where you can download it.

## Tech stack
Python · pandas · yfinance · Google Colab

## Example output (monthly)
| Date       | AARTIPHARM.NS | ATULAUTO.NS | ... |
|------------|---------------|-------------|-----|
| 2023-02-01 | ...           | ...         | ... |

---
*Built by Vrinda Sekhsaria, CFA*

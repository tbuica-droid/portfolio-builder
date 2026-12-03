# Portfolio Builder

BTE 320 pair programming project: a Python program in Google Colab that builds a personal investment portfolio.

The user enters an amount to invest, answers 3 short questions about risk, and picks 2 to 4 stocks. Using 5 years of real market data, the program:

1. Finds the best mix of the chosen stocks and a bond fund (highest Sharpe ratio), testing every weight combination with a recursive function.
2. Decides how much to keep in safe U.S. Treasury bills based on the user's risk tolerance (optimal risky share from portfolio theory).
3. Compares the result with the S&P 500 (growth, risk, beta, Sharpe ratio, Jensen's alpha) and explains every number in plain English, with a chart.

## Files

| File | Contents |
|---|---|
| `portfolio_builder.ipynb` | The program (Google Colab notebook) |
| `prices.csv` | Monthly prices, Nov 2021 to Nov 2026, for SPY, BND and 8 stocks, plus the 3-month T-bill rate (Yahoo Finance adjusted prices; FRED series TB3MS) |

## How to run

1. Open `portfolio_builder.ipynb` in Google Colab.
2. Upload `prices.csv` using the folder icon on the left.
3. Click **Runtime > Run all** and answer the questions in section 7.

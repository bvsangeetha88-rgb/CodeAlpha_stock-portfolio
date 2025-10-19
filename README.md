💼 Stock Portfolio Tracker (Python)

A simple command-line Stock Portfolio Tracker built with Python.
This program allows you to manage your personal stock holdings — add new stocks, track quantities, update prices, and save everything automatically to a CSV file.

🚀 Features

📊 Automatically loads existing portfolio from portfolio.csv

💾 Saves updates permanently between runs

🏦 Displays a summary table with total investment value

💹 Allows adding new stocks interactively

🧮 Calculates total value for each stock and your portfolio

✅ Predefined stocks: AAPL, TSLA, MSFT

🧩 How It Works

On startup, it checks for portfolio.csv.

If found → loads your saved data

If not → starts with default stocks:

AAPL – 10 shares @ $180
TSLA – 6 shares @ $250
MSFT – 8 shares @ $330


You can add new stocks (like GOOGL, AMZN, etc.)

After adding, the updated portfolio is saved back to the file automatically.

At the end, it displays a summary of all holdings.

🖥️ Example Run
📊 No saved portfolio found. Starting with default stocks.

AAPL, TSLA, and MSFT are predefined. You can add more (like GOOGL, AMZN, etc.)

Enter stock symbol (or 'done' to finish): GOOGL
Enter quantity of GOOGL: 4
Enter price per share of GOOGL: $140
Enter stock symbol (or 'done' to finish): done

💾 Portfolio saved to 'portfolio.csv' successfully!

📈 Stock Portfolio Summary

Stock     Quantity  Price     Total Value
---------------------------------------------
AAPL      10        180.00    1800.00
TSLA      6         250.00    1500.00
MSFT      8         330.00    2640.00
GOOGL     4         140.00     560.00
---------------------------------------------
💰 Total Investment: $6500.00

📁 Project Structure
stock_portfolio/
│
├── portfolio.csv       # Automatically created and updated
├── portfolio_tracker.py # Main Python script
└── README.md            # Project documentation

🧰 Requirements

🐍 Python 3.x

Standard Python libraries only:

csv

os

No installation needed.

▶️ Run the Program

Save the script as:

portfolio_tracker.py


Open your terminal or command prompt.

Navigate to the folder containing the file:

cd path\to\stock_portfolio


Run:

python portfolio_tracker.py

💡 Future Enhancements

🔁 Allow updating prices or quantities for existing stocks

💹 Fetch live stock prices using a public API (like Yahoo Finance)

📉 Add profit/loss calculation and performance summary

📊 Export reports in Excel or PDF format

# CodeAlpha_Stock_Portfolio_Tracker

## 📈 Stock Portfolio Tracker - Python Internship Task 2

This repository contains the solution for **Task 2: Stock Portfolio Tracker**, as part of the CodeAlpha Python Programming Internship.

The goal is to build a tool that allows users to track their stock investments using a predefined set of market prices.

### Key Features

* **Hardcoded Market Data:** Simulates a stock market using a dictionary of predefined stock prices (e.g., AAPL, TSLA, GOOGL).
* **User Input:** Allows users to interactively add multiple stocks and specific quantities to their portfolio.
* **Automatic Calculation:** Calculates the value of individual holdings and the total portfolio value in real-time.
* **File Persistence:** Generates a formatted summary report and saves it as `portfolio_summary.txt`.
* **Input Validation:** Handles errors for invalid stock tickers or non-numeric quantity inputs.

### ⚙️ Concepts Used

This project demonstrates proficiency in:
* **Dictionaries:** Storing and retrieving stock prices (`{'AAPL': 180}`).
* **Lists:** Managing the collection of user investments.
* **Loops (While/For):** Iterating through user input and portfolio data for calculations.
* **File Handling (I/O):** Writing the final summary report to a text file.
* **Exception Handling:** Using `try-except` blocks to manage invalid user inputs.

### 🚀 How to Run the Tool

1.  **Prerequisites:** Ensure you have Python installed (version 3.x is recommended).
2.  **Clone the Repository:** (Once uploaded to GitHub)
    ```bash
    git clone [https://github.com/YourUsername/CodeAlpha_Stock_Portfolio_Tracker.git](https://github.com/YourUsername/CodeAlpha_Stock_Portfolio_Tracker.git)
    cd CodeAlpha_Stock_Portfolio_Tracker
    ```
3.  **Run the Script:** Execute the Python file from your terminal:
    ```bash
    python stock_portfolio.py
    ```

### 📊 Example Usage

1.  The program displays the list of available stocks and their prices.
2.  You enter a ticker (e.g., `TSLA`) and a quantity (e.g., `10`).
3.  Type `DONE` when you are finished adding stocks.
4.  The program displays a clean table in the console showing your total investment value.
5.  You can choose to save this report to a file named `portfolio_summary.txt`.

**Sample Output:**
```text
========================================
       PORTFOLIO SUMMARY REPORT       
========================================
Date: 2023-10-27 10:30:00
----------------------------------------
Ticker     | Qty      | Price    | Value ($) 
----------------------------------------
AAPL       | 10.0     | 180.0    | 1800.00   
TSLA       | 5.0      | 250.0    | 1250.00   
----------------------------------------
TOTAL PORTFOLIO VALUE: $3,050.00
========================================
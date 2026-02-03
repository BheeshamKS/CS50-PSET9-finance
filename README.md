# CS50 Problem Set 9 - C$50 Finance

This repository contains my solution for the "Finance" problem from Harvard's CS50x course. This project is a comprehensive web application that allows users to manage a virtual stock portfolio by buying, selling, and tracking stocks in real-time using IEX Cloud data, Flask, and SQL.

---

## Files

* **`app.py`** : The core Flask application logic. It handles user authentication, routing for all pages (buy, sell, history), and backend logic for processing transactions and querying the database.
* **`finance.db`** : A SQLite database containing `users` (for credentials and cash) and `transactions` (for tracking every buy/sell action) tables.
* **`helpers.py`** : Helper functions provided by CS50, including `lookup` (to fetch stock prices) and `usd` (to format currency values).
* **`templates/`** : Contains the HTML files (`index.html`, `buy.html`, `sell.html`, `history.html`, `login.html`, etc.) which use Jinja2 templating to render dynamic data.
* **`static/styles.css`** : The stylesheet used to style the Bootstrap components and custom layouts.

---

## Description

The application simulates a stock trading platform where users can register, manage a virtual cash balance, and trade real-world stocks:

- **Authentication**: Users must register and log in to access the platform. Sessions are managed via `flask_session` to ensure security.
- **Real-Time Data**: The app integrates with a stock API to fetch real-time price quotes for any valid symbol.
- **Database Management**: It uses sophisticated SQL queries to track cash flow and calculate portfolio holdings dynamically.
- **Dynamic Calculation**: The "Index" page does not store "current holdings" directly; instead, it calculates them on-the-fly by summing up all historical transactions.

## Features

The application supports the following core functionalities:

- **Register & Login**: Secure account creation with password hashing (using `werkzeug.security`).
- **Quote**: Allows users to look up the current price of a stock symbol.
- **Buy**: Users can purchase stocks if they have sufficient cash. The cost is deducted, and the transaction is logged.
- **Sell**: Users can sell stocks they own. The system verifies ownership, adds the sale value to cash, and records the transaction.
- **History**: A detailed log of every transaction (type, symbol, price, shares, and timestamp) ever made by the user.
- **Add Cash/Change Password**: (Optional) Additional features for account management.

## Output Behavior

The application maintains strict data integrity between the user's actions and the database:

1. **Transaction**: When a user buys or sells, a `POST` request is validated server-side (checking funds, valid symbol, and positive integers).
2. **Database Atomicity**: Cash updates and transaction logging happen sequentially to prevent financial discrepancies.
3. **Portfolio View**: The main dashboard groups transactions by symbol using SQL `GROUP BY` and `SUM` to show net shares owned, hiding any stocks where the holding is zero.
4. **Alerts**: Flash messages provide instant feedback for success (e.g., "Bought!") or failure (e.g., "Too many shares").

## Example Interaction

1. **Quote**: User enters "NFLX". Result: "A share of Netflix, Inc. (NFLX) costs $560.00."
2. **Buy**: User enters "NFLX" and "2" shares.
3. **Result**: The dashboard updates. Cash decreases by $1,120.00, and the portfolio now shows 2 shares of Netflix.
4. **History**: Clicking "History" shows a new row: `BUY | NFLX | 2 | $560.00 | [Timestamp]`.

## How to Run

1. Ensure you have Flask and the required dependencies installed:
   ```bash
   pip install -r requirements.txt

3. Run the application:

```Bash
flask run
```

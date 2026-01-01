# Architecture

The **Stock Market App** is structured into several key modules, each handling a specific aspect of the application.

## Key Modules

### `main.py`
The entry point of the application.
*   **Responsibilities**:
    *   Initializes the database connection.
    *   Starts the background monitoring thread.
    *   Runs the interactive CLI loop.

### `data_fetcher.py`
Handles all interactions with **Yahoo Finance** (`yfinance`).
*   **Responsibilities**:
    *   `fetch_stock_data(symbol)`: Downloads historical data and current price.
    *   Handles network errors and API limitations.

### `stock_analyzer.py`
The core logic engine.
*   **Responsibilities**:
    *   Calculates technical indicators (SMA, RSI, MACD, etc.).
    *   `evaluate_stock(stock_data)`: Determines the market phase (Bull/Bear) based on calculated metrics.

### `db_manager.py`
Manages interactions with **MongoDB**.
*   **Responsibilities**:
    *   Interface for `MyStocks`, `StockData`, and `Configuration` collections.
    *   Saves and retrieves stock information.

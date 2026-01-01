# Installation Guide

This guide will walk you through setting up the **Stock Market App** on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

*   **Python 3.9+**: The application is built using Python. usage of a virtual environment is recommended.
*   **MongoDB**: A local or remote MongoDB instance is required for storing stock data and configuration.

## Installation Steps

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/yourusername/stock-market-app.git
    cd stock-market-app
    ```

2.  **Set up a Virtual Environment** (Optional but Recommended)
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scriptsctivate`
    ```

3.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

## Configuration

1.  **Database Connection**
    The application defaults to connecting to a local MongoDB instance at `mongodb://localhost:27017/`.
    *   To change this, update `config.py` or key environment variables if supported.

2.  **API Keys** (If applicable)
    *   Currently, `yfinance` does not require an API key, but if you extend the app to use other providers (e.g., Alpha Vantage), you may need to configure keys.

## Verifying Installation

Run the main application script to ensure everything is working:

```bash
python main.py
```

If the CLI prompt appears without errors, you are ready to use the app!

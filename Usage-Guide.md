# Usage Guide

The **Stock Market App** provides two main modes of interaction: Background Monitoring and Interactive CLI.

## Interactive CLI

Start the application with:
```bash
python main.py
```

### Available Commands

*   `find <symbol>`: Search for a stock by ISIN or Ticker.
    *   Example: `find AAPL` or `find Apple`
*   `analyze <symbol>`: Run the technical analysis algorithm on a specific stock.
    *   Example: `analyze MSFT`
*   `monitor start`: Start the background monitoring loop.
*   `monitor stop`: Stop the background monitoring loop.
*   `status`: Check the current status of the application and market (Bull/Bear).
*   `help`: Show the list of available commands.
*   `exit`: Quit the application.

## Background Monitoring

When enabled, the app continuously fetches data for your saved watchlist and updates the database. This allows for historical trend analysis.

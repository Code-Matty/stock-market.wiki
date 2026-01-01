# Stock Market App - Wiki Home Page

Welcome to the **Stock Market App** Wiki! This documentation provides a comprehensive guide to understanding, installing, and using the Stock Market application.

## Project Overview

The **Stock Market App** is a Python-based command-line tool designed to monitor, analyze, and track stock market data in real-time. It leverages the power of **Yahoo Finance (`yfinance`)** for reliable data fetching and **MongoDB** for persistent storage of stock metadata and historical records.

The core philosophy of this project is to provide **actionable financial insights** through deep technical analysis, distinguishing between **Bull** and **Bear** market phases using quantitative and technical indicators.

## Key Features

*   **Real-time Monitoring**: Continuous background loop that fetches and updates stock prices at configurable intervals.
*   **Deep Technical Analysis**: Automated algorithm to evaluate market status (Bull vs. Bear) based on:
    *   **Trend**: SMA (50/200), Golden/Death Cross.
    *   **Momentum**: RSI, MACD.
    *   **Volatility**: Bollinger Bands.
    *   **Performance**: 12-month Return, Max Drawdown.
*   **Interactive Shell**: A robust command-line interface (CLI) to interact with the app while it runs in the background.
    *   Commands: `find`, `save`, `analyze`, `monitor start/stop`.
*   **Data Persistence**: Efficient storage of stock lists and historical snapshots using MongoDB.

## Getting Started

Visit the **[Installation Guide](Installation-Guide)** to set up your environment (Python 3.9+, MongoDB).
Check out the **[Usage Guide](Usage-Guide)** for details on CLI commands and the Interactive Mode.

## Navigation

*   **[Home](Home)**: You are here.
*   **[Installation](Installation-Guide)**: Prerequisites and setup steps.
*   **[Architecture](Architecture)**: Overview of the modules (`main.py`, `data_fetcher.py`, `stock_analyzer.py`, `db_manager.py`).
*   **[Analysis Logic](Analysis-Logic)**: Detailed explanation of the Bull/Bear evaluation algorithm.
*   **[Contributing](Contributing)**: Guidelines for contributing to the code.

---
*Maintained by Code-Matty. Licensed under MIT License.*

# Analysis Logic

The **Stock Market App** uses a quantitative approach to determine if a stock is in a **Bull** or **Bear** market.

## Calculation Methodology

The evaluation score ranges from 0 to 100.
*   **Score > 50**: Bull Market
*   **Score < 50**: Bear Market

## Indicators Used

### 1. Simple Moving Averages (SMA)
*   **SMA 50 vs SMA 200**:
    *   **Golden Cross** (SMA 50 > SMA 200): Strong Bullish signal.
    *   **Death Cross** (SMA 50 < SMA 200): Strong Bearish signal.
*   **Price vs SMAs**: Price above SMAs indicates uptrend.

### 2. Relative Strength Index (RSI)
*   **RSI > 70**: Overbought (Warning/Bearish potential).
*   **RSI < 30**: Oversold (Bullish potential).

### 3. Moving Average Convergence Divergence (MACD)
*   **MACD Line > Signal Line**: Bullish momentum.
*   **MACD Line < Signal Line**: Bearish momentum.

### 4. Bollinger Bands
*   Price relative to Upper and Lower bands helps identify volatility and potential breakouts.

### 5. Historical Performance
*   **12-Month Return**: Positive returns generally contribute to a Bullish score.
*   **Max Drawdown**: High drawdown negatively impacts the score.

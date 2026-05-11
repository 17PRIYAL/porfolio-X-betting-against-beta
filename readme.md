# Portfolio X — Betting Against Beta with ADX Trend Filter

## Overview

This project implements a quantitative equity screening and trend-following strategy focused on:

* Selecting low-beta stocks
* Applying correlation-based diversification
* Using ADX (Average Directional Index) as a trend strength filter
* Combining ADX with the Accelerator Oscillator (AC) for final trade selection

The workflow is built completely in Python using historical NSE stock market data fetched through `yfinance`.

---

# Strategy Logic

## 1. Data & Universe Setup

* Historical price data is collected using `yfinance`
* NSE F&O stock universe is used
* Training and testing datasets are created
* Benchmark index returns are calculated for beta estimation

---

## 2. Low Beta Stock Selection

Beta is calculated using:

* Individual stock returns
* Benchmark market returns

The strategy identifies stocks with:

* Lower sensitivity to market movements
* More defensive price behavior

Stocks are ranked based on beta values.

---

## 3. Correlation Filter

To avoid concentrated exposure:

* Correlation matrix is computed
* Highly correlated stocks are filtered out
* Diversified low-beta portfolio is created

A correlation threshold is used for stock selection.

---

## 4. ADX Trend Filter

The project implements custom ADX calculations using:

* True Range (TR)
* Directional Movement (+DM / -DM)
* Directional Indicators (+DI / -DI)
* DX and ADX smoothing

ADX is used to:

* Detect trend strength
* Filter weak or non-trending stocks

Stocks crossing the ADX threshold are marked as trend candidates.

---

## 5. ADX Stock Scanner

The scanner:

* Downloads OHLC data
* Computes latest ADX values
* Generates ADX trend signals
* Ranks stocks based on trend strength

This is applied on both:

* Training data
* Test data

---

## 6. Accelerator Oscillator (AC)

The strategy additionally computes:

* Median price
* Awesome Oscillator (AO)
* Accelerator Oscillator (AC)

AC is used for momentum confirmation.

---

## 7. Final Signal Engine

Final trade candidates are selected using combined conditions:

* ADX above threshold
* Positive AC signal

Stocks are then ranked based on trend strength.

---

# Technologies Used

* Python
* Pandas
* NumPy
* yfinance

---

# Indicators Used

* Beta
* Correlation Matrix
* Average Directional Index (ADX)
* Accelerator Oscillator (AC)
* Awesome Oscillator (AO)

---

# Objective

The project aims to build a systematic low-volatility stock selection framework combined with trend confirmation to identify stronger and more stable trading opportunities.

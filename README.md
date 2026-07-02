# Cryptocurrency Market Data — Automated API Pipeline

An automated Python pipeline that pulls live cryptocurrency data from the CoinMarketCap API at regular intervals, builds a time-series dataset, and visualizes price trends and percentage changes across multiple timeframes.

## 📌 Overview
This project goes beyond working with static datasets — it collects its own data by hitting the CoinMarketCap API every 60 seconds over an extended session (~5.5 hours), stacking responses into a growing dataframe for time-series analysis.

## ⚙️ What It Does
- Calls the CoinMarketCap API automatically every 60 seconds for 333 runs
- Collects live price and market data for the top 10 cryptocurrencies by market cap
- Appends each run to a single dataframe, building a time-series dataset
- Analyzes average % price change per coin across 6 timeframes (1h, 24h, 7d, 30d, 60d, 90d)
- Visualizes trends using Seaborn — point plots for % change comparison and a line chart tracking Bitcoin price over the session

## 💡 Key Features
- **Automated data collection** — no manual re-running; the loop handles continuous pulls
- **Multi-timeframe analysis** — compares short and long-term % changes side by side across all 10 coins
- **Bitcoin price tracking** — line chart showing price movement across the collection window

## 🛠️ Tools & Libraries
- Python — core scripting and automation
- `urllib` — API requests
- `pandas` — data normalization, transformation, and reshaping
- `seaborn` / `matplotlib` — visualization

## 🚀 How to Run
1. Get a free API key from [CoinMarketCap](https://coinmarketcap.com/api/)
2. Replace `YOUR_API_KEY_HERE` in the notebook with your key
3. Run the notebook cells in order — the loop will collect data every 60 seconds

## ⚠️ Note
This project requires a valid CoinMarketCap API key. The free tier is sufficient to run this pipeline.

Project Odyssey: Data Flow

This document explains how data moves through our system from ingestion to execution.

Data Ingestor (data-ingestor)

Input: Real-time data from external APIs (e.g., Polygon.io WebSocket, NewsAPI).

Action: Receives raw data (trades, quotes, news articles).

Output: Produces raw data immediately to Kafka topics.

Topics: raw-market-data, raw-news-data

Data Processor (data-processor)

Input: Consumes from raw-market-data and raw-news-data Kafka topics.

Action:

Calculates technical indicators (RSI, MACD, etc.).

Performs sentiment analysis on news.

Standardizes and enriches the data into a "feature set."

Writes the processed data to TimescaleDB for historical records.

Output: Produces the final feature set to a new Kafka topic.

Topic: processed-ml-features

AI Strategy Core (ml-strategy-core)

Input: Consumes from the processed-ml-features topic.

Action: The hybrid AI model (LSTM + Reinforcement Learning) analyzes the feature set in real-time. When it identifies an opportunity, it generates a "Trade Signal."

Output: Produces a detailed Trade Signal (with asset, entry, stop-loss, take-profit) to a Kafka topic.

Topic: trade-signals

Risk Manager (risk-manager)

Input: Consumes from the trade-signals topic.

Action: Acts as a final checkpoint. It checks the proposed trade against risk rules (e.g., max portfolio exposure, market volatility) stored in Redis.

Output: If the trade is approved, it's forwarded. If rejected, it's sent to a review topic.

Topics: validated-trades, rejected-trades

Execution Engine (execution-engine)

Input: Consumes from the validated-trades topic.

Action: Connects to the brokerage API (e.g., Alpaca, Interactive Brokers) and places the physical trade.

Output: Records the execution result (fill price, status) to TimescaleDB and a Kafka topic.

Topic: trade-executions

Web API (web-api)

Input:

Receives HTTP requests from the frontend (e.g., GET /portfolio).

Consumes from validated-trades and trade-executions topics via a WebSocket connection.

Action:

Queries TimescaleDB and Redis to serve portfolio/history data.

Pushes live trade signals and executions to the frontend dashboard in real-time.

Output: Serves REST API data (JSON) and pushes WebSocket messages.

Frontend (frontend)

Input: User interaction (clicks, page loads).

Action:

Fetches historical data from the web-api.

Subscribes to the web-api WebSocket for live updates.

Renders the live trades (entry, SL, TP) on the TradingView chart as they happen.

Output: A visual, real-time dashboard for the user.

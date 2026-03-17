# Workflow-managers
# Crypto ETL Pipeline with Prefect 3.0

This project is a practical implementation of a Data Pipeline (ETL) for the **Fault-Tolerant Computing** course. It utilizes the **Prefect** orchestrator to automate data extraction, transformation, and loading processes.

## 🚀 Project Overview
The workflow (Flow) is designed to perform the following core tasks:
1.  **Extract**: Fetches real-time market data for Bitcoin, Ethereum, and Cardano from the CoinGecko public REST API.
2.  **Transform**: Processes the raw JSON response, attaches execution timestamps, and formats the data for relational storage.
3.  **Load**: Persists the structured information into a local **SQLite** database (`crypto_tracker.db`).

## 🛠️ Tech Stack
* **Python 3.x**
* **Prefect 3.0**: Workflow orchestration and state management.
* **Requests**: HTTP library for API consumption.
* **SQLite3**: Serverless relational database for local storage.

## 📋 Prerequisites
It is recommended to use a Python virtual environment. To install the required dependencies:
```bash
pip install -r requirements.txt

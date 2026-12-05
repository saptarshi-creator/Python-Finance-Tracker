# Python Finance Tracker

A command-line finance tracker built with Python. It lets you record income and expenses, review transactions over a date range, calculate financial summaries, and visualise your finances with daily and monthly graphs.

## Features

- Add income and expense transactions
- Save transaction data in a CSV file
- Filter transactions by date range
- Calculate total income and expenses
- Calculate net savings
- Display daily income/expense graphs
- Display monthly income/expense graphs

## Tech stack

- **Python** — application logic
- **Pandas** — reading and analysing transaction data
- **Matplotlib** — charts and visualisations
- **CSV** — local transaction storage

## Project files

```text
Python-Finance-Tracker/
├── data_entry.py       # Collects and validates transaction details
├── main.py             # Main finance tracker application
├── requirements.txt    # Required Python packages
├── .gitignore
└── README.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/saptarshi-creator/Python-Finance-Tracker.git
cd Python-Finance-Tracker
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
python main.py
```

The application stores transactions in `finance_data.csv`. This file is created locally when the tracker is first run.

## What I practised

- Splitting a program across multiple Python files
- Taking and validating user input
- Working with dates and date ranges
- Reading and writing CSV files
- Analysing tabular data with Pandas
- Creating charts with Matplotlib

## Author

**Saptarshi**

A hands-on project for learning Python and building practical applications.

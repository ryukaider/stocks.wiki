# High priority
* Add tests for new random utilities
* postgres method to add row by primary key
* Update table when schema changes
* Consolidate _get_value() and _update_row()

# Calculations
* Dividend yield calculations
* Forward P/E
* P/E history

# Database
* Timestamp all data

# Infrastructure
* Make a module
* Add path to environment variable
* Run automatically on Windows startup
* Backup database automatically
* Logger
* PyCharm
* Accept information from any source

# Tests
* Unit Tests
* Code coverage
* Run tests with fresh setup

# Misc
- stocks/api_to_database_table/alpha_vantage_to_daily_history.py
  - Handle existing ticker/date rows
- Yearly history - Don't add row if no data
- Yearly history - Some rows have no end price but do have an average price
- Update tickers only once per day
- Run query in database instead of tables
- api_progress table - Rename daily_history -> daily_history_updated
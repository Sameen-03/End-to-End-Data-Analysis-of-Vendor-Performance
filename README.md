# End to End Data Analysis Project

This project focuses on exploratory data analysis and vendor performance analysis using sales and inventory data.

## Project Overview
The analysis covers various aspects of inventory management, purchase trends, and vendor efficiency. It utilizes a SQL-based workflow (SQLite) to handle large datasets and Pandas for data manipulation and visualization.

## Project Structure
- `Exploratory Data Analysis.ipynb`: Initial exploration of the dataset.
- `Vendor Performance Analysis.ipynb`: Detailed analysis of vendor metrics and performance.
- `ingestion_db.py`: Script to ingest raw CSV data into a SQLite database.
- `get_vendor_summary.py`: Script to generate summary reports from the database.
- `db to csv.ipynb`: Utility to export processed data back to CSV format.

## Setup Instructions
1. **Clone the repository.**
2. **Data Placement**: Create a `data/` directory in the root and place the following CSV files inside (ensure they are named correctly):
   - `begin_inventory.csv`
   - `end_inventory.csv`
   - `purchase_prices.csv`
   - `purchases.csv`
   - `sales.csv`
   - `vendor_invoice.csv`
3. **Dependencies**: Ensure you have Python installed with the following libraries:
   - `pandas`
   - `sqlalchemy`
   - `sqlite3`
   - `matplotlib`
   - `seaborn`
4. **Database Ingestion**: Run `python ingestion_db.py` to initialize the `inventory.db` file.
5. **Generate Summary**: Run `python get_vendor_summary.py` to process the data.
6. **Analysis**: Open the Jupyter Notebooks to explore the results.

## Disclaimer
The raw data files are not included in this repository due to GitHub's file size limits (some files exceed 1.5GB). You should provide your own source data in the `data/` folder following the standard schema.

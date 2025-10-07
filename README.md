# Vendor Performance Data Analytics Project

## Overview
This project analyzes vendor and brand performance to help optimize inventory management and sales strategies. It aims to:

- Identify underperforming brands that need promotional or pricing adjustments.
- Determine top vendors contributing to total sales and gross profit.
- Assess the effect of bulk purchasing on unit costs.
- Evaluate inventory turnover to reduce holding costs and improve efficiency.
- Compare profitability between high-performing and low-performing vendors.

Data link:- [View my files](https://drive.google.com/drive/folders/1Ao6icgVierS8tWio0xgk-LtKIwSC5161?usp=sharing)


## Project Structure

Vendor_Performance_Data_Analytics_Project/
├── logs/                      # Log files generated during execution
├── notebooks/                 # Jupyter notebooks for EDA and visualization
│   ├── Exploratory_Data_Analysis.ipynb
│   ├── Vendor_Performance_Analysis.ipynb
├── scripts/                   # Python scripts for automation
│   ├── ingestion_db.py
│   ├── get_vendor_summary.py
├── report/                    # Final PDF report
│   └── Vendor_Performance_Data_Analytics_Project.pdf
├── inventory.db               # SQLite database 
├── requirements.txt           # Python dependencies
└── README.md                  # Project documentation


## Tools & Technologies
- Python 3.9
- Pandas, NumPy, Matplotlib, Seaborn
- SQLite3 & SQLAlchemy
- Power BI (for visualization dashboard)

## Key Insights
- Top 10 vendors contribute ~65% of total purchases.
- Bulk purchasing significantly reduces unit cost.
- Around $2.7M of capital is tied up in unsold inventory.
- There is a statistically significant difference in profit margins between top and low-performing vendors.

## Scripts Description
- `ingestion_db.py`: Ingests all CSV files into the SQLite database.
- `get_vendor_summary.py`: Combines and cleans data from multiple tables to generate a vendor-level summary.
- **Notebooks**: Used for detailed exploratory data analysis and visualization.

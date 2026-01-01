This project analyzes the relationship between cryptocurrency trader behavior and Bitcoin market sentiment using real trading data and the Fear & Greed Index.
By combining market sentiment with historical trader activity, the goal is to understand how emotions like fear and greed influence trading decisions, risk exposure, and profitability in Web3 markets.

Objective
To study how trading behavior (profitability, trade volume, trade direction, and risk exposure) aligns or diverges from overall market sentiment and identify actionable insights that can support smarter trading strategies.

📁 Assignment_DS
ds_prabhanshu/
│
├── notebook_1.ipynb
│
├── csv_files/
│   ├── fear_greed_index.csv
│   ├── historical_data.csv
│   └── merged_data.csv
│
├── outputs/
│   ├── pnl_fear_vs_greed.png
│   ├── trade_volume_comparison.png
│   ├── trade_size_distribution.png
│   └── buy_sell_analysis.png
│
├── ds_report.pdf
└── README.md


📂 Datasets Used
Fear & Greed Index (fear_greed_index.csv)

Columns:
timestamp
value
classification (Fear / Greed)
date
This dataset represents daily Bitcoin market sentiment.

Historical Trader Data (historical_data.csv)

Key Columns:
Account
Coin
Execution Price
Size Tokens
Size USD
Side
Timestamp IST
Closed PnL
Fee
Trade ID
This dataset captures real trading behavior from the Hyperliquid platform.


Data Processing & Methodology
Converted all timestamps into a normalized date key (YYYY-MM-DD)
Merged both datasets using the normalized date
Cleaned and converted numeric columns

Performed exploratory data analysis (EDA)
Visualized key trading patterns during Fear vs Greed


Analysis Performed
Average profit/loss during Fear vs Greed
Trade volume comparison by sentiment
Trade size distribution
Buy vs Sell behavior under different market conditions
All plots are stored in the outputs/ directory.


Key Insights (Summary)
Trading activity and volume vary significantly between Fear and Greed periods
Market sentiment influences both trade direction and profitability
Traders tend to behave more aggressively during Greed phases
Emotional market conditions can be linked to measurable trading outcomes
(Detailed insights are provided in ds_report.pdf)


Tools & Technologies Used
Python
Pandas
Matplotlib
Seaborn
Google Colab


How to Run the Project
Upload datasets into csv_files/
Open notebook_1.ipynb in Google Colab
Run all cells sequentially
Outputs and merged data will be auto-generated


Notebook Access
All analysis notebooks are executed in Google Colab and shared with view access as required.


Final Deliverables
Google Colab notebook(s)
Cleaned and merged datasets
Visual analysis outputs
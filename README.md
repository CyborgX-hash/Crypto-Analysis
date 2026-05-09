# Crypto Trading Behavior & Market Sentiment Analysis

## Project Overview
This project explores the intricate relationship between Bitcoin market sentiment (as measured by the Fear & Greed Index) and trader performance on the Hyperliquid exchange. The goal is to uncover hidden behavioral patterns, risk appetite shifts, and profitability trends across different market regimes.

## Objective
- Analyze how "Fear" and "Greed" impact trader decision-making.
- Discover hidden patterns such as the relationship between extreme sentiment, position sizing (risk), and realized PnL.
- Produce professional business insights and actionable trading recommendations.

##  Datasets
1. **Hyperliquid Historical Trader Data (`historical_data.csv`)**: Contains highly granular order and execution data including `Size USD`, `Closed PnL`, and trade `Side`.
2. **Bitcoin Fear & Greed Index (`fear_greed_index.csv`)**: A daily index measuring the general sentiment of the crypto market (0 = Extreme Fear, 100 = Extreme Greed).

##  Technologies Used
- **Python**
- **Pandas** & **NumPy** (Data Manipulation & Merging)
- **Matplotlib** & **Seaborn** (Professional Visualizations)
- **Jupyter Notebook** (Interactive Analysis)

##  Project Structure
```text
project/
│
├── data/                    # Contains raw dataset CSV files
├── notebook.ipynb           # Main Jupyter Notebook containing the full analysis
├── README.md                # Project documentation
├── requirements.txt         # Python dependencies
└── outputs/
    ├── charts/              # Professional visualizations exported from the notebook
    └── cleaned_data/        # Processed and merged data ready for modeling
```

##  How to Run
1. Clone this repository or extract the project folder.
2. Navigate to the `project/` directory.
3. Create a Python virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
4. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
5. Launch Jupyter Notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```
6. Run all cells to view the visualizations and insights.

##  Key Insights
- **Risk Expansion during Greed**: Traders generally increase their `Size USD` (risk proxy) during periods of Extreme Greed. However, this does not linearly correlate with higher Win Rates, highlighting overconfidence.
- **Panic Selling Losses**: The largest clustered losses occur during transitions into Fear, often associated with aggressive panic selling or forced liquidations.
- **The Consistency Paradox**: Scatter analysis of individual traders reveals that the most profitable traders aren't the ones trading the most frequently, but rather those who manage risk efficiently across all sentiment groups.

##  Sample Visualizations
Check the `outputs/charts/` directory for detailed visualizations, including:
- `profitability_analysis.png`: PnL and Win Rate distributions across sentiment.
- `risk_appetite_analysis.png`: Boxplots showing exposure expansion during Greed.
- `trader_consistency.png`: Scatter plot mapping individual trader performance against trade frequency and risk size.
- `time_series.png`: Dual-axis view of Daily PnL vs Fear & Greed Index.

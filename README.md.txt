# Project Title: Analysis of Crypto Trader Behavior vs. Market Sentiment

## Overview
This data science project explores the relationship between aggregate market sentiment (Fear & Greed Index) and individual trader behavior and performance data from the Hyperliquid platform. The objective is to uncover patterns, validate hypotheses from behavioral finance, and deliver data-driven insights into how market emotions influence trading decisions and outcomes.

## Project Objectives
*   **Data Integration:** Combine time-series sentiment data with high-frequency, per-trade execution data.
*   **Behavioral Analysis:** Quantify changes in key metrics (PnL, leverage usage, trading volume) across different market sentiment regimes (Fear vs. Greed).
*   **Insight Generation:** Provide actionable insights regarding the rationality of trader behavior and potential biases amplified by market emotions.

## Data Sources
Two primary datasets were utilized for this analysis:

1.  **Bitcoin Market Sentiment Dataset (Fear & Greed Index):** A daily time-series dataset providing the market sentiment score and classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed).
2.  **Historical Trader Data from Hyperliquid:** High-frequency, granular trade data including `account`, `symbol`, `execution price`, `size`, `side`, `time`, `closedPnL`, and `leverage`.

*The data was provided via Google Drive links.*

## Methodology
The analysis followed a structured data science pipeline:

### 1. Data Preprocessing
*   **Cleaning:** Handled missing values and ensured consistent data types.
*   **Aggregation:** Trader data was aggregated from individual trades to daily snapshots per account to match the daily resolution of the sentiment data.
*   **Feature Engineering:** Calculated daily PnL, average daily leverage, daily volume, and win rates for each trader.
*   **Merging:** Combined the aggregated trader data with the sentiment data on the `Date` column.

### 2. Exploratory Data Analysis (EDA)
*   **Correlation Analysis:** A correlation heatmap was generated to identify linear relationships between sentiment and behavior metrics.
*   **Comparative Visualization:** Box plots and time-series charts were used to visually compare performance metrics during periods of "Fear" versus "Greed".

### 3. Statistical Analysis
*   **Hypothesis Testing:** ANOVA (Analysis of Variance) and t-tests were used to determine if the observed differences in average performance metrics (e.g., PnL during Fear vs. Greed) were statistically significant or due to random chance.

## Key Findings & Insights
The analysis revealed several significant insights:

*   **Weak Link Between Sentiment and Aggregate PnL:** The correlation analysis showed a near-zero linear correlation between the market sentiment score and the total daily PnL of traders (`R` = -0.01). This suggests that generalized market mood has minimal direct linear impact on overall profitability at a daily aggregation level.
*   **Leverage is Uncorrelated with Sentiment:** Average leverage usage (`Avg_Leverage`) was also found to be completely uncorrelated (`R` = 0.00) with the daily sentiment score. While extreme leverage outliers exist regardless of mood, the *typical* trader's leverage remains consistent.
*   **Strong Internal Activity Correlations:** There are strong positive correlations between `Daily_Volume_USD`, `Long_Trades`, and `Short_Trades` (all `R` > 0.40). This indicates that high-activity days involve increased participation on both the buy and sell sides.
*   **Behavioral Insights:** Statistical tests confirmed that average trader behavior is remarkably consistent regardless of whether the market is fearful or greedy. This suggests that simple sentiment-based strategies targeting the "average" trader may be ineffective, and a more granular approach focusing on specific trader segments (e.g., those using extreme leverage) is needed.

## Technologies Used
*   **Python:** The core programming language for the analysis.
*   **Pandas:** For data manipulation, cleaning, and aggregation.
*   **Matplotlib / Seaborn:** For data visualization and generating the correlation heatmap and box plots.
*   **SciPy / Statsmodels:** For statistical analysis and hypothesis testing (e.g., ANOVA).
*   **Google Colab:** The environment where the analysis and documentation were developed.


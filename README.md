📊 Trader Performance vs Market Sentiment Analysis
Objective

This project analyzes the relationship between Bitcoin market sentiment (Fear/Greed Index) and trader behavior on Hyperliquid. The goal is to identify behavioral patterns across sentiment regimes and derive actionable strategy recommendations.

🔍 Methodology

Loaded and cleaned two datasets:

Bitcoin Fear/Greed Index

Historical trader execution data

Converted Unix timestamps (milliseconds) to proper datetime format.

Aligned both datasets at daily level using normalized dates.

Merged trader data with sentiment classification.

Engineered key metrics:

Average PnL

Median PnL

Win rate

Trade frequency

Average trade size

Long vs Short profitability

Segmented traders into:

Frequent vs Infrequent traders

📈 Key Insights
1️⃣ Greed Regime Shows Highest Average Profitability

Greed periods have the highest average PnL among all sentiment regimes, indicating that positive momentum environments are more favorable for traders.

2️⃣ Fear Periods Trigger Aggressive Behavior

Fear days show:

Highest trade volume

Larger average trade sizes

Lower win rate compared to Greed

This suggests emotionally driven trading and volatility-based activity.

3️⃣ Infrequent Traders Outperform During Greed & Neutral

Infrequent traders significantly outperform frequent traders during:

Greed

Neutral

This indicates overtrading reduces profitability in stable or optimistic environments.

4️⃣ Frequent Traders Adapt Better in Extreme Greed

In Extreme Greed regimes:

Frequent traders remain profitable

Infrequent traders show negative average PnL

This suggests active trade management becomes more important in overheated markets.

5️⃣ Directional Bias Matters by Sentiment

During Greed → Short positions significantly outperform longs.

During Fear → Long positions outperform shorts.

During Extreme Greed → No clear directional edge.

This highlights strong regime-based directional asymmetry.

🎯 Strategy Recommendations
Strategy 1 — Regime-Based Directional Bias

Favor short bias during Greed regimes.

Favor long bias during Fear regimes.

Reduce directional exposure during Extreme Greed.

Strategy 2 — Frequency Control by Market Regime

Reduce trade frequency in Greed and Neutral markets.

Increase active management during Extreme Greed.

Strategy 3 — Risk Management Adjustments

Avoid aggressive position sizing during Neutral.

Reduce exposure during Extreme Greed due to reduced directional edge.

Allocate more capital selectively during Greed regimes.

📚 Lessons Learned

Market sentiment significantly influences trader behavior.

Overtrading can reduce profitability in stable regimes.

Directional edges shift depending on sentiment regime.

Behavioral segmentation adds deeper insights beyond aggregate performance.

Proper data cleaning (timestamp alignment, type conversion) is critical for correct analysis.

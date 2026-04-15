# trade-analysis
#  Market Sentiment vs Trader Behavior Analysis

##  Objective

This project analyzes how Bitcoin market sentiment (**Fear vs Greed**) influences trader behavior and performance on Hyperliquid. The goal is to uncover actionable insights that can support smarter, data-driven trading strategies.

---

##  Datasets

### 1. Market Sentiment Dataset

* 2,644 rows × 4 columns
* Includes timestamp, sentiment value, classification (Fear/Greed), and date

### 2. Trader Activity Dataset

* 211,224 rows × 16 columns
* Contains trade-level details such as execution price, size, side, and closed PnL

---

##  Methodology

###  Data Preparation

* No missing values or duplicates were found in the datasets
* Timestamps were converted to datetime format
* Data was aligned at the **daily level**
* Trading data was aggregated to reduce noise
* Datasets were merged on the `date` column

---

###  Feature Engineering

* Win/Loss classification
* Trade frequency calculation
* Leverage and size segmentation
* Profitability segmentation
* Drawdown proxy using cumulative PnL

---

##  Analysis

###  Sentiment vs Performance

* **Extreme Fear shows the highest average PnL**
* Fear and Neutral conditions outperform Greed phases
* Greed and Extreme Greed show lower profitability

###  Win Rate Behavior

* Highest win rates occur during **Extreme Fear**
* Lower consistency during Greed phases

###  Trading Activity

* Trading activity is highest during **Greed**
* Lowest during Extreme Fear (but most profitable)

###  Trade Direction

* Sell trades dominate (~59.7%) vs Buy (~40.3%)
* Indicates a slightly bearish market bias

---

##  Trader Segmentation

###  Leverage-Based

* Low-leverage traders: **~1381.78 avg PnL**
* Suggests stable, risk-controlled performance

###  Activity-Based

* Frequent traders: **~2682.16 avg PnL**
* Infrequent traders: **~86.83 avg PnL**

###  Profitability

* Winners: **~1728.07 avg PnL**
* Losers: **~-55.46 avg PnL**

---

##  Key Insights

* **Contrarian Advantage:** Traders perform better during Fear phases
* **Overtrading in Greed:** High activity does not translate to higher profits
* **Risk Amplification:** High leverage leads to volatile outcomes
* **Behavioral Consistency:** Predictable patterns exist in both winning and losing trades

---

##  Pattern Mining (FP-Growth)

* Loss patterns strongly correlate with loss outcomes (confidence = 1.0, lift ≈ 2.99)
* Profit patterns linked to:

  * Frequent trading
  * Medium position sizes

 **Insight:** Trading behavior is highly predictive of outcomes

---

##  Predictive Modeling

* Model: Random Forest Classifier
* Accuracy: **~64.9%**

 **Interpretation:**

* Trader behavior + sentiment provides predictive signal
* Market remains partially unpredictable due to external factors

---

##  Strategy Recommendations

### 🔹 1. Trade Against Market Extremes

* Increase participation during **Fear phases**
* Focus on high-quality, selective trades

---

### 🔹 2. Avoid Overtrading in Greed

* Reduce trade frequency during Greed periods
* Avoid sentiment-driven impulsive trades

---

### 🔹 3. Optimize Activity & Position Size

* Frequent traders with moderate position sizes perform best
* Avoid extreme leverage or oversized positions

---

### 🔹 4. Control Losing Streaks

* Implement strict stop-loss rules
* Reduce trading after consecutive losses

---

##  Bonus Features

* FP-Growth for behavioral pattern mining
* Machine Learning model for trade prediction
* Interactive dashboard using Gradio

---

##  How to Run

1. Open the notebook in Google Colab or Jupyter
2. Upload both datasets
3. Run all cells sequentially
4. Launch the Gradio dashboard

---

##  Outputs

* Sentiment vs PnL charts
* Win rate comparisons
* Trading activity analysis
* Trader segmentation results
* ML model evaluation
* Interactive dashboard

---

##  Conclusion

This analysis demonstrates that market sentiment significantly influences trading behavior and performance.

Contrary to intuition, **Fear-driven markets provide better trading opportunities**, while **Greed leads to overtrading and lower efficiency**.

By combining sentiment analysis, behavioral segmentation, and predictive modeling, traders can adopt **more disciplined and data-driven strategies**.

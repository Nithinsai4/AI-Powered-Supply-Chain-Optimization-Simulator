# AI-Powered Supply Chain Optimization Simulator

This project simulates a 3-tier supply chain (supplier → manufacturer → retailer) with built-in disruptions, dynamic demand, and AI-powered forecasting to identify bottlenecks, optimize inventory, and reduce operational risk.

### 🎯 Goal
To help project managers and consultants model and improve supply chain efficiency using simulation and AI-driven decision-making.

---

## ⚙️ Features

- 🏭 Simulates daily operations over 180 days with lead times, stockouts, and disruptions
- 📈 Tracks real-time inventory behavior, stockout days, and service level
- 💰 Calculates total cost of holding inventory vs stockouts
- 🤖 Uses AI (linear regression) to forecast future demand and guide reorder decisions
- 📊 Compares baseline (manual) vs AI-driven scenarios for strategic planning

---

## 📌 Key Learnings

- Holding costs vs stockout risks can be simulated and quantified
- AI-based demand forecasts aren’t always better — but offer tunable levers
- Supply chain resilience = forecasting × buffer × disruption modeling

---

## 🛠️ Tech Stack

- Python (NumPy, Pandas, Matplotlib)
- Linear Regression (scikit-learn)
- Monte Carlo-style randomization
- Optional: Streamlit for future interactivity

---

## 🧠 Sample Insight

> “AI forecasting reduced stockouts by 1 day but increased total cost by 66% — highlighting the trade-off between speed and overstocking.”

---

## 💼 Built For

- Supply chain consultants
- Project managers working on logistics, inventory, or risk mitigation
- Anyone looking to test cost/service trade-offs in operations

---

## 📄 Output Example

![](supply_chain_plot.png)  
*(Plot shows inventory levels over 180 days with AI-powered reorder logic)*

# 🚀 Autonomous AI Supply Chain & Monte Carlo Risk Command Center

An enterprise-grade decision intelligence engine built inside **Microsoft Excel** featuring a custom **Dark-Mode Command Center UI**, probabilistic risk modeling, mathematical freight optimization, and an embedded AI strategist.

![Dashboard Preview](dashboard_preview.png)

## ✨ Key Modules & Architecture

1. **📊 Executive Command Center (`Executive_Dashboard`)**
   - Live KPI cards tracking Total Inventory Value, Critical Reorder Alerts, Stockout Risk %, 95% VaR Peak Demand, and Optimized Freight Spend.
   - Dynamic risk alert banner and custom neon visualizations.

2. **📦 Dynamic ABC-XYZ Inventory Engine (`Inventory_Engine`)**
   - Automated **Safety Stock** (95% Service Level), **Reorder Points (ROP)**, and **Economic Order Quantity (EOQ)**.
   - Dual-criteria **ABC** (capital value) and **XYZ** (demand volatility) matrix with status indicators.

3. **🎲 1,000-Iteration Monte Carlo Risk Simulator (`Monte_Carlo_Simulator`)**
   - Simulates 1,000 stochastic demand and supplier lead-time scenarios in real time (`Fn + F9` / `Cmd + =`).
   - Computes **Stockout Probability %**, **95% Value-at-Risk (VaR)**, and includes a buffer stress-test matrix.

4. **🚚 Simplex LP Route Optimizer (`Route_Optimizer`)**
   - Linear Programming freight allocation model (`SUMPRODUCT` + `Solver`) minimizing multi-hub shipping costs while satisfying 100% of city demand.

5. **🤖 Embedded AI Executive Strategist (`AI_Strategist_CoPilot`)**
   - Dynamically compiles live sheet telemetry into an executive action briefing.
   - Includes a native **macOS VBA + `curl` API bridge** to connect directly with Gemini or OpenAI models.

## 🛠️ How to Use
1. Download `NEXUS_AI_Supply_Chain_Cyberpunk_Command_Center.xlsx`.
2. Open in Microsoft Excel (macOS or Windows).
3. Edit blue input cells to test custom business scenarios and press **`Fn + F9`** (Mac) or **`F9`** (Windows) to re-run the 1,000 Monte Carlo simulations.

---
**Designed by Souvik Bhadra** | [LinkedIn](https://www.linkedin.com) | [@iambsouvik](https://github.com/iambsouvik)

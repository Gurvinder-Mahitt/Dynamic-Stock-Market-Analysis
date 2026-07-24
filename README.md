# 📈 Cross-Sector Stock Market Dashboard (Excel)

An interactive Excel dashboard that tracks and compares 2 years of daily stock data for 5 major Indian companies — one from each sector — to see who actually performed best, who was riskiest, and how the two relate.

Built entirely with formulas (no manual data entry), so if you drop in fresh data, everything recalculates on its own.

---

## Why I built this

I wanted a project that wasn't just "make a chart in Excel" — I wanted something that answers a real question: **if you had to pick one of these five stocks two years ago, which one made sense, and why?**

So instead of picking five random large-caps, I picked one company per sector — banking, IT, infra, metals, and a diversified conglomerate — so the comparison actually means something.

| Company | Sector |
|---|---|
| Tata Steel | Metals & Mining |
| TCS | IT Services |
| L&T | Infrastructure & Engineering |
| HDFC Bank | Banking & Financial Services |
| Reliance | Energy / Retail / Telecom |

**Period covered:** July 2024 – July 2026 · **492 trading days per company** · **2,460 rows** of data
**Source:** [Yahoo Finance](https://finance.yahoo.com)

## 🔑 What the data actually showed

- **Tata Steel** had the best total return (**+10.9%**) — but also the highest volatility of the five. Classic higher-risk, higher-reward.
- **HDFC Bank** was the calmest — lowest volatility, though basically a flat return (+0.7%).
- **TCS** dropped the most (**-47.6%**) over the period, and by a wide margin — worth digging into IT sector headwinds if I ever extend this.
- **L&T** (+4.1%) and **Reliance** (-17.8%) landed in between.

All of this updates live if the underlying data changes — nothing here is hardcoded.

## 🖼️ Screenshots

**Main dashboard view** — KPI cards up top, closing price trend for all 5 companies below, live-updating summary panel on the right (currently showing TCS selected):

![Dashboard overview](screenshots/dashboard-overview.png)

**Return vs. volatility, side by side** — this is the chart that shows the risk/reward trade-off directly:

![Return and volatility](screenshots/return-and-volatility.png)

**Slicer + PivotTable drill-down** — click any company on the left and the table/chart update to just that company's numbers:

![Pivot drilldown](screenshots/pivot-drilldown.png)

## ✨ What's in the dashboard

- **Slicer-driven filtering** — click a company name and the whole dashboard (KPIs, pivot table, chart) updates instantly
- **KPI panel** — current price, total return, volatility, trend, and a rule-based Buy/Hold/Sell call for whichever company is selected
- **Headline cards** — Best Performer, Most Volatile, Most Stable, calculated automatically across all 5 stocks
- **Charts** — closing price trend line (all 5 companies), total return bar chart, and 20-day volatility bar chart
- **PivotTable + PivotChart** linked to the slicer for drill-down by company
- Conditional formatting on daily returns so gains/losses are visible at a glance

## 🧮 How the metrics are calculated

| Metric | Formula |
|---|---|
| Daily Return % | (Today's Close − Yesterday's Close) / Yesterday's Close |
| 20-Day / 50-Day Moving Average | Rolling mean of last 20 / 50 closing prices |
| 20-Day Volatility | Rolling standard deviation of daily returns |
| Total Return % | (End Price − Start Price) / Start Price |
| Trend | Bullish if total return is positive, Bearish if negative |
| Recommendation | Rule-based combo of return direction + volatility tier |

## 🛠️ Built with

Excel Tables · PivotTables & PivotCharts · Slicers · `SUMIFS` / `AVERAGEIFS` / `MAXIFS` / `MINIFS` · `INDEX/MATCH` · `SUMPRODUCT` · Power Query (for cleaning the 5 raw CSVs into one table) · Conditional Formatting

## 📁 What's in this repo

```
├── StockAnalysis.xlsx     → the dashboard itself (start here)
├── data/                   → raw CSV exports for each stock, straight from Yahoo Finance
├── screenshots/            → dashboard preview image
└── README.md
```

Inside the workbook itself:

| Sheet | What's there |
|---|---|
| **Dashboard** | The main view — charts, slicer, KPI cards, pivot table |
| **MasterData** | All 2,460 rows, cleaned and combined, with the return/volatility formulas |
| **Summary** | One row per company — return, volatility, trend, recommendation |
| **ChartData** | Helper sheet that feeds the charts (hidden) |

## 🚀 How to use it

1. Download `StockAnalysis.xlsx` and open it in Excel 2016 or later (Slicers need 2010+, but linked PivotCharts work best on 2016+)
2. Go to the **Dashboard** sheet
3. Click a company name in the slicer — everything updates
4. Check out **MasterData** or **Summary** if you want to see the formulas behind it

## ⚠️ Disclaimer

This is a portfolio/learning project. The Buy/Hold/Sell logic is simple rule-based logic on historical data — **not real investment advice**.

## 👤 About

Built by Gurvinder — mining engineering background, building out data & analytics skills. Tata Steel's inclusion here isn't random — wanted to see how a metals & mining stock stacked up against the rest of the market, not just look at it in isolation.

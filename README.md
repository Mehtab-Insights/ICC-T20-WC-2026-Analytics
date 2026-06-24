# 🏆 ICC Men's T20 World Cup 2026 — Analytics Project

<div align="center">

![Tournament](https://img.shields.io/badge/Tournament-ICC%20T20%20World%20Cup%202026-blue?style=for-the-badge&logo=cricket&logoColor=white)
![Champion](https://img.shields.io/badge/Champion-India%20🇮🇳-FF9933?style=for-the-badge)
![Tools](https://img.shields.io/badge/Tools-Python%20%7C%20Power%20BI-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

**10th Edition · India & Sri Lanka · Feb 7 – Mar 8, 2026 · 20 Teams · 55 Matches**

[📓 View Notebook](#-jupyter-notebook) · [📊 Power BI Dashboard](#-power-bi-dashboard) · [📁 Dataset](#-dataset) · [👤 About Me](#-about-me)

</div>

---

## 📌 Project Overview

A full end-to-end analytics project on the ICC Men's T20 World Cup 2026 — built in both **Python (Jupyter Notebook)** and **Power BI**. This project covers player performance, bowling economy, team wins, venue data, toss decisions, squad composition, and the final match scorecard.

| Stat | Value |
|------|-------|
| 🏆 Champion | **India** (3rd T20 WC Title) |
| 🏏 Most Runs | **Sahibzada Farhan** — 383 runs (PAK) |
| 🎳 Most Wickets | **Jasprit Bumrah & Varun Chakravarthy** — 14 each |
| 📈 Highest Total | **255/5** — India vs New Zealand (Final) |
| ⚡ Fastest Century | **Finn Allen** — 33 balls (NZ) |
| 💯 Centuries | **6** (Record for any T20 WC) |

---

## 📂 Repository Structure

```
ICC-T20-WC-2026-Analytics/
│
├── 📓 T20_world_cup_2026.ipynb       ← Main Jupyter Notebook (EDA + Visualizations)
│
├── 📊 Icc_T20_World_Cup_2026.pbix    ← Power BI Dashboard file
│
├── 🖼️ dashboard_preview.png          ← Power BI dashboard screenshot
│
├── 📁 data/                           ← All CSV datasets
│   ├── awards.csv
│   ├── batting_stats.csv
│   ├── bowling_stats.csv
│   ├── key_scorecards.csv
│   ├── matches.csv
│   ├── points_table.csv
│   ├── squads.csv
│   ├── tournament_summary.csv
│   └── venues.csv
│
└── 📄 README.md
```

---

## 📓 Jupyter Notebook

**File:** `T20_world_cup_2026.ipynb`  
**Language:** Python 3  
**Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

### Visualizations Included

| # | Chart | Description |
|---|-------|-------------|
| 1 | 📊 Top Run Scorers | Horizontal bar chart — runs per player |
| 2 | 🔵 Strike Rate vs Runs | Scatter plot — batting efficiency by team |
| 3 | 🔴🔵 Fours vs Sixes | Grouped bar — boundary comparison (top 10) |
| 4 | 📊 Top Wicket Takers | Horizontal bar — wickets per bowler |
| 5 | 🟢 Economy Rate | Color-coded bar (green/orange/red by performance) |
| 6 | 🏟️ Matches Won by Team | Bar chart — team wins across tournament |
| 7 | 📍 Matches Per Venue | Venue-wise match distribution |
| 8 | 📋 Points Table (Groups A–D) | 2×2 subplot grid |
| 9 | ➕➖ Net Run Rate | NRR comparison (positive = green, negative = red) |
| 10 | 👥 Squad Composition | Player roles by team (stacked bar) |
| 11 | 🪙 Toss Decision Analysis | Pie chart + win% after toss decision |
| 12 | 📅 Matches Per Stage | Group → SE → KO progression |
| 13 | 🏟️ Venue Capacity | Capacity by country (India vs Sri Lanka) |
| 14 | 📋 Final Match Scorecard | India vs NZ — innings breakdown |
| 15 | 🔴 Boundary Contribution | Boundary runs vs non-boundary runs per player |
| 16 | 📅 Match Timeline | Matches-per-day across tournament dates |
| 17 | 🎯 Wickets vs Economy | Scatter — bowling quality & economy together |
| 18 | 🇮🇳 Team Batting Contribution | Total runs by each team |
| 19 | 🏙️ City-wise Distribution | Matches by city (India 🟠 vs Sri Lanka 🔴) |

---

## 📊 Power BI Dashboard

**File:** `Icc_T20_World_Cup_2026.pbix`

> Open in **Power BI Desktop** (free download from Microsoft).

The dashboard includes:
- 🏆 **Tournament Summary KPIs** — champion, most runs, most wickets, highest total
- 📊 **Top 8 Run Scorers** — bar chart with value labels
- 🎳 **Top 8 Wicket Takers** — sorted by wickets
- 📈 **Runs vs Strike Rate** — combo bar + line chart
- 💰 **Economy Rate Comparison** — dual-bar for wickets and economy side by side
- 🔘 **View Final Match / All Matches** — interactive button navigation

**Preview:**

![Power BI Dashboard](dashboard_preview.png)

---

## 📁 Dataset

All data is stored in the `data/` folder as CSV files:

| File | Description |
|------|-------------|
| `batting_stats.csv` | Runs, strike rate, fours, sixes per batter |
| `bowling_stats.csv` | Wickets, economy, team per bowler |
| `matches.csv` | Match results, venues, dates, toss info |
| `points_table.csv` | Group stage standings with NRR |
| `squads.csv` | Full player rosters by team and role |
| `venues.csv` | Stadium names, cities, and capacities |
| `key_scorecards.csv` | Detailed innings data for key matches |
| `awards.csv` | Tournament award winners |
| `tournament_summary.csv` | High-level tournament facts |

---

## 🛠️ How to Run

### Jupyter Notebook
```bash
# 1. Clone the repo
git clone https://github.com/Mehtab-Insights/ICC-T20-WC-2026-Analytics.git
cd ICC-T20-WC-2026-Analytics

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn

# 3. Open the notebook
jupyter notebook T20_world_cup_2026.ipynb
```

### Power BI Dashboard
1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop)
2. Open `Icc_T20_World_Cup_2026.pbix`
3. Explore the interactive visuals

---

## 👤 About Me

**Mehtab Ahmad** — BS Data Science Student (Batch 2023–2027)  
Bacha Khan University Charsadda, Pakistan

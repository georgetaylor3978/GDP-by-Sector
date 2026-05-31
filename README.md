# Canada GDP by Industry Dashboard

Interactive data dashboard exploring Canada's GDP at basic prices by industry sector from 1997 to 2026.

**Data Source:** Statistics Canada, Table 36-10-0434-03
*Gross domestic product (GDP) at basic prices, by industry, monthly*
- Seasonally adjusted at annual rates
- Chained (2017) dollars, millions
- Geography: Canada
- NAICS 2022 classification

**Link:** https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=3610043401

## Charts Included

| # | Section | Chart |
|---|---------|-------|
| 1 | Overview | Canada GDP Trajectory — All Industries (1997–2026) |
| 2 | Composition | The Two Economies — Goods vs. Services |
| 3 | Composition | Services Share of GDP Over Time |
| 4 | Composition | Sector Share of GDP (interactive year slider) |
| 5 | Explorer | Industry Explorer — Full NAICS Drill-Down |
| 6 | Growth | GDP Growth by Sector — Annual Rate of Change |
| 7 | Growth | Real GDP Growth Rate — YoY All Industries |
| 8 | Sectors | ICT Sector — Digital Economy |
| 9 | Sectors | Energy Sector — Oil, Gas, Pipelines |
| 10 | Sectors | Real Estate & Financial Services |
| 11 | Sectors | Public Sector Footprint |
| 12 | Comparison | Sector Performance — Indexed Growth Since 1997 |
| 13 | Comparison | Sector Impact During Economic Shocks (GFC & COVID) |

## Features
- Drill-down by NAICS hierarchy (parent → child using Stats Can metadata)
- Toggle: aggregate view vs. individual subcomponents
- Toggle: absolute levels vs. indexed growth vs. % of GDP
- Year slider for composition snapshot at any point in time
- Recession shading (GFC 2008-09, COVID 2020)
- Responsive dark-mode design

## Data Notes
- 133 NAICS industries with data across 349 monthly observations
- data.js is pre-processed from the Stats Can bulk download CSV
- All values are chained (2017) dollars in millions

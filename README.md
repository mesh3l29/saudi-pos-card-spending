# Saudi Card Spending at Points of Sale (2020–2025)

A Power BI analysis of weekly card spending at points of sale (POS) in Saudi Arabia: how much people spend, where the money goes, which cities lead, how Ramadan and Eid change spending, and why the average transaction keeps getting smaller.

![Overview](images/01_overview.png)

---

## 1. Questions

1. How has weekly card spending changed between 2020 and 2025?
2. Which activities and cities account for most of the spending?
3. How do Ramadan, Eid al-Fitr and Eid al-Adha change spending compared with a normal week?
4. How has the average value of a card transaction changed, and in which activities?

## 2. Key Findings

**Scale.** From May 2020 to July 2025, card spending at POS totalled about **SAR 2.94 trillion** across **39.8 billion transactions** (average **SAR 73.84** per transaction). Weekly spending roughly doubled, from about SAR 6.0bn in May 2020 to SAR 13.1bn in the last week of the data.

**Where the money goes (2024).** "Other" 16.3%, Beverage and Food 15.3%, Restaurants & Café 14.4%, Miscellaneous Goods and Services 12.2%, Clothing and Footwear 6.9%.

**Cities.** Riyadh's share of spending rose from **31.4% (2020) to 33.7% (2024)**, while Jeddah's fell from **15.9% to 14.0%**. Makkah (2.8% → 4.2%) and Madinah (3.6% → 4.0%) gained share; Dammam declined (5.7% → 4.9%).

**Ramadan and Eid.** People spend more *before* an occasion and less *during* the Eid week itself. Average weekly spending vs a normal week (all years):

| Season | vs normal week |
|---|---|
| Pre-Ramadan week | +25.3% |
| Ramadan | +2.7% |
| Last Ramadan week | +28.5% |
| Eid al-Fitr week | −16.2% |
| Pre-Eid al-Adha week | +11.2% |
| Eid al-Adha week | −5.6% (−34.7% in 2024) |

The single highest week in the data is **23 March 2025 (SAR 20.1bn)**, the last week of Ramadan 1446.

By activity (2024): Clothing and Footwear rises **+211%** in the last week of Ramadan (Eid shopping); Restaurants & Café fall **−29%** during Ramadan; Beverage and Food rises **+37%** in the week before Ramadan; Education falls **−98%** in the Eid al-Adha week (school holiday).

**The shrinking ticket.** The average transaction fell from **SAR 91.44 (2021) to SAR 64.37 (2024), −29.6%**, and to SAR 62.74 in 2025 (Jan–Jul). Compared with 2021, the biggest drops in 2024 were Telecommunication (−68%), Electronic & Electric Devices (−54%) and Construction & Building Materials (−48%). Hotels is the only activity where the average ticket rose (+16%); Gas Stations barely moved (−3%).
*Likely driver (assumption, not proven by the data): card payments spreading to small everyday purchases.*

## 3. Data

| Item | Detail |
|---|---|
| Source | Saudi Central Bank (SAMA), Weekly Points of Sale Transactions |
| Downloaded from | KAPSARC Data Portal: "Point of Sale Transactions by Sector and City" (.xlsx) |
| Period | Week of 10 May 2020 to week of 6 July 2025 (270 weeks) |
| Activities | 17, national level only |
| Cities | 10 named cities + "OTHER" (all remaining cities), total spending only |
| Measures | Number of transactions (thousands), value of transactions (thousand SAR) |

## 4. Data Cleaning (Power Query)

1. Kept only the two indicators *Number of Transactions* and *Value of Transactions*. The removed "Change %" rows contained all 8,938 negative values in the file; week-over-week change is recalculated in DAX instead.
2. Renamed columns and set data types (Date, Decimal Number).
3. Pivoted the two indicators into two columns: `Transactions_K` and `Value_SAR_K`.
4. Split the data into two tables (using *Reference* queries on `POS_Raw`) so that "Total" rows are never added to detail rows:
   - `POS_Sectors`: activities, national totals (4,590 rows = 270 weeks × 17)
   - `POS_Cities`: cities, all activities (2,970 rows = 270 weeks × 11)

## 5. Cleaning Decisions and Assumptions

| # | Issue | Decision | Reason |
|---|---|---|---|
| 1 | One week is dated **20 June 2020** (a Saturday); every other week starts on a Sunday. The gap is 6 days before it and 8 days after it. It broke the week-over-week calculation (blank and −100% values). | Changed to **21 June 2020**. | **Assumption:** data entry error. After the change every gap is exactly 7 days. |
| 2 | SAMA publishes no definitions for the activity categories. | Treated *Beverage and Food* as food bought in stores (groceries) and *Restaurants & Café* as eating out. | **Assumption** supported by the data: in Ramadan 2024 restaurants fell 24% vs February while Beverage and Food stayed flat (−1%); average ticket SAR 41 vs SAR 33. |
| 3 | "Other" (activities) and "OTHER" (cities) are unclassified but large (16% and 29% of spending). | Kept them in all charts, shown in grey, with a note. | Hiding them would distort the picture. No conclusions are drawn about them. |
| 4 | A week is "Ramadan" only partly in some years. | A week counts as Ramadan if at least 4 of its 7 days fall in Ramadan. | Methodological choice. |

## 6. Validation

| Check | Result |
|---|---|
| Sum of activities = sum of cities | Difference of SAR 48 thousand out of SAR 2.94 trillion (rounding in the source) |
| Totals (all years) | 2.94T SAR, 39.79bn transactions, SAR 73.84 average, matching Python checks on the raw file |
| Totals (2024) | 664.42bn SAR, 10.32bn transactions, SAR 64.37 average |
| Week-over-week change, week of 6 July 2025 | −8.19%, identical to SAMA's published change |
| Season labels | Every 2025 week checked against official Ramadan and Eid dates |

## 7. Data Model

- `Dim_Date`: date table (marked as date table), one-to-many to `POS_Sectors[Week_Start]` and `POS_Cities[Week_Start]`, single filter direction.
- `Seasons`: disconnected reference table with the official Saudi dates of Ramadan, Eid al-Fitr and Eid al-Adha for 2020–2025 (Supreme Court / Royal Court announcements).
- `Dim_Date[Season_Order]` classifies each week into 7 seasons; `Dim_Date[Season]` takes its label from `Season_Order` (this order avoids a circular dependency when sorting `Season` by `Season_Order`).
- `_Measures` table:

| Measure | Purpose |
|---|---|
| Total Value (SAR), Total Transactions | Totals, converted from thousands |
| Avg Ticket (SAR) | Value ÷ transactions |
| Share %, City Share % | Share of total, using `ALL` on the category |
| Value Prev Week, WoW % | Week-over-week change, blank for weeks without data and for multi-week totals |
| Avg Weekly Value (SAR), Normal Weekly Avg, vs Normal % | Season effect vs a normal week of the same year; `REMOVEFILTERS(Dim_Date[Season_Order])` removes the hidden filter added by Sort by Column |
| Avg Ticket vs 2021 % | Change in average ticket vs 2021 for each activity |

## 8. Limitations

- SAMA does not split activities by city, so the data cannot show, for example, restaurant spending in Riyadh alone.
- Values are nominal (not adjusted for inflation).
- 2020 starts in May and includes COVID-19 restrictions (the week of Eid al-Fitr 2020 fell during a full 24-hour curfew, 23–27 May, and spending dropped 50% week over week). 2021 is used as the baseline for average-ticket comparisons.
- 2025 covers January–July only and includes both Eids, so 2025 figures can be biased by seasons.
- Each week is assigned to the month and year in which it starts.
- Data covers POS terminals; online purchases are most likely excluded (assumption based on the dataset name).
- SAMA changed its activity categories in 2025; this dataset uses the earlier categories throughout, so newer data cannot be appended without mapping categories.

## 9. Dashboard Pages

| Page | Content |
|---|---|
| Overview | KPI cards, weekly spending trend, spending by activity |
| Cities | Spending by city, share trends for Riyadh/Jeddah and Makkah/Madinah/Dammam |
| Seasons | Season effect vs a normal week, heatmap by activity |
| Avg Ticket | Average ticket trend since 2021, change by activity |

## 10. Tools

Power BI Desktop (Power Query, DAX), Python (pandas) for independent validation.

## 11. Repository Structure

```
├── Saudi_POS_Spending.pbix
├── Saudi_POS_Theme.json
├── data/
│   └── point-of-sale-transactions-by-sector-and-city.xlsx
├── images/
│   ├── 01_overview.png
│   ├── 02_cities.png
│   ├── 03_seasons.png
│   └── 04_avg_ticket.png
└── README.md
```

---
*Data © Saudi Central Bank (SAMA), published under the KSA Open Data License. This is a personal portfolio project.*

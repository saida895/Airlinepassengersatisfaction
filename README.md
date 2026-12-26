# ✈️ Airline Passenger Satisfaction Analysis

An end-to-end data analysis project built in **Excel and Power Query**, turning 129,880 raw airline survey records into a clean dataset and a 3-page interactive dashboard that shows what drives passenger satisfaction.

---

## 📌 Project Overview

Airlines collect survey data on every flight, but raw rows of ratings and delays don't tell a story on their own. This project cleans and structures that data, then answers five questions:

1. What share of passengers are actually satisfied?
2. Does cabin class change satisfaction?
3. Does delay length change satisfaction?
4. Which services are rated strongest and weakest?
5. Does customer loyalty relate to satisfaction?

---

## 🗂️ Dataset

| Detail | Value |
|---|---|
| Records | 129,880 (train 103,904 + test 25,976, combined in Power Query) |
| Columns | 29 (25 original + 5 calculated, minus 1 removed index column) |
| Demographics | Gender, Age, Customer Type |
| Flight details | Type of Travel, Class, Flight Distance |
| Service ratings | 14 fields, scored 0–5 (wifi, food, seat comfort, entertainment, etc.) |
| Delays | Departure Delay, Arrival Delay (minutes) |
| Target | `satisfaction` (satisfied / neutral or dissatisfied) |

> The dataset has no date field, so no time-trend analysis was possible.

---

## 🛠️ Tools Used

- **Microsoft Excel** — PivotTables, PivotCharts, slicers, formulas, dashboard layout
- **Power Query** — appending, cleaning and transforming the data
- **PowerPoint** — final project presentation

---

## 🧹 Data Cleaning & Preparation

| Step | What was done | Why |
|---|---|---|
| Append | Combined train and test files into one table | One consistent dataset (129,880 rows) |
| Missing values | 310 blank `Arrival Delay` values matched to the row's `Departure Delay` | Those flights had above-average departure delay (avg 37 min vs 15 min overall), so filling with 0 would have understated delay |
| Standardize categories | `disloyal Customer` → `Disloyal Customer`; `Business travel` → `Business Travel` | Prevents inconsistent labels being read as separate categories |
| Remove index column | Dropped the leftover row-counter column | `id` already identifies each record |
| Data types | Checked numeric fields; set `Average Service Rating` to Decimal Number | Whole Number was silently rounding averages |

### Calculated columns added

| Column | Logic |
|---|---|
| `Total Delay` | Departure Delay + Arrival Delay |
| `Delay Category` | On Time (0) / Minor Delay (≤15 min) / Major Delay (>15 min) |
| `Age Group` | Teen / Young Adult / Adult / Middle Aged / Senior |
| `Satisfaction Flag` | 1 if satisfied, else 0 |
| `Average Service Rating` | Row-wise average of the 14 service rating columns |

---

## 📊 Dashboard Structure

**8 PivotTables · 9 charts · 3 report pages · slicers on every page**

| Page | Purpose | Contents |
|---|---|---|
| **Page 1 — Overall Summary** | Snapshot of the whole dataset | 6 KPI cards, satisfaction pie, satisfaction by class, flights by delay category, slicers (Class, Customer Type, Type of Travel) |
| **Page 2 — Detailed Analysis** | Segment-level breakdown | Class × Customer Type, satisfaction by age group, service ratings overview, slicers |
| **Page 3 — Insights & Performance** | Drivers of satisfaction | Delay impact on satisfaction, passenger share by class, key insights and recommendations |

### KPIs

| KPI | Value |
|---|---|
| Total Passengers | 129,880 |
| Satisfaction Rate | 43.45% |
| Average Service Rating | 3.24 / 5 |
| Average Total Delay | 29.87 min |
| Business Travel | 69.06% |
| Loyal Customers | 81.7% |

---

## 🔍 Key Findings

- **Class is the biggest driver.** Business class is 69.44% satisfied vs 18.77% for Eco and 24.64% for Eco Plus — nearly 4× the Eco rate.
- **Loyalty tracks satisfaction.** Loyal customers make up about 90% of all satisfied passengers.
- **Delay matters, but gradually.** Satisfaction falls from 47.17% (On Time) to 44.91% (Minor) to 36.74% (Major). Even on-time flights reach only 47%, so delay alone doesn't explain most dissatisfaction.
- **Digital touchpoints are the weak spot.** Inflight wifi (2.73) and Ease of Online Booking (2.76) are the lowest-rated services; Inflight service (3.64) and Baggage handling (3.63) are the highest.
- **Eco is the largest opportunity.** Eco holds 44.89% of passenger volume but has the lowest satisfaction.

---

## 💡 Recommendations

1. **Fix wifi and online booking first** — lowest rated and the most fixable.
2. **Protect the loyalty program** — retention efforts are likely to return more satisfaction than broad promotions.
3. **Treat delay reduction as secondary** to service quality improvements.
4. **Prioritize Eco class improvements** — the biggest pool of dissatisfied passengers.

---

## 📁 Repository Structure

```
├── README.md
├── data/
│   ├── train.csv
│   └── test.csv
├── airline_satisfaction_dashboard.xlsx    # Final workbook (Power Query + PivotTables + dashboards)
├── Airline_Passenger_Satisfaction_Presentation.pptx
└── images/
    ├── page1_overview.jpg
    ├── page2_detailed_analysis.jpg
    └── page3_insights.jpg
```

> Rename the files above to match what you actually upload. The final workbook is large (~35 MB because of the full dataset and pivot caches), so consider [Git LFS](https://git-lfs.com/) or linking to a download if GitHub rejects it.

---

## ▶️ How to Use

1. Download the workbook and open it in Excel (desktop version recommended for slicers and Power Query).
2. Go to the **OverView**, **DetailedAnalysis** and **Insights** sheets for the three dashboard pages.
3. Use the slicers to filter by Class, Customer Type, Type of Travel or Age Group.
4. To see the cleaning steps, open **Data → Queries & Connections** and edit the query to view each Applied Step.

---

## 📸 Dashboard Preview

### Page 1 — Overall Summary
![Page 1 - Overall Summary](images/page1_overview.jpg)

*KPI cards, satisfaction distribution, satisfaction by class and delay category, with slicers for Customer Type, Class and Type of Travel. Buttons at the top jump to the other pages.*

### Page 2 — Detailed Analysis
![Page 2 - Detailed Analysis](images/page2_detailed_analysis.jpg)

*Average rating for each of the 14 services, satisfaction by class and loyalty status, and satisfaction across age groups, with Age Group and Class slicers.*

### Page 3 — Insights & Performance
![Page 3 - Insights and Performance](images/page3_insights.jpg)

*Passenger share by class, the effect of delay on satisfaction, and written key insights and recommendations.*

---

## 🎯 Skills Demonstrated

- Data cleaning and transformation with **Power Query** (append, null handling, standardization, custom columns)
- **Calculated columns** using conditional logic (IF-style buckets, row-wise averages)
- **PivotTables and PivotCharts** with percentage-of-total views
- Interactive **slicers** connected across multiple PivotTables
- Dashboard design: KPI cards, consistent layout, multi-page navigation
- Turning analysis into business insight and recommendations

---

## 👤 Author

**Saida** — Data Analytics student, Route Academy, Kozhikode

---

## 📝 Notes & Limitations

- No date field, so no time-based trend analysis.
- Findings show association, not causation.
- Satisfaction Rate is the share of passengers marked "satisfied", not an average score.

# Hotel Booking and Cancellation Analysis
**HCL Career Shaper | Data Analytics | Project 20**

**Student:** Tameesh Gupta  
**College:** ABES Engineering College  
**Program:** B.Tech CSE  

---

## 📌 Problem Statement
Identify booking cohorts with higher cancellation rates, investigate lead time and distribution channel patterns, and communicate actionable findings through a dashboard. The dataset covers two hotels (City Hotel and Resort Hotel) with scheduled arrivals from **July 2015 through August 2017**.

---

## 📊 Key Results & Findings
* **Raw rows:** 119,390 (`hotel_bookings.csv`)
* **Excluded rows:** 715 (zero-night stays; 0 invalid key rows)
* **Retained bookings:** 118,675
* **Canceled bookings:** 44,189
* **Overall cancellation rate:** **37.2353%**
* **Deduplicated sensitivity rate:** 27.6627% (31,994 exact-duplicate candidates flagged and retained because no source reservation ID is available)
* **Highest observed month rate (min 30 bookings):** `2015-07` — **45.68%** (1,259 / 2,756)
* **Highest observed channel rate (min 30 bookings):** `TA/TO` — **41.20%** (40,134 / 97,404)
* **Highest observed lead-time band (min 30 bookings):** `91+` days — **50.71%** (25,896 / 51,063)
* **Highest supported risk profile:** City Hotel, `TA/TO`, lead `31-90` days, `Non Refund` — **100.00%** (2,021 / 2,021). *(Descriptive, not causal or a validated prediction.)*

---

## 🗂️ Repository Contents

### Reports & Dashboards (PDF)
* `Data_Quality_and_Verification_Tameesh_Gupta.pdf` — Data quality counts, Python vs SQLite reconciliation checks, and findings summary
* `Project_Report_Tameesh_Gupta.pdf` — Full project report with problem statement, KPI definitions, star schema diagram, monthly/channel/lead-time tables, and recommendations
* `Power_BI_Dashboard.pdf` — Visual dashboard charts, KPI cards, slicers, and summary tables
* `Python_SQL_and_Dashboard_Source_Tameesh_Gupta.pdf` — Complete source listing for `python/analyze.py`, Oracle SQL scripts (`01_ddl.sql`, `02_load.py`, `03_views.sql`, `04_queries.sql`), Power BI DAX measures, and setup guide

### Data & Star Schema (CSV)
* **Source & Cleaning:** `hotel_bookings.csv`, `clean_bookings.csv`, `excluded_rows.csv`
* **Star Schema:** `fact_booking.csv`, `dim_date.csv`, `dim_hotel.csv`, `dim_channel.csv`, `dim_country.csv`, `dim_deposit.csv`, `dim_lead.csv`
* **Aggregated KPIs:** `by_month.csv`, `by_channel.csv`, `by_lead_time.csv`, `by_hotel.csv`, `risk_profiles.csv`

---

## ✅ Data Quality & Verification
* Missing `country` values (488 rows) were replaced with `Unknown`.
* Zero-night stays (715 rows) were excluded and saved separately in `excluded_rows.csv`.
* Python vs. SQLite aggregation cross-check: **PASS** across `month` (26 groups), `channel` (5 groups), `lead_time` (4 groups), and star join row reconciliation (118,675 rows). *(Oracle Database execution is not claimed.)*

---

## 💡 Recommendations
* Test automated booking reminders for higher-risk lead-time bands (`91+` days and `31-90` days).
* Review channel-specific deposit rules, especially for `TA/TO` bookings.
* Track arrival-month cohorts over time and avoid treating cancellations as realized occupancy.

---

## 📚 Data Source Attribution
Antonio, N., de Almeida, A., and Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49.  
DOI: `https://doi.org/10.1016/j.dib.2018.11.126`  
Public combined CSV via Tidy Tuesday (`https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11`).

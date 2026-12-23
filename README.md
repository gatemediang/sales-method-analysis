# 📊 Pens & Printers — Sales Method Analysis

> **DataCamp Data Analyst Professional Practical Exam**  
> An exploratory analysis of three sales strategies for a new stationery product line — determining which method drives the most revenue per customer and per hour of sales effort.

---

## Live Demo

https://gatemediang.github.io/sales-method-analysis

**[Read the value report (PDF)](docs/sales_method_Analytics_Value_Report.pdf)**: findings, what they are worth and recommended decisions, in plain English

---

## 📌 Project Overview

**Pens & Printers** (founded 1984) launched a new stationery product line and tested three sales approaches over 6 weeks. The Sales Rep needed data-backed answers before an executive presentation. This analysis covers 15,000 customer records to identify the most effective and efficient sales method.

---

## ❓ Business Questions Answered

| Question | Answer |
|----------|--------|
| How many customers per approach? | Email: 7,466 · Call: 4,962 · Email+Call: 2,572 |
| Revenue spread overall? | $32.54 – $238.32 · Mean: $93.93 |
| Revenue spread by method? | Email $97 · Call $48 · Email+Call $184 |
| Revenue change over time? | All methods grew overall from week 1 to week 6, with a small dip in week 3 |
| Recommended method? | **Email + Call** — highest revenue per customer; **Email** is the most time-efficient |

---

## 📊 Dataset

**File:** `data/product_sales.csv` — 15,000 rows, 8 columns

| Column | Type | Description |
|--------|------|-------------|
| `week` | int | Week of sale (1–6 since launch) |
| `sales_method` | str | Sales approach used (Email / Call / Email + Call) |
| `customer_id` | str | Unique customer identifier |
| `nb_sold` | int | Number of products sold |
| `revenue` | float | Revenue from sale (rounded to 2dp) |
| `years_as_customer` | int | Years buying from Pens & Printers |
| `nb_site_visits` | int | Website visits in last 6 months |
| `state` | str | US state (shipping location) |

---

## 🔍 Key Findings

### 1. Customer Distribution
- Email reached the most customers (7,466 — 50% of trial)
- Call: 4,962 customers (33%)
- Email + Call: 2,572 customers (17%)

### 2. Revenue by Method

| Method | Mean Rev | Median Rev | Min | Max | Effort |
|--------|---------|-----------|-----|-----|--------|
| Email | $97.13 | $95.58 | $78.83 | $148.97 | ~6 min/customer |
| Call | $47.60 | $49.07 | $32.54 | $71.36 | ~30 min/customer |
| Email + Call | $183.65 | $184.74 | $122.11 | $238.32 | ~15 min/customer |

### 3. Revenue Over Time (Week 1 → Week 6)

| Method | Week 1 | Week 6 | Growth |
|--------|--------|--------|--------|
| Email | $87.50 | $130.98 | +50% |
| Call | $35.35 | $66.17 | +87% |
| Email + Call | $128.90 | $227.77 | +77% |

All methods improved — product gained traction over the launch period.

### 4. Revenue per Hour of Effort

| Method | Rev/Customer | Hrs/Customer | Rev/Hour |
|--------|-------------|--------------|---------|
| Email | $97.01 | 0.10 | **$970/hr** |
| Call | $47.65 | 0.50 | **$95/hr** |
| Email + Call | $183.80 | 0.25 | **$735/hr** |

**Email earns the most per hour of team effort. Email + Call is second and earns almost 8× more per hour than Call alone.**

*Hours per customer are assumptions (0.25 covers a 10-minute call plus the email work). Revenue per customer uses the cleaned data, with missing values filled, as in the notebook.*

### 5. Customer Characteristics (comparable across methods)
- Average tenure: Email 5.0 yrs, Call 5.2 yrs, Email+Call 4.5 yrs — groups are similar
- Site visits: Email+Call slightly higher (26.8 vs 24.4–24.8) — minor difference

---

## 📋 Recommendations

| Action | Rationale |
|--------|-----------|
| ✅ **Scale Email + Call** | Highest revenue per customer ($184) and strong efficiency ($735/hr). Grow customer pool for this approach. |
| ✅ **Keep Email as baseline** | Good revenue ($97) and the highest revenue per hour ($970/hr). Use as first-touch; upgrade to Email+Call for prospects. |
| ❌ **Phase out Call-only** | Lowest revenue ($48) and highest time cost (30 min). Lowest revenue per hour ($95/hr). |

---

## 🔢 Business Metric to Monitor

**Primary: Average Revenue per Customer per Week, by Method**

| Metric | Baseline (Week 6) | Alert Threshold |
|--------|-------------------|-----------------|
| Email + Call mean rev | $227.77 | Warning: <$194 (>15% drop) |
| Email mean rev | $130.98 | Warning: <$111 (>15% drop) |
| Overall mean rev | $93.93 | Review if drops 2+ consecutive weeks |

**Monitoring frequency:** Weekly dashboard · Monthly reanalysis

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading, cleaning, groupby aggregations |
| `numpy` | IQR outlier detection, numeric operations |
| `matplotlib` | Figure/subplot setup, styling |
| `seaborn` | histplot, boxplot, barplot, lineplot |
| `DataLab` | DataCamp notebook environment |

---

## 🔧 Data Cleaning Decisions

| Issue | Decision | Rationale |
|-------|----------|-----------|
| 5 label variants for sales_method | Mapped to 3 canonical labels | Clear intent — same strategy |
| 1,074 missing revenue values (7.2%) | Imputed with per-method median | Missingness differs by method; median is robust |
| 2 rows with years_as_customer > 39 | Capped at 39 | Company founded 1984 — max possible 39 years |
| Revenue vs nb_sold consistency | Computed unit_price; 3×IQR outlier check | Validates internal consistency |

---

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib seaborn
# Open da+profesional.ipynb in DataLab or Jupyter and run all cells
```

---

## 📁 Project Files

| File | Description |
|------|-------------|
| `index.html` | Project showcase webpage |
| `da+profesional.ipynb` | Full analysis notebook |
| `data/product_sales.csv` | Raw dataset (15,000 records) |
| `data/sales_clean.csv` | Cleaned dataset |
| `data/Sales Method Analysis.pptx` | Stakeholder presentation |
| `docs/sales_method_Analytics_Value_Report.pdf` | Value report for non-technical readers |
| `README.md` | This file |

---

**Status:** ✅ Analysis Complete · **Exam:** DataCamp Data Analyst Professional Practical

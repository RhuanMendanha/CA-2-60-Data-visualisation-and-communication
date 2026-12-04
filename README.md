# Online Retail – Data Visualisation & Communication

**Module:** Data Visualisation and Communication (CA2 – 60%)
**College:** CCT College Dublin · BSc (Hons) Computer Science, Year 4
**Author:** Rhuan Mendanha

---

## Overview

A UK-based online gift wholesaler has grown quickly but has never analysed its sales data in a structured way. Managers lack a clear visual picture of:

1. **Which products drive revenue?**
2. **Which countries matter most?**
3. **How do sales behave over time?** (seasonality, weekdays, hours)

This project answers those questions with a Jupyter notebook that:

- assesses data quality,
- cleans and prepares the data,
- explores it with static charts,
- and provides an interactive dashboard for non-technical managers.

**Dataset:** *Online Retail*, UCI Machine Learning Repository. It holds 541,909 invoice lines in 8 columns (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`) and covers **1 Dec 2010 – 9 Dec 2011**.

---

## Repository structure

```
├── CA02-60%.ipynb       # main notebook: data quality, cleaning, EDA, dashboard, conclusions
├── Online_Retail.xlsx   # raw dataset (as provided on Moodle / UCI)
├── figures/             # static charts exported by the notebook (PNG)
├── requirements.txt     # Python dependencies
├── .gitignore
└── README.md
```

---

## Notebook contents

| Section | What it does |
|---|---|
| **1. Introduction & setup** | Business context, the three business questions, libraries and a consistent colour scheme (blue = main measure, orange = highlight, grey = context) |
| **2. Data quality review** | Structure and types, missing values, duplicates, cancelled invoices, zero/negative quantities and prices, non-product stock codes, extreme quantities, partial periods |
| **3. Data cleaning & preparation** | Six logged cleaning steps, matching of cancellations to the original purchases, type conversion, derived variables, IQR flag for large orders |
| **4. Exploratory data analysis** | Descriptive statistics and nine static charts, each with an interpretation and a justification of the chart type |
| **5. Interactive dashboard** | ipywidgets + Plotly dashboard with filters, KPI cards and four linked charts |
| **6. Conclusions** | Answers to the business questions, recommendations, limitations and references |

### Data cleaning summary

| Step | Rows removed |
|---|---:|
| 1. Remove exact duplicates | 5,268 |
| 2. Remove cancellation lines | 9,251 |
| 3. Remove purchases reversed by a cancellation (same customer, product and opposite quantity) | 3,167 |
| 4. Remove quantity ≤ 0 (stock write-offs) | 1,336 |
| 5. Remove unit price ≤ 0 (free items, adjustments, bad debt) | 1,175 |
| 6. Remove non-product codes (postage, fees, manual lines, samples) | 2,291 |
| **Clean dataset** | **519,421 lines · 19,636 orders · 3,895 products · 38 countries** |

- **Guest orders kept:** rows with no `CustomerID` (about 25% of lines, 15% of revenue) are labelled **"Guest"** rather than deleted. They are valid sales.
- **Derived variables:** `Revenue`, `OrderValue`, `YearMonth`, `Weekday`, `Hour`, `Region` (UK / International), `CustomerType` (Registered / Guest) and `LargeOrder` (IQR rule).

### Charts used in the EDA

| Question | Chart |
|---|---|
| Sales over time | Line chart (monthly revenue) + bar panel (orders) |
| When customers buy | Heatmap (weekday × hour) |
| Top products | Horizontal bar chart (top 10 by revenue) |
| Revenue concentration | Pareto (cumulative) curve |
| Volume vs value | Scatter plot, log–log (units vs revenue per product) |
| Key countries | Two-panel bar chart (UK vs international + top 10 international markets) |
| Order size | Histogram with log x-axis |
| Order size by country | Box plot |
| Customer value | Scatter plot, log–log (orders vs spend per customer) |

### Interactive dashboard

The dashboard is built for **sales and operations managers**. It follows an *overview first, then detail* layout.

**Filters:**
- Period (month range slider)
- Region (All / UK / International)
- Countries (multi-select)
- Customer type (All / Registered / Guest)
- Minimum order value (log slider)
- Top N
- Reset button

**KPI cards:** Revenue, Orders, Registered customers, Average order value, Units sold.

**Charts:**
- Monthly revenue
- Top products
- Revenue by country
- Order value distribution

Every chart has hover tooltips, and every chart responds to every filter.

> ⚠️ The dashboard needs a **live Jupyter kernel**. GitHub's preview shows only the static parts of the notebook.

---

## Key findings

| Area | Finding |
|---|---|
| **Overall** | Net revenue of **£9.85M** from 19,636 orders and 4,322 registered customers. Cancellations represent about £894K. |
| **Seasonality** | Revenue is flat at about £0.5–0.75M per month until August. It then nearly doubles to a **peak in November 2011 (~£1.44M)**, driven by more orders before Christmas. |
| **Weekly pattern** | A B2B pattern: orders come Monday–Friday in office hours (busiest 10:00–15:00), none on Saturdays and few on Sundays. |
| **Products** | The best seller is the *Regency Cakestand 3 Tier* (~£170K). The top 10 products make only ~8% of revenue, while **about a fifth of products generate 80% of revenue** (Pareto). |
| **Countries** | The **UK is ~85% of revenue**. The leading export markets are the Netherlands, Ireland, Germany, France and Australia. The Netherlands, Ireland and Australia have very few customers but much larger orders. |
| **Orders** | Order values are strongly right-skewed: the **median is £301** and the mean is £502. International orders are typically larger than UK orders (e.g. Netherlands median ~£815). |
| **Customers** | 35% of registered customers ordered only once. The **top 20% of customers generate 74%** of registered revenue. |

### Recommendations

- Plan stock and staffing for Q4 from August.
- Protect key accounts, especially the large international buyers.
- Encourage guest buyers to register, so customer data can be collected.
- Review slow-moving products in the long tail.

### Limitations

- The data covers only 13 months, and December 2011 is incomplete.
- Revenue is not profit: there is no cost or discount data.
- Cancellation matching is approximate.
- Guest customers cannot be tracked over time.

---

## How to run

1. Clone the repository:
   ```bash
   git clone https://github.com/RhuanMendanha/CA-2-60-Data-visualisation-and-communication.git
   cd CA-2-60-Data-visualisation-and-communication
   ```
2. Install the dependencies (Python 3.10+ recommended; Anaconda already includes most of them):
   ```bash
   pip install -r requirements.txt
   ```
3. Open the notebook:
   ```bash
   jupyter lab "CA02-60%.ipynb"
   ```
4. Run all cells (**Run → Run All Cells**). Loading the Excel file takes about 45 seconds.

The notebook expects `Online_Retail.xlsx` in the **same folder** as the notebook. Charts are saved automatically to `figures/`.

---

## Video presentation

A 5-minute walkthrough of the notebook and the interactive dashboard: **https://drive.google.com/file/d/1Ss6WMuiznGA0_7L3v1T8M2IdVqiBuuzq/view?usp=sharing**

---

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · Plotly · ipywidgets · Jupyter

## Data source

Chen, D. (2015) *Online Retail* [Dataset]. UCI Machine Learning Repository. Available at: https://archive.ics.uci.edu/dataset/352/online+retail

The full reference list is at the end of the notebook.

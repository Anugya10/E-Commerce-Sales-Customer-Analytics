# E-Commerce Sales & Customer Analytics

**End-to-end analytics project: nested JSON → Python → MySQL → Power BI**

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-F2C811?logo=powerbi&logoColor=black)

Five years of e-commerce orders (2021–2025) turned into a clean relational database, 18 SQL business questions and a 4-page interactive Power BI report. The report answers one question for leadership: **is the business growing, and what is holding it back?**

📄 **[Read the full Insights & Recommendations report (PDF)](Ecommerce_Insights_and_Recommendations.pdf)**

---

## 📌 Headline results

| Metric | Value |
|---|---|
| Gross revenue (5 years) | **₹74.66 Cr** |
| Net revenue (successful payments) | ₹71.55 Cr |
| Orders | 50,000 (81,556 order lines) |
| Average order value | ₹14,932 (₹15,836 in 2025) |
| Customers | 2,499 · 99.6% ordered more than once |
| Revenue lost to failed payments | **₹3.11 Cr (4.2%)** |

---

## 🧩 Business problem

The business sells 48 products in 6 categories across 12 Indian cities. Raw order data arrives as one nested JSON file, so nobody could easily answer:

- Is revenue growing because we sell **more**, or because we charge **more**?
- Which products, categories and cities really drive revenue?
- Who are our most valuable customers, and what makes them valuable?
- How much money do failed payments cost us, and which payment method is the problem?

---

## 🏗️ Architecture

![Architecture](images/architecture.png)

| Step | Tool | What happens |
|---|---|---|
| 1. Extract | Python `json` | Load 50,000 nested orders (customer, payment and an items list per order) |
| 2. Transform | pandas | Flatten into 5 tables, remove duplicates, validate, add `Total_Amount`, year and month |
| 3. Load | SQLAlchemy → MySQL | Create tables with primary and foreign keys, load parents before children, check row counts |
| 4. Analyse | MySQL | Answer 18 business questions with CTEs, window functions and conditional aggregation |
| 5. Model & report | Power BI | Star schema on SQL views, 60+ DAX measures, 4 report pages |

---

## 📂 Dataset

| Item | Detail |
|---|---|
| Source | Synthetic e-commerce data, one JSON file |
| Period | 1 Jan 2021 – 31 Dec 2025 (5 complete years) |
| Volume | 50,000 orders · 81,556 order lines · 2,499 customers · 48 products |
| Dimensions | 6 categories · 12 cities · 5 payment methods (UPI, Credit Card, Debit Card, Net Banking, Cash on Delivery) |

**Sample record**

```json
{
  "order_id": "ORD000001",
  "order_date": "2021-11-09",
  "customer": { "customer_id": "C1826", "customer_name": "Customer_1826", "city": "Delhi" },
  "payment":  { "payment_method": "Cash on Delivery", "status": "Success" },
  "items": [ { "product_id": "P018", "product_name": "Cookware Set",
               "category": "Home & Kitchen", "quantity": 2, "price": 7590.03 } ]
}
```

---

## 🐍 Step 1–3: Python data preparation

The notebook flattens the JSON into five tables:

| Table | Columns | Rows |
|---|---|---|
| `customers` | customer_id (PK), customer_name, city | 2,499 |
| `products` | product_id (PK), product_name, category | 48 |
| `orders` | order_id (PK), order_date, customer_id (FK), year, month | 50,000 |
| `payments` | order_id (PK, FK), payment_method, status | 50,000 |
| `order_items` | order_id + product_id (PK), quantity, price, Total_Amount | 81,556 |

**Data quality checks (all passed)**

- ✅ 0 missing values in all 5 tables
- ✅ 0 rows with quantity or price ≤ 0
- ✅ 0 duplicate order IDs and 0 orders without items
- ✅ Row counts in MySQL match the notebook for all 5 tables
- ✅ Gross revenue in Power BI (₹74,66,20,488) matches the raw JSON to the rupee

---

## 🗄️ Step 4: SQL analysis

`Python_sql_Project.sql` answers 18 questions in five areas:

| Area | Questions | SQL techniques |
|---|---|---|
| Revenue & sales | Total revenue, AOV trend, monthly revenue, best and worst MoM growth, YoY growth | Subqueries, CTE chains, `LAG()`, `RANK()` |
| Customers | CLV, top 10 customers, repeat buyers, revenue share of top 10% | `GROUP BY … HAVING`, `NTILE(10)` |
| Products | Category revenue share, top products by revenue and quantity, top 3 per category | `DENSE_RANK() OVER (PARTITION BY …)` |
| Cities | Revenue and revenue per customer by city | `COUNT(DISTINCT)`, multi-table joins |
| Payments | Success rate by method, AOV by method, gross vs net vs failed revenue, failed revenue by method and city | `CASE WHEN` aggregation, `SUM() OVER ()` |

---

## 📊 Step 5: Power BI report

### Data model

Star schema built on MySQL views, at order-line grain:

- **Fact:** `fact_sales` (order_id, order_date, customer_id, product_id, payment_method, payment_status, quantity, price, total_amount)
- **Dimensions:** `dim_customer`, `dim_product`, `dim_payment`, `dim_date` (DAX calendar)
- **Helper tables:** `_Measures` (all measures in one place), `Revenue Basis` and `Product Metric` field parameters, `Top N` parameter (3–10)

### Report pages

| Page | Question it answers | Visuals |
|---|---|---|
| **1. Executive Overview** | Is the business growing, and where is the risk? | KPI cards, revenue by month vs last year, payment success by method, Top N products, category share |
| **2. Product Performance** | What do we sell, and what is changing? | Pareto chart (cumulative %), average price by category, YoY top and bottom movers, category mix over time |
| **3. Customer Insights** | Who buys, and what makes a customer valuable? | Top 10 customer table, revenue per customer by city, spend by order-frequency band, AOV trend |
| **4. Payment Health** | How much revenue do failed payments cost? | Failure rate by method, waterfall of failed revenue change vs last year, failure-rate trend, failed revenue by city |

### Features

- **Gross / Net revenue toggle** using a field parameter, applied across the report
- **Dynamic Top N** slicer (3–10 products) switching between revenue and quantity ranking
- **Time intelligence:** last year, YoY %, previous month, MoM %
- **Pareto analysis** with a cumulative revenue % measure and 80% reference line
- **Conditional colours** driven by DAX to highlight the best and worst bar in each chart
- **Dynamic KPI labels**, e.g. "▲ 0.5% vs last year", "4.2% of revenue failed"
- **Insight-led titles** on every chart, e.g. "Net Banking has the highest failure rate", "Electronics brings half of all revenue"
- Customer **order bands** (calculated column) for frequency segmentation
- Slicers for category, year, city and revenue basis, plus page navigation

**Key measures:** Gross Revenue, Net Revenue, Failed Revenue, Total Orders, AOV, Total Customers, Avg Revenue per Customer, Payment Success Rate, Failure Rate, Revenue LY, Revenue YoY %, Revenue MoM %, Category Share, Cumulative Revenue %, Product Revenue Rank, Failed Revenue Change.

---

## 💡 Key insights

1. **Growth is price-led and has stalled.** Revenue rose 14.2% from 2021 to 2025 while orders rose only 2.1%. Unit prices went up 14–16% on every product. In 2025 revenue grew just 0.5% and orders fell 1.7%.
2. **Electronics is half the business.** It earns 53.5% of revenue from 17% of units. Four electronics products alone make 43.6% of revenue, and 18 of 48 products make 80%.
3. **A loyal core drives value.** 25% of customers (26+ orders) bring in 50.4% of revenue and spend 4.3x more than low-frequency customers. Basket size is the same in every group, so frequency is what matters.
4. **New customers have almost stopped.** 2,286 of 2,499 customers first ordered in 2021; only 3 new customers joined in 2025.
5. **Failed payments cost ₹3.11 Cr.** The failure rate has stayed between 3.9% and 4.4% for five years.
6. **Net Banking is the weakest method.** It fails 7.7% of the time (5.4x Cash on Delivery) and was the only method with more failed revenue in 2025.
7. **Cities differ in loyalty, not basket size.** Kolkata customers spend ₹3.41 L each vs ₹2.82 L in Delhi, while AOV is within ₹600 in every city.

## ✅ Recommendations

| # | Recommendation | Priority |
|---|---|---|
| 1 | Fix Net Banking failures with the payment gateway and make UPI the default checkout option (≈ ₹6 L a year) | High |
| 2 | Send an instant retry link (UPI / COD) after a failed payment; recovering 1 in 3 is worth ≈ ₹20 L a year | High |
| 3 | Grow order volume with bundles and cross-sell; 56% of orders contain only one product | High |
| 4 | Restart customer acquisition with a referral programme run through the 633 most loyal customers | High |
| 5 | Protect the top 25% with a loyalty tier | Medium |
| 6 | Reduce dependence on Electronics by pushing strong Sports and Home & Kitchen products | Medium |
| 7 | Raise order frequency in high-customer, low-spend cities (Delhi, Jaipur, Surat) | Medium |
| 8 | Review falling products: Sneakers (−18%), Face Wash and Skipping Rope (−12%) | Low |

Full analysis, every chart and the reasoning behind each recommendation are in the **[Insights & Recommendations PDF](Ecommerce_Insights_and_Recommendations.pdf)**.

---

## 📁 Repository structure

```
ecommerce-sales-customer-analytics/
├── data/
│   └── ecommerce_50000_orders_2021_2025.json
├── python/
│   └── Python_script.ipynb              # JSON → pandas → MySQL
├── sql/
│   └── Python_sql_Project.sql           # 18 business questions
├── powerbi/
│   └── E_Com_Sales_Report.pbix
├── images/
│   ├── architecture.png
│   └── (report page screenshots)
├── Ecommerce_Insights_and_Recommendations.pdf
├── Project_Overview.pdf
└── README.md
```

---

## ▶️ How to run

1. **Set up MySQL** and create a database named `files`.
2. **Set your database password** as an environment variable (never hard-code it):
   ```bash
   export MYSQL_PWD="your_password"
   ```
   In the notebook:
   ```python
   import os
   from urllib.parse import quote_plus
   from sqlalchemy import create_engine
   pwd = quote_plus(os.environ["MYSQL_PWD"])
   engine = create_engine(f"mysql+pymysql://root:{pwd}@127.0.0.1:3306/files")
   ```
3. **Install the packages:** `pip install pandas sqlalchemy pymysql`
4. **Run the notebook** top to bottom. The last cell prints a row-count check for all 5 tables.
5. **Run the SQL file** in MySQL Workbench to see the business answers.
6. **Open the `.pbix`** in Power BI Desktop, point the MySQL source to your server and click **Refresh**.

---

## 🛠️ Skills demonstrated

`Python` · `pandas` · `JSON normalisation` · `SQLAlchemy` · `MySQL` · `Relational modelling (PK/FK)` · `CTEs` · `Window functions` · `Power BI` · `Star schema` · `DAX` · `Time intelligence` · `Field parameters` · `Data storytelling`

---

## 👤 Author

**Anugya Singhal** · Data Analyst (Power BI | SQL | Python)

🔗 [LinkedIn](https://www.linkedin.com/in/your-profile) · 🔗 [Portfolio](https://github.com/your-username)

> *Dataset is synthetic and created for portfolio purposes. It does not represent any real company.*

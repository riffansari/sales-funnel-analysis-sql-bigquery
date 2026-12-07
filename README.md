# Sales Funnel Analysis - SQL + BigQuery

A SQL analysis in Google BigQuery that traces website visitors through a five-step purchase funnel, showing where users drop off, which traffic sources convert and what each visitor is worth.

> **Dataset:** 9,381 website events from 5,000 users, recorded between 30 December 2025 and 3 February 2026. Each event has an event ID, user ID, event type, timestamp, product ID, traffic source and, for purchases, an amount. The data has no duplicate events, and every purchase has an amount.

---

## 🔄 Project Workflow

1. **Set up BigQuery.** Create a Google Cloud project and a BigQuery dataset, then load `raw-data.csv` into a table named `user_events`.
2. **Preview the data** with a quick `SELECT *` to confirm the columns and data types.
3. **Define the funnel.** Count the distinct users who reach each of the five stages.
4. **Measure conversion** between stages, by traffic source, and over time.
5. **Value the traffic** with revenue per order, per buyer and per visitor.

**The five funnel stages**

| Stage | Event type |
|---|---|
| 1 | `page_view` |
| 2 | `add_to_cart` |
| 3 | `checkout_start` |
| 4 | `payment_info` |
| 5 | `purchase` |

---

## 💼 Business Value

Online businesses can see their traffic and their sales, but not what happens in between. Without a funnel view, it is hard to say where shoppers give up, which marketing channels bring buyers rather than browsers, or how much a visit is worth. This project traces every user from first page view to purchase and turns those questions into numbers.

**What the analysis delivers**

- **Where shoppers drop off.** A five-step funnel with step-to-step and overall conversion rates points to the weakest step.
- **Which channels convert.** Conversion rates by traffic source show which channels bring buyers, not just visitors.
- **How long buying takes.** Time from first view to cart to purchase shows how quickly shoppers decide.
- **What traffic is worth.** Average order value, revenue per buyer and revenue per visitor put a price on each visit.
- **Repeatable.** The queries run again on fresh data, and the funnel pattern works for any journey with ordered steps, such as sign-ups or onboarding.

**Decisions it can support**

| Business question | Analysis | Example decision |
|---|---|---|
| Where do users drop off? | Funnel stages and conversion rates | Fix the weakest step first |
| Which traffic sources convert? | Funnel by source | Shift marketing budget towards sources that bring buyers |
| How long does a purchase take? | Time to conversion | Time cart reminders and offers to the buying window |
| What is a visitor worth? | Revenue funnel | Set limits on what to pay to acquire a visitor |
| Is checkout working? | Checkout-to-payment and payment-to-purchase rates | Look for payment friction if completion falls |

### Funnel at a glance

| Stage | Users | Conversion from previous stage |
|---|---|---|
| Page view | 5,000 | n/a |
| Add to cart | 1,553 | 31% |
| Checkout start | 1,103 | 71% |
| Payment info | 899 | 82% |
| Purchase | 826 | 92% |

The overall conversion rate is **16.5%**, shown as 17% in the query because rates are rounded to whole percentages.

### Sample insights from the data

Figures come from the queries in `sql/sales-funnel-analysis.sql`. Rows marked † were calculated from the underlying data and are not in the current script. Amounts are shown as recorded in the data.

| Area | Finding |
|---|---|
| **Biggest drop-off** | Page view to cart loses **3,447 users**, which is **83% of all drop-offs** †. Once users reach payment, **92%** go on to purchase |
| **Best channel** | **Email** converts best: **34%** of visitors purchase, followed by paid ads (21%), organic (17%) and social (7%) |
| **Volume vs quality** | **Organic** brings the most visitors (2,038) and buyers (343). **Social** brings 1,472 visitors but only 102 buyers |
| **Where channels differ** | Cart-to-purchase rates are similar across sources (51% to 57%), so the gap opens at the first step: **62%** of email visitors add to cart, against **14%** of social visitors |
| **Speed** | Buyers take **24.6 minutes** on average from first view to purchase: 11.2 minutes to add to cart, then 13.5 minutes to complete the order |
| **Revenue** | **826 orders** brought in **87,975** in revenue. Average order value is **106.51**, and each visitor is worth **17.60** on average. Every buyer placed exactly one order, so revenue per buyer equals average order value |
| **Value by channel †** | An email visitor is worth about **34.25**, against 22.20 for paid ads, 18.29 for organic and **7.70** for social. Average order values are similar across channels (101 to 111), so the difference comes from conversion, not basket size |

> **How the funnel is measured:** each stage counts the distinct users who triggered that event. In this dataset every buyer completed all earlier steps, so stage counts nest and conversion rates never exceed 100%. The time analysis covers purchasers only and uses each user's first event of each type, with whole minutes counted by `TIMESTAMP_DIFF`.

---

## 🧱 The Analysis

All queries are in `sql/sales-funnel-analysis.sql`.

| # | Analysis | Output | Question answered |
|---|---|---|---|
| 1 | **Funnel stages** | Distinct users at each of the five stages | How many users reach each step? |
| 2 | **Conversion rates** | Step-to-step and overall conversion rates | Where do users drop off? |
| 3 | **Funnel by source** | Views, carts and purchases, with cart, purchase and cart-to-purchase rates, per traffic source | Which channels convert? |
| 4 | **Time to conversion** | Average minutes from view to cart, cart to purchase and view to purchase | How long does buying take? |
| 5 | **Revenue funnel** | Visitors, buyers, orders, revenue, average order value, revenue per buyer and per visitor | What is traffic worth? |

### Table structure

| Column | Type  | Used for |
|---|---|---|
| `event_id` | Integer | Unique event identifier |
| `user_id` | Integer | Counting distinct users |
| `event_type` | String | Funnel stage (`page_view`, `add_to_cart`, `checkout_start`, `payment_info`, `purchase`) |
| `event_date` | Timestamp | Time to conversion |
| `product_id` | Integer | Not used yet |
| `amount` | Float | Revenue (filled for purchases only) |
| `traffic_source` | String | Funnel by source (`organic`, `social`, `paid_ads`, `email`) |

---

## 🧮 SQL Highlights

Table paths are shortened to `project.dataset.user_events` below. The script uses the full path.

**Funnel stages**: conditional counting turns one event column into five stages.

```sql
WITH funnel_stages AS (
  SELECT
    COUNT(DISTINCT CASE WHEN event_type = 'page_view'      THEN user_id END) AS stage_1_views,
    COUNT(DISTINCT CASE WHEN event_type = 'add_to_cart'    THEN user_id END) AS stage_2_cart,
    COUNT(DISTINCT CASE WHEN event_type = 'checkout_start' THEN user_id END) AS stage_3_checkout,
    COUNT(DISTINCT CASE WHEN event_type = 'payment_info'   THEN user_id END) AS stage_4_payment,
    COUNT(DISTINCT CASE WHEN event_type = 'purchase'       THEN user_id END) AS stage_5_purchase
  FROM `project.dataset.user_events`
)
SELECT
  stage_1_views,
  stage_2_cart,
  ROUND(stage_2_cart * 100 / stage_1_views) AS view_to_cart_rate,
  stage_5_purchase,
  ROUND(stage_5_purchase * 100 / stage_1_views) AS overall_conversion_rate
FROM funnel_stages;
```

**Funnel by traffic source**: the same counting, grouped by channel, with a conversion rate at each step.

```sql
SELECT
  traffic_source,
  COUNT(DISTINCT CASE WHEN event_type = 'page_view'   THEN user_id END) AS views,
  COUNT(DISTINCT CASE WHEN event_type = 'add_to_cart' THEN user_id END) AS carts,
  COUNT(DISTINCT CASE WHEN event_type = 'purchase'    THEN user_id END) AS purchases
FROM `project.dataset.user_events`
GROUP BY traffic_source
ORDER BY purchases DESC;
```

**Time to conversion**: the first time each user did each action, then the gap in minutes.

```sql
WITH user_journey AS (
  SELECT
    user_id,
    MIN(CASE WHEN event_type = 'page_view'   THEN event_date END) AS view_time,
    MIN(CASE WHEN event_type = 'add_to_cart' THEN event_date END) AS cart_time,
    MIN(CASE WHEN event_type = 'purchase'    THEN event_date END) AS purchase_time
  FROM `project.dataset.user_events`
  GROUP BY user_id
  HAVING MIN(CASE WHEN event_type = 'purchase' THEN event_date END) IS NOT NULL
)
SELECT
  COUNT(*) AS converted_users,
  ROUND(AVG(TIMESTAMP_DIFF(purchase_time, view_time, MINUTE)), 2) AS avg_total_journey_minutes
FROM user_journey;
```

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **BigQuery** | Google Cloud project and dataset setup, loading a CSV into a table, querying with standard SQL |
| **SQL** | CTEs, conditional aggregation with `COUNT(DISTINCT CASE WHEN ...)`, `GROUP BY` and `HAVING`, `TIMESTAMP_DIFF`, `ROUND` |
| **Analysis** | Funnel and conversion analysis, channel comparison, time-to-conversion, revenue per visitor |
| **Business communication** | Turning event data into a conversion story and decision-ready metrics |

---

## 🚀 Getting Started

**Requirements:** a Google account. The free BigQuery sandbox is enough.

1. Create a Google Cloud project and open **BigQuery**.
2. Create a dataset, then create a table named `user_events` by uploading `raw-data.csv` (file format CSV, schema auto-detect). Check that `event_date` loads as a `TIMESTAMP`.
3. Preview the data to confirm the load:
   ```sql
   SELECT * FROM `your-project.your_dataset.user_events` LIMIT 50;
   ```
4. Open `sql/sales-funnel-analysis.sql`. The script references the table as `sql-practice-512212.sql_practice512212.user_events`, so replace that with your own `project.dataset.table`.
5. Run the queries one at a time in the BigQuery console.

---

## 📁 Repository Structure

```text
sales-funnel-analysis-sql-bigquery/
├── raw-data.csv                      # Website event data: 9,381 events from 5,000 users
├── sql/
│   └── sales-funnel-analysis.sql     # Funnel, source, timing and revenue analysis
└── README.md
```

---

## 🔭 Potential Enhancements

- **Show rates to one decimal place.** Whole-number rounding hides small differences, for example 16.5% appears as 17%.
- **Add a product-level funnel** using `product_id`, which is in the data but not yet used.
- **Break results down by week** using `event_date`, to see whether conversion is changing over time.
- **Add revenue per visitor and time to convert by traffic source**, since both vary by channel.
- **Use `SAFE_DIVIDE`** so a segment with no carts cannot cause a division-by-zero error.
- **Enforce step order** so the funnel stays valid on messier data where users can skip steps.
- **Visualise the funnel** by connecting the results to Looker Studio or Power BI.

---

## 👤 Author

**Riffansari** · [GitHub](https://github.com/riffansari)

*This project uses sample data for portfolio and learning purposes.*

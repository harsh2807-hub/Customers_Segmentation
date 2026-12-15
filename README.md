# Customer Segmentation and Predictive Customer Lifetime Value

Segmenting the customers of an online gift retailer by how they buy, predicting how much each will spend in the next six months, and turning that into a retention plan. The prediction is tested against real, held-out future spend.

**Short version for a non-technical reader:** [EXECUTIVE_SUMMARY.md](EXECUTIVE_SUMMARY.md)

## Results

| | |
|---|---|
| Customers analysed | 5,869 (with a Customer ID and at least one purchase) |
| Segments (K-means, k=4) | Champions 953, Loyal 1,879, New 1,383, Lost 1,654 |
| Champions' share of predicted spend | about 64% from 16% of customers |
| Prediction test (last 6 months hidden) | purchases predicted 7,695 vs 7,799 real; correlation per customer 0.85 |
| Business test | top 10% by predicted spend reach 61.6% of real revenue (naive "biggest past spenders": 60.4%) |
| Retention list | the 1,000 customers with most revenue at risk cover £272k of £341k at risk (80%) |

## Data

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI Machine Learning Repository): about 1.07 million invoice lines of a UK-based online gift-ware retailer, 1 December 2009 to 9 December 2011. The data is **not** included in this repository: download `online_retail_II.xlsx` and save it as `data/raw/online_retail.xlsx`.

## What each notebook does

| Notebook | What it does |
|---|---|
| `01_data_cleaning` | Loads both sheets, removes the overlap between them, duplicates, non-product codes (postage, fees, tests) and rows without a Customer ID. 1,067,371 rows become 795,499 rows and 5,921 customers. |
| `02_eda` | Revenue over time, seasonality, revenue by country, concentration (Lorenz curve), order frequency and basket size. |
| `03_rfm` | One row per customer: recency, frequency, monetary, tenure, average basket, product variety, regularity of buying. |
| `04_segmentation` | Log transform and scaling, K-means (k chosen with elbow and silhouette), cross-check with hierarchical clustering, a 1-to-5 RFM score as baseline, a check without the top 1% of customers. |
| `05_clv` | BG/NBD and Gamma-Gamma (`lifetimes`) with an 18-month calibration and 6-month holdout, checks against real spend, a gradient boosting baseline, and the final six-month prediction. |
| `06_business` | Segment values, churn risk, a 2x2 prioritisation, the 1,000-customer retention list and a campaign simulation. |

Outputs are in `outputs/`: `customer_segments_clv.csv` (customer, segment, predicted six-month spend) and `retention_priority.csv` (the 1,000 customers with a suggested action).

## Key decisions

- **Net revenue, not gross.** Returns are subtracted from spend everywhere. A customer who bought £168,000 and cancelled it twelve minutes later is worth about £3, not £168,000.
- **Rows without a Customer ID are excluded** from customer-level work: 13.7% of revenue cannot be tracked or targeted.
- **Postage, fees and test entries are dropped**; manual sales and their refunds (code `M`) and discounts are kept, because they offset each other like normal returns.
- **Recency for the CLV model is not the same as in the RFM table.** In `lifetimes`, recency is the time between the first and last purchase; in `03_rfm` it is the days since the last purchase.
- **Time split:** the model learns from data up to 9 June 2011 (about 18 months) and is tested on the last 183 days. A shorter holdout would have too few purchases to compare; a longer one would leave the model too little history.
- **One-time buyers** get the median value of repeat buyers, because Gamma-Gamma needs a repeat purchase.
- **Refunded customers are flagged.** 44 customers whose net spend is below 10% of their gross purchases are set to zero in `clv_6m_clean`, so that a refunded order does not make someone the top customer.
- **Value if a customer stays** (used for the retention list) is their past net spending pace scaled to six months, with at least 90 days of history, to avoid absurd values for brand-new customers.

## Limitations

- The model **under-predicts total spend by about 19%** (the number of purchases is right, but the value per purchase is too low), so use the numbers to **rank** customers, not as exact forecasts.
- BG/NBD gives every customer with a single purchase a probability of being active of exactly 1.00, so the risk of one-time buyers is not measured.
- Predicted spend is **revenue, not profit**, and the share of customers a campaign would keep (20% in the simulation) is an assumption that should be tested on a small group first.
- One holdout period and one random train/test split were used.
- Customers without an ID (13.7% of revenue) and brand-new customers are not covered.

## How to run

1. Python 3.11, then `pip install -r requirements.txt`.
2. Put the data at `data/raw/online_retail.xlsx` (see above).
3. Run the notebooks in order, `01` to `06`. Each one reads the file the previous one saved in `data/processed/`. The first run of `01` takes a few minutes, because reading the Excel file is slow; it then caches a parquet copy.

The notebooks were written with a kernel named `Python (customer-seg)`; pick any kernel with the packages installed.

## Project brief

The task this project follows is in `ds-case-study-1-customer-segmentation-clv.md`.

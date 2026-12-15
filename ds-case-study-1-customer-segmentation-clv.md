# Case Study 1: Customer Segmentation & Predictive Customer Lifetime Value (CLV)

**Domain:** E-commerce / Marketing Analytics
**Core techniques:** RFM feature engineering, unsupervised clustering, probabilistic CLV modeling (BG/NBD + Gamma-Gamma)
**Builds on:** Your classification/regression foundations — adds unsupervised learning and probabilistic modeling, which you haven't covered yet

---

## 1. Business Problem

An online retailer currently treats every customer the same way — same email frequency, same discount codes, same retention effort. Leadership wants to move to a segment-aware strategy but is asking three concrete questions before approving budget:

1. Who are our most valuable customers, and are we actually protecting that relationship?
2. Which customers are quietly drifting away before they fully churn?
3. If we had to pick 1,000 customers to spend a limited retention budget on, which 1,000 — and how much future revenue does that decision actually protect?

Your job is to answer all three with data, not intuition — producing customer segments *and* a defensible, forward-looking value estimate per customer, not just a backward-looking "who spent the most last year" report.

## 2. Dataset Description & Source

**Dataset:** Online Retail II
**Source:** UCI Machine Learning Repository — https://archive.ics.uci.edu/dataset/502/online+retail+ii
(Also mirrored on Kaggle if you prefer a `.csv` download; the UCI page also exposes it via the `ucimlrepo` Python package.)

- Real invoice-level transactions from a UK-based, non-store online retailer selling all-occasion gift-ware, 01/12/2009 to 09/12/2011.
- ~1,067,371 rows.
- Columns: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.
- Invoices starting with `C` are cancellations. A meaningful share of rows have no `CustomerID` (guest/unidentified transactions) and must be excluded from any customer-level analysis — document this as a scoping decision, not something you quietly drop.
- Many customers are wholesalers, so the spend distribution is heavily right-skewed — a handful of B2B accounts dwarf typical retail baskets. This matters for how you scale features later.

## 3. Project Objectives

1. Engineer a clean, defensible RFM (Recency, Frequency, Monetary) feature set at the customer level.
2. Segment customers using clustering, and profile each segment in plain business language.
3. Build a **predictive** CLV model that estimates each customer's expected future value, validated against real held-out future spend — not just a static "total spend to date" number.
4. Convert the output into a prioritization framework a marketing team could actually act on.

## 4. Step-by-Step Approach

### Step 1 — Data Cleaning
- Remove or separately flag cancellation invoices (`InvoiceNo` starting with `C`) and decide whether you're measuring gross or net revenue — state your choice and stick to it everywhere downstream.
- Drop rows with missing `CustomerID` for the customer-level analysis, but keep a note of what fraction of revenue that excludes.
- Handle negative `Quantity` (returns) and zero/negative `UnitPrice` rows explicitly rather than silently filtering.
- Check for duplicate rows and obvious data-entry anomalies (e.g., absurd quantities).

### Step 2 — Exploratory Data Analysis
- Transaction volume and revenue over time; identify seasonality (this is a gift-ware retailer — expect a strong Q4 spike).
- Revenue concentration by country and by customer (plot a Lorenz curve or cumulative revenue share — you'll likely find a small share of customers drive a large share of revenue).
- Distribution of order frequency and basket size per customer.

### Step 3 — RFM Feature Engineering
Pick a snapshot date (e.g., the last date in the dataset) and compute, per `CustomerID`:
- **Recency** — days since last purchase.
- **Frequency** — number of distinct invoices.
- **Monetary** — total net spend.
- Extend beyond textbook RFM: tenure (days since first purchase), average basket size, product/category diversity (distinct `StockCode` count), and purchase-interval variability (std. dev. of days between orders) — these extra features are what separate a real segmentation from a tutorial one.

### Step 4 — Segmentation
- Log-transform Frequency and Monetary (both are heavily skewed) before scaling.
- Run K-Means; choose *k* using both the elbow method and silhouette score, not elbow alone.
- Cross-check against hierarchical clustering to see if the cluster structure is stable across methods.
- Profile each cluster in business terms (e.g., "Champions," "Loyal but fading," "New," "At-risk," "Lost") and sanity-check the profiles against the RFM values directly — a cluster should make intuitive sense before you trust it.
- Compare your clustering output against a manual RFM quantile score (the classic 5×5×5 scoring) as a baseline — does clustering find anything the simple heuristic misses?

### Step 5 — Predictive CLV
- Split the timeline into a **calibration period** and a **holdout period** (e.g., calibrate on the first ~18 months, hold out the last ~6 for validation).
- Implement probabilistic CLV using the `lifetimes` Python package:
  - **BG/NBD model** — estimates each customer's probability of still being "alive" (an active customer) and their expected future transaction count.
  - **Gamma-Gamma model** — estimates expected monetary value per transaction, conditional on frequency.
  - Combine both to get an expected CLV over a defined future window.
- Build a simpler supervised regression baseline too (predict holdout-period spend from calibration-period RFM features, e.g., with gradient boosting) — you want to be able to say *why* the probabilistic approach is or isn't better, not just use it because it sounds advanced.

### Step 6 — Business Translation
- Cross-tabulate cluster label × predicted CLV into a 2×2-style prioritization view (e.g., high predicted CLV + high churn risk = urgent retention target; low CLV + low risk = leave alone).
- Simulate the impact of a hypothetical retention campaign aimed only at the "high value, high risk" segment, and estimate the revenue at stake.

### Step 7 — Reporting
Summarize segment definitions, sizes, and recommended actions in a format a marketing stakeholder — not a data scientist — could read in five minutes.

## 5. Expected Deliverables

- A runnable Jupyter notebook covering cleaning, EDA, RFM engineering, clustering, and CLV modeling, with evaluation baked in (not a separate afterthought).
- A customer segment lookup table (CSV: `CustomerID`, segment, predicted CLV) — the kind of artifact you'd actually hand off to a marketing team.
- A one-page executive summary (or a short slide) defining each segment and the recommended action per segment.
- A GitHub repo with a clear README explaining your methodology and key decisions (cancellations handling, missing-CustomerID scoping, calibration/holdout split).

## 6. Evaluation Metrics

- **Clustering quality:** silhouette score, Davies–Bouldin index, and — just as important — whether a non-technical stakeholder would find the segment names/profiles believable.
- **CLV prediction accuracy:** MAE/RMSE of predicted vs. actual holdout-period spend; a calibration plot (predicted vs. actual spend by decile) to check the model isn't just accurate on average while being wrong customer-by-customer.
- **Business validation:** what share of actual holdout revenue came from your top-predicted-CLV decile? (A concentration check — if your top 10% predicted customers didn't deliver a disproportionate share of real revenue, the model isn't adding value over a naive "biggest spender" ranking.)

## 7. Possible Challenges & How to Handle Them

- **Returns and cancellations distort monetary value.** Decide gross vs. net revenue explicitly in Step 1 and apply it consistently — don't let it drift between EDA and modeling.
- **Missing `CustomerID` on guest transactions.** You cannot attribute these to any customer; exclude them from customer-level work and report the excluded revenue share so the scope limitation is visible, not hidden.
- **Right-censoring.** At your snapshot date, you don't know a customer's true future — a customer who "looks" dormant might simply buy once a year. This is exactly what BG/NBD is built to handle; a naive average-based CLV formula is not, so this is a good point to explain *why* you chose the probabilistic model.
- **Skewed, wholesaler-heavy spend distribution.** A few huge B2B accounts can dominate K-Means. Log-transform monetary/frequency features, and consider reporting results with and without the top 1% of accounts to show you checked.
- **Choosing the calibration/holdout split.** Too short a calibration period starves BG/NBD of the repeat-purchase signal it needs; document why you picked your split, and note which low-frequency customers the model will inherently struggle with.

## 8. What Makes This Better Than an Average Tutorial Project

Most "customer segmentation" tutorials stop at "run K-Means on RFM, plot three clusters, done." This case study requires you to go further in three specific ways: (1) genuine **probabilistic CLV modeling** (BG/NBD + Gamma-Gamma) — the same class of model used in production at real subscription and e-commerce companies, not a naive average-spend estimate; (2) an actual **temporal holdout validation** of that CLV prediction against real future spend, which almost no tutorial project bothers to do; and (3) translating unsupervised clusters into a **quantified, actionable prioritization framework** rather than stopping at a pretty scatter plot of clusters.

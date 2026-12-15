# Customer Segmentation and Predicted Value: Executive Summary

**For:** the marketing team of an online gift retailer. **Data:** 1 December 2009 to 9 December 2011, 5,869 customers with a Customer ID (86% of revenue; the rest cannot be tracked). **Time to read:** five minutes.

## What we did

We grouped customers by how they buy (how recently, how often, how much), and predicted how much each will spend in the **next six months**. The prediction was tested by hiding the last six months of data and checking it against what really happened.

## The four segments

| Segment | Customers | Typical customer, so far | Share of predicted spend, next 6 months | What to do |
|---|---|---|---|---|
| **Champions** | 953 (16%) | last order 17 days ago, 15 orders, £5,909 spent | **64%** | Protect with personal service and early access. Losing one costs the most. |
| **Loyal** | 1,879 (32%) | last order 54 days ago, 5 orders, £1,503 spent | 26% | Keep them buying with reminders and a reward for the next order. Some can become Champions. |
| **New** | 1,383 (24%) | first bought about 6 months ago, last order 71 days ago, 2 orders, £354 spent | 8% | Aim at the second purchase with a follow-up offer. Future Champions come from here. |
| **Lost** | 1,654 (28%) | last order 457 days ago, 1 order, £322 spent | 3% | Cheap, automatic win-back message only. |

*"Typical" means the middle customer of the segment (the median). "Spent" is the total since the first order, after returns.*

Predicted spend for the next six months is about **£4.5 million** in total.

## The three questions

1. **Who are our most valuable customers?**
   The 953 Champions bring in about 64% of the predicted spend. Most are still active, but 26 look likely to have left.
2. **Who is drifting away?** Fewer customers than expected. Only 288 customers have less than a 50% chance of still being active, and only 32 of our high-value customers are at real risk (about £112,000 of six-month spending pace). Customers who bought only once cannot be judged, because there is no repeat pattern to learn from.
3. **Which 1,000 customers should get the retention budget?** The 1,000 with the most revenue at risk cover £272,000 of the £341,000 at risk (80%). If a campaign kept 20% of that, it would protect about **£54,000** over six months, 5.6 times more than choosing 1,000 customers at random. The list is in `outputs/retention_priority.csv`, each customer with a suggested action.

## How far to trust it

- The model ranks customers well: the top 10% by predicted spend brought in 62% of the real revenue in the hidden months, and it beat a standard machine-learning model (average error £512 against £615).
- Amounts are **about 19% too low**. Use the numbers to **rank** customers, not as exact forecasts.
- The numbers are **revenue, not profit**, and the 20% "save rate" is an assumption. Test it on a few hundred customers before spending the full budget.
- 44 customers whose purchases were mostly refunded are set to zero, so they do not appear as top customers.

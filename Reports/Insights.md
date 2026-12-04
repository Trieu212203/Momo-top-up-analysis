# 📊 MoMo Top-up: Business Insights

This report summarizes the findings from the MoMo top-up transaction analysis (full year 2020). It is organized around the three dashboard pages: **Monthly Performance, User Behavior, and Merchant Analysis**, followed by the cashback proposal and the data limitations behind every conclusion.

**Scope after cleaning:** 13,494 transactions · 13,389 users · 5 carriers · GMV **694.3M VND** · MoMo commission revenue **18.7M VND** · AOV **≈51.5K VND**.

> ⚠️ **Read this first – the dataset has ~1 transaction per user.** 13,288 of 13,389 users (99.2%) appear only once in 2020, and nobody appears more than 3 times. The data behaves like a *sample of one transaction per user*, not a full transaction log. Conclusions about purchase frequency, loyalty, retention or churn **cannot** be drawn from it. See [Data limitations](#5-data-limitations--methodology-notes).

---

## 1. Monthly Performance Analysis

![Monthly Performance](../Dashboard/Monthly_performance.png)

### 🔍 Key Insights
* **Growth comes from more users, not more frequent users.** Monthly transactions grew from 999 (Jan) to 1,255 (Dec), +26%. Active users grew almost identically (999 → 1,234), and transactions per active user stay at ≈1.0 every month.
* **Steady growth, no Q1–Q2 collapse.** Transactions rise every quarter: Q1 3,069 → Q2 3,249 → Q3 3,495 → Q4 3,681. Revenue grows from Q1 to Q3 and is flat in Q4 (4.90M → 4.87M) because AOV fell at the end of the year. With only one year of data, this cannot be called *seasonality*, and the data contains nothing that links it to COVID-19 or to specific campaigns.
* **AOV is drifting down slowly.** AOV moves from ≈53.6K (Jan) to ≈48.9K (Dec); the lowest months are May (48.0K) and Nov (48.8K). Since frequency per user does not increase, this is **not** "smaller but more frequent purchases" – the mix is shifting towards smaller top-ups (and towards newer users, who top up less; see §2).
* **ARPU ≈ revenue per transaction.** Because each active user has ≈1 transaction per month, monthly ARPU (1,270–1,450 VND) moves together with AOV and the carrier mix. It is not an independent signal of monetization.
* **Best month / weekday.** September had the highest revenue (1.70M). Wednesday earns the most revenue per calendar day (≈57.8K VND/day), Sunday the least (≈44.3K VND/day). Day-of-month volume peaks at month end (28th–30th) and on the 10th and 20th.

### 💡 Recommendations
* Track growth as **number of transacting users** and **AOV**, not frequency, until a full transaction log is available.
* Test bundling / tiered incentives on the 100K–200K denominations to push AOV up (these tiers drive ~45% of revenue, see §2).
* Investigate what drives the month-end and 10th / 20th peaks (pay days, carrier promotions?) and schedule campaigns around them.

---

## 2. User Behavior & Demographics

![User Behavior](../Dashboard/User_behavior.png)

### 🔍 Key Insights
* **Top-up for others (`Mua hộ`) is the most valuable behavior.** Only 16.6% of transactions are top-ups for another phone number, but they generate **38.2% of revenue**, with an AOV of **≈113K VND vs ≈39K** for self top-ups (≈2.9×). The share of `Mua hộ` rises with age (11% for 18–22 → 25% for >37).
* **Top-up amounts follow fixed denominations.** 10K, 20K, 50K and 100K make up 88% of transactions. These are the carriers' standard top-up values, so the "spikes" reflect product design rather than a behavioral pattern. Amounts ≤50K are 78% of transactions but only 41% of revenue; 100K–200K are 20% of transactions and 45% of revenue.
* **Concentration is about ticket size, not loyal customers.** The top 20% of users generate **≈57%** of revenue (not 65%). Since almost every user has one transaction, this is simply the top 20% largest transactions – it does **not** show a small group of loyal high-value users.
* **Biggest segment ≠ most valuable segment.** Users aged 23–32 bring the most revenue (≈46%) because they are the largest group (≈46% of users). Per user, value increases with age: ARPU is ≈950 VND for 18–22, ≈1,310 for 23–27, ≈1,460 for 28–32, ≈1,650 for 33–37 and ≈1,780 for >37.
* **Revenue is not concentrated in the big cities.** `Other Cities` accounts for ≈51% of revenue and ≈53% of users; HCMC ≈33%, HN ≈11%, Unknown ≈5%. HCMC users have a slightly higher ARPU (≈1,490 vs ≈1,350 for Other Cities).
* **Newer users top up smaller amounts.** AOV by first-top-up year falls from ≈61.8K (2016 cohort) to ≈48.0K (2020 cohort). Transactions from users in their first MoMo month (`Type_user = New`, 7.3% of transactions) have an AOV of ≈39K and use `Mua hộ` half as often (8.9% vs 17.2%). The cohort table on the dashboard counts **users per cohort year**, so the 2020 row grows during the year simply because new users keep joining – it is not evidence of "higher engagement" of recent cohorts.

### 💡 Recommendations
* **Promote top-up for others** (e.g. "top up for family" shortcuts, saved contacts, incentives on the first `Mua hộ`), especially for younger and new users, where its share is lowest.
* For acquisition, weigh **segment size** (23–32, Other Cities) against **value per user** (33+ and HCMC have higher ARPU), instead of using total revenue alone.
* To study loyalty, retention and churn, request the **full transaction history** of each user; the current sample cannot support those analyses.

---

## 3. Merchant (Carrier) Analysis

![Merchant Analysis](../Dashboard/Merchant_analysis.png)

### 🔍 Key Insights
* **Viettel dominates volume but not revenue.** Viettel has 50.2% of transactions and 51.5% of GMV, but only **38.2% of revenue**, because its commission rate is the lowest (2% vs 3% for Mobifone and 4% for the others).
* **Commission rate matters as much as volume.** Vinaphone has 17.8% of GMV but **26.4% of revenue** (4% rate); Mobifone 27.6% of GMV and 30.7% of revenue (3% rate). Revenue differences between carriers are therefore driven by **both** volume and commission rate.
* **Ticket size differs for small carriers.** Viettel, Mobifone and Vinaphone have similar AOV (≈51–53K), but Vietnamobile users top up much smaller amounts (≈35K). Gmobile is negligible (3 transactions).

### 💡 Recommendations
* Shifting volume towards higher-commission carriers (Vinaphone, Mobifone, Vietnamobile) raises revenue per transaction; this is a stronger lever than further growth on Viettel.
* Use the Viettel relationship (half of all transactions) to negotiate a better commission rate – each +0.5 pt on Viettel is worth ≈1.8M VND/year at 2020 volume.

---

## 4. Cashback Proposal (What-if)

The `Cashbacks` sheet proposes raising cashback from 1% to 2% (Viettel), 2.5% (Mobifone) and 3% (others). Net margin per transaction = commission rate − cashback rate:

| Carrier | Commission | Net margin now (1% cashback) | Net margin proposed | GMV growth needed to keep net revenue |
|---|---|---|---|---|
| Viettel | 2% | 1.0% | **0%** | impossible (no margin left) |
| Mobifone | 3% | 2.0% | 0.5% | +300% (4× GMV) |
| Vinaphone | 4% | 3.0% | 1.0% | +200% (3× GMV) |
| Vietnamobile | 4% | 3.0% | 1.0% | +200% (3× GMV) |
| Gmobile | 4% | 3.0% | 1.0% | +200% (3× GMV) |

At 2020 volume the proposal costs ≈9.4M VND (half of current commission revenue). It is not financially viable as a blanket policy; a targeted version (e.g. only on `Mua hộ` or on high-commission carriers) should be tested instead. Calculation: `mart_simulation` in notebook 04.

---

## 5. Data Limitations & Methodology Notes

* **~1 transaction per user.** Frequency, retention, churn and loyalty metrics in `mart_demographic`, `mart_churn` and `mart_cohort` are descriptive only. For example, the ≈73% "churned" users are simply users whose single observed top-up happened before October.
* **Revenue = commission revenue** (`Amount × Rate_pct / 100`), before cashback.
* **Cleaning decisions:** one non-standard amount (294,234 VND) was dropped; dates are parsed per format (`YYYY-MM-DD` and `D/M/YYYY`); typo years (`99xx`, `3020`) were corrected before de-duplicating users; 38 duplicated user IDs had conflicting demographics, so their Age/Gender/Location are uncertain; `Unknown` location is kept separate from `Other Cities`.
* **Dashboard screenshots** were taken before these fixes; KPIs such as 13,495 transactions, 13,462 active users or 694.6M GMV should read 13,494 / 13,389 / 694.3M after refreshing the Power BI file with the new marts.

---

## 🎯 Executive Summary

The platform grew steadily in 2020 (+26% monthly transactions from January to December), driven by **more transacting users**, while AOV drifted down slightly. The strongest levers in the data are:

1. **Top-up for others (`Mua hộ`)** – 17% of transactions, 38% of revenue, ~3× the ticket size.
2. **Carrier mix** – revenue depends on commission rate, so growth on Vinaphone / Mobifone is worth more than growth on Viettel.
3. **Higher denominations and older users** – the 100K–200K tiers and users aged 33+ have the highest value per transaction / per user.

The proposed cashback increase would erase most or all of MoMo's margin and should not be rolled out as designed. Questions about loyalty and churn need a complete per-user transaction history.

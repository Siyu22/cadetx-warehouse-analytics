# KPI Framework

**CadetX — Heavy Supplier, Inventory & Warehouse Analytics**  
**Week 1 deliverable | owner: Data Analysts, reviewed by Data Scientist**

The task catalogue lists ~60 candidate analyses. A team that tries all of them produces 60 half-defended charts. This framework exists to answer one question before any dashboard work starts: **which metrics can we publish without lying?**

## The publishability test

A KPI is publishable only if it passes all three:

1. **Variance** — the underlying dimension must actually differ across its members. If every SKU sells 45,000 units, a "fast movers" chart is decoration.
2. **Scale** — the number must be dimensionally believable against a known anchor (revenue ₹383 Cr/yr, 6 hubs, 30 SKUs, 500 accounts).
3. **Definition** — one field, one meaning, stated in the dictionary. Net vs gross, markup vs margin, standard vs actual cost must be fixed before, not after.

Applying that test to this dataset sorts every candidate KPI into three tiers.

---

## Tier A — Defensible. Publish these.

Computed from arithmetic that holds across tables, with variance that is real or explicitly structural.

| KPI | Definition | Source | What it answers |
|---|---|---|---|
| **Revenue (net)** | Σ `line_total`, `order_status = Delivered` | fact_sales | Base measure; ₹383 Cr/yr |
| **Revenue (gross)** | Σ `line_grand_total` | fact_sales | Cash-facing value; ₹488 Cr/yr |
| **Gross margin (standard)** | (revenue_net − qty×`unit_cost`) / revenue_net | fact_sales + products | 21.6% planning view |
| **Gross margin (actual)** | same, at PO-weighted cost | fact_sales + fact_purchases | 25.0% realised view |
| **Price variance vs standard** | (PO `unit_cost` − standard) / standard | fact_purchases | Procurement efficiency; −4.4% weighted |
| **Order fulfilment time** | `delivery_date` − `order_date` | sales_orders | Service level, days |
| **Cancellation rate** | cancelled / total orders | sales_orders | 9.8% — a live revenue leak |
| **PO on-time rate** | share of received POs with `delay_days` ≤ 0 | purchase_orders | 84.9% of received POs; the reliability base |
| **PO delay severity** | mean/median `delay_days` on late POs | purchase_orders | 4.0 days, but the tail is **capped at 7** — a generator floor, see DQ-12 |
| **Open PO commitment** | Σ net value of POs not received | purchase_orders | 2,370 POs, ₹3,460 Cr (index it, see DQ-02) |
| **AR aging** | `grand_total − paid`, bucketed by days past due | invoices + payments | ₹587 Cr; 160 invoices 90+ days |
| **Days to first payment** | first payment − invoice date | invoices | 23.6 days mean |
| **Adjustment rate** | ADJUSTMENT units / total units moved | ledger | 1.0% of movements — the only shrinkage proxy |
| **Cost per order** | branch opex (monthly) / orders per month | branches + sales_orders | Hub efficiency |
| **Capacity per employee** | sqft / `total_employees` | branches | 492–635 sqft/person |
| **Revenue per sqft** | branch revenue / capacity | branches + sales_orders | Space productivity |

**Rule for Tier A:** every number must be shown twice for margin and AR — once net, once gross — never blended.

---

## Tier B — Conditional. Publish only with the stated adjustment.

| KPI | Blocker | Adjustment that makes it valid |
|---|---|---|
| **Inventory turnover** | `current_stock` is 330× off (DQ-01) | Use **issues** as COGS proxy and opening stock as base; label as "issue-based turnover index", not days of cover |
| **Days of cover** | same | Report only as a *relative* ranking between SKUs at a fixed scale factor |
| **Inventory value / capital tied** | ₹28,129 Cr is fictional | Index to revenue, or restate at the 18× factor once the owner confirms it |
| **Stock health band** | 100% flagged over-max | Rebuild bands off `reorder_level` vs `opening_stock`, which share a scale |
| **Supplier scorecard** | late rate 14.7–15.8% for all 8; no tiers | Report **dispersion** (is any supplier different?) as the finding, not a ranking |
| **Customer concentration** | near-uniform (top 20% = 26.6%) | Use spend deciles with a stated comparison to a real-world benchmark |
| **SKU mix / ABC by revenue** | concentration is a pure price effect | Label axis as *price-weighted mix*; never call it demand concentration |

---

## Tier C — Quarantined. Do not publish as a business finding.

Each fails the variance test outright. They remain on the roadmap only as **methodology demonstrations**, framed as "our test detects the absence of signal".

| Candidate | Measured variance | Reframe as |
|---|---|---|
| Fast / slow-moving SKUs | units CV 1.8% | A null-result demo: show the dispersion test, conclude "no differentiation" |
| Dead stock identification | no age/last-movement variance per SKU | Data requirement note to the owner |
| Seasonal demand peaks | monthly revenue CV 4.6% | Seasonality test that correctly returns "none" |
| Demand forecasting accuracy | no structure to learn | Forecast-vs-naive-baseline MAPE ≈ 1.0 — prove the model is not overfitting |
| RFM segmentation | 36 orders per account, uniform recency | Segment-thinness diagnostic |
| Supplier ranking / diversification | late-rate CV 3.7%, spend CV 2.0% | Herfindahl index with an explicit "no concentration detected" |
| Stockout risk / reorder point | requires usable on-hand | Method spec + formula, applied only after DQ-01 is resolved |
| Credit-limit breach monitoring | 0 breaches in 500 accounts | Replace with invoice-based aging (Tier A) |

---

## KPI tree

```
Business objective: protect margin and free working capital
│
├── Margin
│   ├── Gross margin, standard vs actual          [A]
│   ├── Price variance vs standard cost           [A]
│   └── Category margin ladder                    [A]
│
├── Working capital
│   ├── AR outstanding + aging                    [A]
│   ├── Inventory value (indexed)                 [B]
│   └── Inventory turnover (issue-based)          [B]
│
├── Service
│   ├── Order fulfilment days                     [A]
│   ├── Cancellation rate                         [A]
│   └── PO on-time rate + delay tail              [A]
│
└── Operational efficiency
    ├── Cost per order, revenue per sqft          [A]
    ├── Adjustment / shrinkage rate               [A]
    └── Space utilisation                          [B — needs real on-hand]
```

---

## What the team commits to

1. **No dashboard before Tier C is cleared.** A dashboard of flat lines is worse than no dashboard — it invites the reviewer to conclude the analyst did not check.
2. **Every tile carries a source tag** and a net/gross label where relevant.
3. **Every KPI definition lives in `01_data_dictionary.md`**, generated from code, so a definition change shows up as a diff.
4. **Null results get published.** "We tested for seasonality and found none, here is the test" is a legitimate, reviewable deliverable and reads as competence, not failure.

> （注：部分内容由豆包 AI 生成）
# Data Quality Register

**CadetX — Heavy Supplier, Inventory & Warehouse Analytics**  
**Week 1 deliverable | evidence: `reports/integrity_checks.csv`, `reports/realism_audit.csv`, `reports/figures/`**

Scope: 12 source files, **605,141 rows**. Every defect below is reproducible from `src/data_foundation.py` and carries a measured number, not an impression.

**Headline:** referential integrity is unusually good — 19 of 21 structural checks pass, zero orphan keys, and every header total reconciles to its lines to the paisa. The problem is not broken joins. It is **scale and definition**: five fields are internally consistent but semantically wrong, and one dimension (demand) carries almost no information. Any KPI built on those five without a documented adjustment will be confidently wrong.

---

## DQ-01 · Stock balances are two orders of magnitude off their own ceilings — **Critical (blocking)**

`inventory_master.current_stock` averages **107,240 units** against `max_stock` averaging **322 units** and `opening_stock` averaging **183 units**. All 180 rows (30 SKUs × 6 hubs) exceed their configured ceiling — the worst by ~330×. At cost, the book holds **₹28,129 Cr** of inventory against **₹383 Cr** of annual net revenue. That is 73 years of stock.

The identity `opening_stock + net_flow = current_stock` **does hold** (max deviation 851 units, 0.7% of balance), so this is not a broken join — the balance is faithfully accumulating a flow that is itself wrong.

**Cause (traced to DQ-02):** receipts run ~18× ahead of issues, so the ledger accumulates instead of cycling.

**Impact:** inventory turnover, days of cover, overstock %, stockout %, stock health bands, and "capital tied up" are all unusable as computed. `stock_status_naive` is 100% "Over max" — a flag that is true everywhere carries no information.

**Action:** quarantine `current_stock` from all reporting. Report on `opening_stock` (on-scale), **issues** (`OUT` movements, on-scale), and net flow separately. Treat 18× as a documented scale factor pending confirmation with the data owner — do not silently divide by it.

---

## DQ-02 · Procurement volume is ~18× the sales volume — **Critical (root cause)**

Receipt-to-issue ratio per SKU: **17.5× to 19.2×**, CV 2.7% — a constant factor across all 30 SKUs, which means it is a generation parameter, not a business dynamic.

| Measure | Value |
|---|---|
| Units received (IN), 2019–2024 | 19.9 M |
| Units issued (OUT), 2019–2024 | 1.11 M |
| Purchase spend (net) | ₹34,662 Cr |
| Net revenue | ₹2,296 Cr |
| Spend : revenue | **15.1×** |

**Impact:** PO value, supplier spend share, and procurement-to-sales ratio cannot be reported in absolute currency. Supplier *comparisons* still work (spend is uniformly distributed), but the level is fictional. Note this also inflates open commitments: ₹3,460 Cr of open POs.

**Action:** index all procurement KPIs (share of total, relative deviation from mean) rather than reporting absolute value; state the caveat in the deck footer.

---

## DQ-03 · Demand carries almost no variance — **High (methodological, not a data error)**

Units sold per SKU over six years: **44,022 to 47,066**, CV **1.7%**. Every one of 30 SKUs moves ~45,000 units — a hydraulic pump and an O-ring alike.

Consequences, measured:
- Volume Pareto curve is a **straight line** (fig3, right panel) — no natural ABC break by volume.
- Monthly revenue CV **4.6%**; annual revenue CV **2.1%** → no seasonality, no trend.
- Supplier late-rate CV **3.7%**; supplier spend CV **2.0%** → no performance tiers.
- Customer spend CV **22.4%** (top 20% of accounts hold 26.6% of revenue, vs 60–70% in a real book); 500 accounts each place **36 orders** on average → recency and frequency are near-uniform by construction.

**Impact:** "fast/slow movers", "dead stock identification", "seasonal peak planning", "customer segmentation", and "demand forecasting accuracy" have **no learnable signal** in this dataset. A model can be fitted, but it will not beat a flat mean, and presenting one as a finding would be fabricated.

**Action:** keep these tasks on the roadmap but reframe them as **methodology demonstrations on a null-signal dataset** — the honest deliverable is "our method detects that there is no signal, here is the test that proves it." That is a stronger portfolio artefact than a chart of noise.

---

## DQ-04 · `invoice_id` is not unique — two unrelated orders share a key — **High**

196 ids appear twice (393 rows). The colliding rows have **different customers, different branches, and dates years apart** — e.g. `INV-105711` is both a Kolkata order from Nov-2021 and a Kolkata order from Dec-2024.

Knock-on effect: **417 payments worth ₹51.4 Cr** join to a key that resolves to two invoices, so they are attributed to both.

**Impact:** AR aging and settlement analysis are unreliable at the tail; any invoice-level reconciliation is unsound. Note the row *count* is right — 18,033 invoices against 18,033 delivered orders — so a naive row-count check passes and hides the defect.

**Action:** use the surrogate `invoice_key = invoice_id|so_id` (built in the pipeline). Drafted as a data-owner question: are these credit notes, or a generator collision?

---

## DQ-05 · Two irreconcilable receivable truths — **High**

| Source | Receivable |
|---|---|
| `customers.current_balance` (500 rows) | **₹12.3 Cr** |
| `invoices.grand_total − paid_amount` (18,033 rows) | **₹587 Cr** |

A 48× gap. `current_balance` is a per-account snapshot with no link to invoice history; `credit_limit` sits at 50.2% utilisation across the book with **zero of 500 accounts over limit** — a ceiling nobody ever breaches is not a control, it is a generated number.

**Impact:** "credit exposure" and "collections risk" tasks cannot be sourced from `customers`. They must be built from `invoices` + `payments`, with DQ-04 handled first.

**Action:** declare `invoices` the system of record for AR; treat `customers.current_balance` as a non-reconcilable snapshot and exclude it.

---

## DQ-06 · `margin_percentage` is markup-on-cost, not gross margin — **Medium**

For **29 of 30 SKUs** the stated `margin_percentage` equals `(price − cost) / cost`, i.e. a **markup on cost**. Gross margin on revenue for the same SKU is materially lower: P001 reads 29.2% stated vs **22.7%** on revenue. P002 is the single exception and matches neither definition (stated 37.3 vs markup 60.0 vs GM 37.5).

**Impact:** reporting "average margin" from the stated column overstates profitability by ~6 pp and makes category comparisons misleading (Lubricants 41.9% GM vs Transmission 18.0%).

**Action:** use `computed_margin_pct` (GM on revenue) everywhere. Document the switch; it is the kind of definitional slip that gets a junior analyst's work sent back.

---

## DQ-07 · Standard cost understates real landed cost — **Medium**

Weighted actual PO price sits **−4.4%** below `products.unit_cost` (per-line mean +6.1%, so the deviation is value-weighted, not uniform). Consequently:

- Gross margin at **standard cost**: **21.6%**
- Gross margin at **actual PO cost**: **25.0%**

**Impact:** the headline margin depends entirely on which cost you choose, and the 3.4 pp gap is large enough to change a pricing conclusion.

**Action:** report both, labelled. Standard-cost margin is the planning view; PO-cost margin is the realised view. Never blend them in one number.

---

## DQ-08 · `payment_status` disagrees with the payments table on 84 invoices — **Low**

35 invoices are marked `Unpaid` yet have payments against them; 49 are marked `Partially Paid` though payments cover ≥98% of value. Payment terms are spread evenly across Net 15/30/45/60 and Advance (3,493–4,485 orders each), and mean days-to-first-payment is 23.6 — plausible, but not derived from terms.

**Action:** derive settlement state from payments, not from the status flag.

---

## DQ-09 · 2,370 open POs have no receipt date — **Medium (trap)**

`received_date` is null on open POs carrying **₹3,460 Cr** net. Any `mean(delay_days)` or `is_late.mean()` computed without dropping nulls silently treats 10% of POs as on-time. `actual_lead_days` inherits the same nulls.

**Action:** lead-time metrics restricted to received POs (21,630); open commitments reported as a separate, clearly-labelled line.

---

## DQ-10 · Calendar boundaries are not aligned across tables — **Low**

| Table | Horizon |
|---|---|
| Sales / purchase **orders** | 2019-01-01 → 2024-12-31 |
| Stock **movements** | 2019-01-01 → **2025-01-28** (1,466 rows past cut-off) |
| **Invoices** | 2019-01-03 → **2025-03-20** |

**Action:** truncate all time-series at 2024-12-31 for year-over-year work; keep the tail for "latest state" only.

---

## DQ-11 · 9.8% of orders are cancelled — **Medium**

1,967 of 20,000. Cancelled lines are present in `sales_orders_lines` with full values, and the invoice table correctly excludes them (18,033 = 20,000 − 1,967).

**Impact:** any revenue figure summed from lines without a status filter is overstated by ~9.8%. This is the single easiest way to produce a wrong number in this dataset, and the most likely reviewer catch.

**Action:** `fact_sales` retains cancelled rows with `is_cancelled`; every revenue aggregation filters `order_status == 'Delivered'`.

---

## DQ-12 · The delivery-delay tail is capped at 7 days — **Medium**

Across 21,630 received POs the maximum `delay_days` is **7**. Mean delay on late POs is 4.0 days; only 4.3% are more than 5 days late. No real supply chain behaves this way — a China-to-India parts lane produces month-long tails, port strikes and partial shipments.

**Impact:** "operational risk monitoring", "expediting cost", and "safety-stock for lead-time variability" all depend on the shape of the tail. With a hard ceiling, the variability term collapses and safety stock computed from it understates risk by an order of magnitude.

**Action:** report on-time *rate* (Tier A, valid) but not lead-time variability (Tier C, capped). Flag the cap as the reason in any modelling write-up.

---

## What passed cleanly

Worth stating, because it tells the team where to spend effort:

| Check | Result |
|---|---|
| Orphan foreign keys (lines → header, → product, → customer, → supplier) | 0 |
| Header total vs sum of lines (SO and PO, 44,000 documents) | 0 mismatches |
| Duplicate `(product_id, branch_id)` in inventory | 0 |
| Negative or zero movement quantity | 0 |
| Receipt before order date | 0 of 21,630 |
| Promised lead time | min 10 days, no negatives |
| Invoice count vs delivered orders | exact (18,033) |
| `opening_stock` + net flow = `current_stock` | holds within 0.7% |

**Conclusion for the sprint:** no cleaning heroics are needed. The work is **definitional discipline** — five fields must be quarantined or redefined before a single dashboard is built, and the team should adopt the rule: *a KPI is only publishable if the column behind it has variance and a sane scale.*

> （注：部分内容由豆包 AI 生成）
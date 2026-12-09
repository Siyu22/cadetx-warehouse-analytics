# Heavy Supplier, Inventory & Warehouse Analytics

**CadetX virtual work experience · solo track · 12 weekly sprints**

**Participant:** Siyu Yang

A team-based programme, run solo, on an Indian heavy-machinery parts distributor: 6 hubs, 30 SKUs, 8 China-based suppliers, 500 B2B accounts, ₹383 Cr net revenue per year, six years of history.

**Status: Week 1 complete — data foundation and KPI framework.** No dashboards yet, by design.

---

## What Week 1 established

The dataset's *joins* are clean (19 of 21 integrity checks pass, zero orphans, every header total reconciles to its lines). Its *semantics* are not. Five fields are internally consistent and still wrong, and one dimension carries almost no variance:

| Finding | Evidence | Consequence |
|---|---|---|
| Stock balances sit ~330× above their own `max_stock` ceiling | 180/180 rows; ₹28,129 Cr at cost vs ₹383 Cr annual revenue | All inventory KPIs blocked |
| Receipts run **18×** ahead of issues | 17.5×–19.2× per SKU, CV 2.7% | Procurement value cannot be reported in absolute terms |
| Demand is flat across all 30 SKUs | 44,022–47,066 units, CV 1.7%; volume Pareto is a straight line | ~1/3 of the task catalogue has no learnable signal |
| `invoice_id` collides across unrelated orders | 196 ids / 393 rows; ₹51.4 Cr of payments ambiguous | AR analysis needs a surrogate key |
| Two receivable truths | ₹12.3 Cr (`customers`) vs ₹587 Cr (invoices) | Use invoices as system of record |
| `margin_percentage` is markup-on-cost | 29/30 SKUs; overstates margin by ~6 pp | Use gross margin on revenue |

![Receipts vs issues](reports/figures/fig1_receipt_issue_gap.png)

The procurement side is 18× the sales side in every year — a generation parameter, not a business cycle.

![Flat demand](reports/figures/fig2_flat_demand.png)

Every SKU sells ~45,000 units. The right panel of `fig3_pareto.png` is the damning version: a straight line.

Full evidence: `reports/figures/`, `reports/realism_audit.csv`, `week-01/02_data_quality_register.md`.

---

## Repository map

```
.
├── src/
│   ├── data_foundation.py      # raw 12 CSVs -> 14 clean tables + 2 integrated facts + logs
│   ├── realism_audit.py        # dispersion tests -> scorecard + 5 evidence figures
│   └── build_docs.py           # generates the data dictionary from the cleaned layer
├── data/
│   ├── raw/                    # source CSVs (untouched, read-only by convention)
│   └── clean/                  # generated — do not hand-edit
├── reports/
│   ├── cleaning_log.csv        # every cleaning rule + rows affected
│   ├── integrity_checks.csv    # 21 structural checks
│   ├── table_profile.csv       # grain, key, nulls, date range
│   ├── realism_audit.csv       # CV by dimension + verdict
│   └── figures/                # evidence PNGs
├── week-01/
│   ├── 01_data_dictionary.md   # auto-generated
│   ├── 02_data_quality_register.md
│   ├── 03_kpi_framework.md
│   ├── sprint-notes.md
│   ├── submission.md          # GitHub commands + portal text for Week 1
│   └── notebooks/01_data_foundation.ipynb
└── docs/roadmap-12-weeks.md
```

`data/raw/` holds the 12 source CSVs (~40 MB, committed so a reviewer can reproduce every number). `data/clean/` and `reports/figures/` are generated and committed only for browsing — both are reproducible from `src/`.

## Run it

```bash
pip install -r requirements.txt
python src/data_foundation.py     # ~40 s; writes data/clean + 3 reports
python src/realism_audit.py       # writes the scorecard + figures
python src/build_docs.py          # regenerates the data dictionary
```

Requires Python 3.10+, pandas, numpy, matplotlib, nbformat/nbclient for the notebook. No database, no orchestration — deliberately, so a reviewer can clone and run it.

---

## Solo operating model

Siyu Yang, working alone. The brief is built for three people (2 × Data Analyst, 1 × Data Scientist), so the role is carried by **switching hats rather than splitting tasks**. Each sprint is run as a one-person agile cycle: plan Monday, build Tuesday–Thursday, review Friday against the same Definition of Done a team would use.

| Hat | Catches | Week 1 output |
|---|---|---|
| **Analyst — analytics & BI** | profiling, cleaning, KPI definitions, dashboards | pipeline, cleaning log, KPI framework |
| **Analyst — integration** | joins, feature engineering, warehouse metrics | `fact_sales`, `fact_purchases`, derived fields |
| **Scientist — modelling** | validation, realism audit, forecast design | integrity checks, dispersion tests, dictionary |
| **Scrum Master** | planning, board, sprint notes, submission | sprint notes, GitHub link every week |

Two practical consequences of going solo:

1. **Capacity drops from ~5 tasks per sprint to ~2.** The roadmap below is cut to roughly half the catalogue — see `docs/roadmap-12-weeks.md`. Doing 30 tasks properly beats 60 started.
2. **The brief ties the certificate and reference letter to *collaborative* delivery** ("earned through collaborative delivery, not solo work"). Raise this with CadetX in Week 1, in writing, rather than discovering it in Week 12. The portfolio value does not depend on the answer — the certificate might.

---

## The honest framing for Weeks 2–12

The brief promises "insights". This dataset mostly cannot supply them — demand is uniform by construction. Three ways to respond, and only one of them survives review:

- ❌ Chart the noise and call it insight. A reviewer who plots units-per-SKU sees the flat line in ten seconds.
- ❌ Skip the analysis and only build infrastructure. Technically safe, but the portfolio shows no thinking.
- ✅ **Build the method that would find insight if insight existed, and publish the null results with the test that produced them.** "We tested seasonality across 72 months and found CV 4.6%, so we did not forecast a seasonal curve" is a senior sentence. It is also checkable.

The KPI framework codifies this into three tiers so the team cannot drift: **Tier A ships, Tier B ships with a stated adjustment, Tier C ships only as a methodology demo.** See `week-01/03_kpi_framework.md`.

---

## Open questions for the data owner

Drafted so Week 2 can lift them verbatim:

1. Is `current_stock` a cumulative ledger balance rather than an on-hand quantity, and is the ~18× receipt factor intentional?
2. Are the colliding `invoice_id` values credit notes, or a generator collision?
3. Which receivable is authoritative — `customers.current_balance` (₹12.3 Cr) or the invoice ledger (₹587 Cr)?
4. Is `margin_percentage` intended as markup on cost?

Until answered, the pipeline reports the affected measures as indexed/relative and labels them, rather than silently adjusting them.

---

## 12-week roadmap

Adapted from the brief's phasing to this dataset's actual constraints — see `docs/roadmap-12-weeks.md`.

> （注：部分内容由豆包 AI 生成）
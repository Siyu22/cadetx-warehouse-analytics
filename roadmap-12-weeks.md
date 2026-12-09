# 12-Week Roadmap

**CadetX — Heavy Supplier, Inventory & Warehouse Analytics**  
**Solo track — Siyu Yang**

The catalogue holds 60 tasks. A three-person team lands ~5 per sprint; one person lands **~2–3**. This roadmap is cut to **~25 tasks chosen for defensibility**, not coverage — and the 35 left out are named as left out, which reads as judgement rather than as an incomplete attempt at everything.

Sequencing is changed from the brief's default because Week 1 found a third of the catalogue has no learnable signal on this dataset.

Legend: **A** = publishable now · **B** = publishable with a stated adjustment · **C** = methodology demo only (see `week-01/03_kpi_framework.md`).

---

## Phase 1 · Foundation (Weeks 1–3)

**W1 — Data foundation** ✅ *complete*
Profile, clean, integrate, feature-engineer, validate, document (A1–A6), plus a realism audit and the KPI framework.
**Gate:** pipeline runs from a clean clone in one command per script.

**W2 — Product & margin**
Product performance (B1), ABC/Pareto (B7) + margin ladder at standard and actual cost.
Two views that cannot be confused: price-weighted mix (labelled as such), and margin net-of-GST.
**Gate:** every chart carries a source tag and a net/gross label.

**W3 — Inventory reality check**
Inventory turnover (B4), stock health (B5). Both **B**-tier: issue-based turnover and relative ranking only.
Escalate DQ-01 to CadetX in writing this week — the answer changes what Week 8 can model.
**Gate:** no absolute stock value appears in any deliverable.

---

## Phase 2 · Operations (Weeks 4–7)

**W4 — Warehouse flow**
Space utilisation (C1), throughput (C2).
Throughput from ledger movements, not from the broken stock level. **This is the week the ledger earns its keep** — 237k movements give real flow even though the balances don't.

**W5 — Warehouse performance**
Performance scoring (C5), bottleneck detection (C6). Score on flow and service (Tier A), not on stock.

**W6 — Supplier baseline**
Contribution (D1), reliability (D2). Report on-time rate (84.9% of received POs) and the **delay tail**, which is capped at 7 days — that cap is the finding.

**W7 — Supplier risk**
Dependency risk (D4), diversification (D6). Herfindahl index on ~12.5% equal shares; the honest result is "no concentration detected".

---

## Phase 3 · Predictive (Weeks 8–9)

**W8 — Forecasting**
Demand forecasting framework (F1) and safety stock calculation (F5).
Rolling-origin MAPE against a seasonal-naïve baseline. Expected outcome: model ≈ baseline on flat demand — publish it, with the overfitting test, as a correctly-calibrated null.

**W9 — Planning parameters & control**
Reorder point optimisation (F4), shrinkage detection via the 2,454 ADJUSTMENT rows (G2), integrity monitoring productionised as a recurring job (G4).
Formulas are defensible even when the on-hand input isn't — ship the parameterised method spec plus a sensitivity grid.

---

## Phase 4 · BI & strategy (Weeks 10–12)

**W10 — Dashboards**
Inventory health (H2), warehouse efficiency (H3), supplier performance (H4) + KPI framework consolidation (H6).
Three dashboards, not five. Tier C panels appear only with an explicit "no signal detected" annotation. Four items is realistic here because this is assembly work on an existing layer, not new analysis.

**W11 — Strategy**
Inventory optimisation (I1), warehouse improvement (I2), supplier strategy (I3), cost reduction (I5).
Each recommendation states its evidence class and what would falsify it.

**W12 — Delivery**
Portfolio polish, README rewrite, final presentation, retrospective, handover notes.

---

## Task-to-sprint map

| Catalogue task | Sprint | Tier |
|---|---|---|
| A1–A6 Profiling, Cleaning, Integration, Feature Engineering, Validation, Dictionary | 1 ✅ | A |
| B1 Product performance, B7 ABC/Pareto (+ margin ladder) | 2 | A |
| B4 Turnover, B5 Stock health | 3 | B |
| C1 Space utilisation, C2 Throughput | 4 | A / B |
| C5 Performance scoring, C6 Bottleneck | 5 | A |
| D1 Supplier contribution, D2 Reliability | 6 | B |
| D4 Dependency risk, D6 Diversification | 7 | B |
| F1 Demand forecasting, F5 Safety stock | 8 | C / B |
| F4 Reorder point, G2 Shrinkage, G4 Integrity monitoring | 9 | B / A |
| H2 Inventory, H3 Warehouse, H4 Supplier dashboards + H6 KPI framework | 10 | A |
| I1 Inventory optimisation, I2 Warehouse improvement, I3 Supplier strategy, I5 Cost reduction | 11 | A (judgement) |
| Portfolio delivery | 12 | — |

**~25 tasks + 2 self-added (realism audit, KPI framework).**

**Deliberately dropped, and named as dropped in the final write-up:** all customer analytics (E, 9 tasks — 36 orders per account and 26.6% top-20% concentration leaves nothing to segment on), B2/B3/B6/B8/B9, C3/C4/C7, D3/D5, F2/F3/F6, G1/G3, H1/H5, I4/I6. One short "what I chose not to do, and why" section reads as judgement; a half-built attempt at all 60 reads as poor planning.

---

## Three rules that decide whether this portfolio reads well

1. **Ship in the order the evidence allows.** Foundation → flowing metrics → constrained metrics → predictive → story. Reversing that order produces dashboards built on a stock figure that is 330× wrong.
2. **Name the null results.** "I tested this and there is no signal" reads better than seven charts that all trend gently upward because the generator said so.
3. **Every week ends with a GitHub link in the portal, including the weeks that went badly.** Consistency is an explicit certification criterion; one missing week is more visible than one weak week.

> （注：部分内容由豆包 AI 生成）
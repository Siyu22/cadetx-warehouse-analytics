# Sprint 01 — Notes

**CadetX | Heavy Supplier, Inventory & Warehouse Analytics**  
**Sprint window:** Week 1 · **Duration:** 1 week  
**Participant:** Siyu Yang · **Solo delivery**  
**Scrum Master:** Siyu Yang — self-facilitated  
**Ceremony:** planning (Mon) + build (Tue–Thu) + review (Fri)

> **Solo track.** The brief's team of three (2 × Data Analyst, 1 × Data Scientist) is compressed into one person rotating hats. The task table records which hat each piece of work sat under, so the split still reads like a project board — and Week 12 can evidence breadth without pretending there were colleagues.

---

## Sprint goal

> **Establish a trustworthy, documented data foundation — and decide honestly which of the 60 catalogue tasks this dataset can actually support — so that Weeks 2–12 build on evidence rather than assumptions.**

Deliberately **two** outcomes, not ten. A Week 1 that lunges for dashboards produces work that has to be thrown away in Week 4, when the data turns out to differ from the assumption.

---

## Self-facilitated planning

Run as a 45-minute solo session: read the brief, download the data, write the sprint goal, pick tasks, then fix a definition of done — before touching code.

| # | Decision | Rationale |
|---|---|---|
| 1 | **One entry point for data prep** (`src/data_foundation.py`), not twelve ad-hoc notebooks | Reproducible and reviewable; notebooks read the cleaned layer, never the raw CSVs |
| 2 | **Documentation generated from code** (`src/build_docs.py`) | The dictionary cannot drift from the data; a definition change shows up as a commit diff |
| 3 | **Add a realism audit as a formal Week 1 task** | Not in the catalogue. Added because dispersion had to be measured before any analysis question was chosen |
| 4 | **Adopt the three-tier KPI framework** | Prevents six weeks of work on flat-line charts |
| 5 | **Null results are publishable** | A defensible "no signal here" is worth more to a reviewer than seven invented insights |
| 6 | **Surrogate key for invoices** | `invoice_id` collides; the pipeline must not silently drop 393 valid rows (it nearly did — risk R1) |
| 7 | **Cap the sprint at 8 tasks and ship all of them** | Solo finishing beats solo breadth; nothing half-built gets committed |

---

## Role coverage this sprint

| Hat | Day | What it produced |
|---|---|---|
| **Data Analyst** — profiling, cleaning | 1–2 | `data_foundation.py`, `cleaning_log.csv`, 14 clean tables |
| **Data Analyst** — integration, features | 2–3 | `fact_sales` (130,402 rows), `fact_purchases` (155,495), 40+ derived fields |
| **Data Scientist** — validation, realism | 3–4 | 21 integrity checks, `realism_audit.csv`, 5 evidence figures |
| **Data Analyst** — KPI definitions | 4 | `03_kpi_framework.md`, three-tier gate |
| **Scrum Master** — planning, notes, submission | 1 + 5 | this file, `submission.md`, GitHub push |

---

## Tasks taken from the catalogue

| Catalogue task | Hat | Status | Output |
|---|---|---|---|
| A1 Data Profiling & Structure Analysis | Analyst | Done | `reports/table_profile.csv`, dictionary |
| A2 Data Cleaning & Quality Improvement | Analyst | Done | `data/clean/*` (14 tables), `reports/cleaning_log.csv` |
| A3 Data Integration & Dataset Merging | Analyst | Done | `fact_sales.csv`, `fact_purchases.csv` |
| A4 Feature Engineering for Analytics | Analyst | Done | 40+ derived fields (margin, lead time, aging, ratios) |
| A5 Data Validation & Consistency Checks | Scientist | Done | `reports/integrity_checks.csv` — 21 checks |
| A6 Data Dictionary & Documentation | Scientist | Done | `week-01/01_data_dictionary.md` (auto-generated) |
| **Added:** Data realism audit | Scientist | Done | `reports/realism_audit.csv`, 5 evidence figures |
| **Added:** KPI framework | Analyst | Done | `week-01/03_kpi_framework.md` |

**8 of 8 complete, 0 carried over.**

---

## What the data showed

1. **The joins are clean; the semantics are not.** 19 of 21 integrity checks pass, zero orphans, all 44,000 documents reconcile to the paisa. Five fields are wrong in a way no join check catches.
2. **Stock sits two orders of magnitude above its own ceiling** (107k units vs `max_stock` 322), because **receipts run 18× ahead of issues** (DQ-01, DQ-02). Every inventory KPI is blocked until this is handled.
3. **Demand is flat:** every SKU sells ~45,000 units (CV 1.7%), the volume Pareto is a straight line, no seasonality. Roughly a third of the catalogue has no learnable signal here (DQ-03).
4. **`invoice_id` is not unique** — 196 ids shared by unrelated orders, leaving ₹51.4 Cr of payments in double-jeopardy (DQ-04).
5. **Two receivable truths:** `customers.current_balance` ₹12.3 Cr vs invoice-derived ₹587 Cr (DQ-05).
6. **`margin_percentage` is markup-on-cost**, not gross margin — a ~6 pp overstatement if used naively (DQ-06).

**Consequence:** Weeks 2–3 shift from "find insights" to "build the method that would find them if the data had them". Tier A metrics get dashboards; Tier C metrics get a documented null-result methodology. This is the honest version of the brief, and the one that survives review.

---

## Definition of done (fixed before coding)

- Every script runs end-to-end from a clean clone, one command each.
- Every cleaning action appears in `cleaning_log.csv` with row counts.
- Every table has a stated grain and primary key.
- No number in a document traces back to a manual spreadsheet edit.
- A reviewer opening only `02_data_quality_register.md` can reproduce any claim from the CSVs.

---

## Risks and mitigations

| ID | Risk | Severity | Mitigation |
|---|---|---|---|
| R1 | **A key collision nearly deleted real data.** The first pass dropped 197 "duplicate" `invoice_id` rows — they were distinct orders. | High | Caught in self-review; now retains all rows and builds `invoice_key`. **Lesson: dedupe only after proving duplicates are identical, not just identically named.** |
| R2 | **No second pair of eyes.** Solo work has no reviewer to catch a definitional slip. | High | Mechanical self-review protocol (below) instead of peer review |
| R3 | Deadline pressure pushes toward charts for Tier C metrics | High | Framework committed as a rule in the repo, not a personal intention |
| R4 | Reviewer reads "no signal" as "gave up" | Medium | Every null result ships with the test that produced it and a "what would change our mind" note |
| R5 | The 18× procurement factor is a real business fact, not a defect | Medium | Written as a data-owner question, not a conclusion; both readings costed |
| R6 | **Context switching across three hats** hides design errors | Medium | Fixed day blocks (see role table); no day mixes cleaning and modelling |

### Solo-specific risks

**S1 — certification eligibility.** The brief states certificates, reference letters and recommendations are "earned through collaborative delivery, not solo work", and that "you work in a team". Delivering alone may therefore not qualify, independent of work quality. **Action: raise it with CadetX in Week 1**, in writing, and keep the reply — ask whether a solo track is admissible and whether they will record the submission as one-person work. Do not leave this to Week 12.

**S2 — capacity.** Eight Data Foundation tasks in one week is at the upper end for one person; the remaining nine sprints must average **two to three tasks**, not five. `docs/roadmap-12-weeks.md` is already cut to fit — resist adding scope mid-sprint.

---

## Self-review protocol (the substitute for peer review)

1. **Re-derive, don't re-read.** Every headline number is computed twice — once in the pipeline, once in the notebook — and the notebook is executed from scratch rather than trusted from a prior run.
2. **Read the diff, not the file.** `git diff` before every commit; anything unexplained is reverted, not excused as "probably fine".
3. **Write the objection.** For each finding, state the strongest reason it might be wrong (the register's "impact" lines do this), then check whether it survives.
4. **Stop at the gate.** No chart before the source column passes the variance / scale / definition test.

---

## Open questions for the data owner

1. Is `current_stock` a cumulative ledger balance rather than on-hand quantity — and is the ~18× receipt factor intentional?
2. Are the colliding `invoice_id` values credit notes, or a generator collision?
3. Which receivable figure is authoritative — `customers.current_balance` (₹12.3 Cr) or the invoice ledger (₹587 Cr)?
4. Is `margin_percentage` intended as markup on cost?

*(Carried into `submission.md` so the Week 2 client-facing note can lift them verbatim.)*

---

## Next sprint (02) — proposed

**Goal:** turn Tier A metrics into the first working analytical layer.

- **Inventory:** issue-based turnover + relative days-of-cover ranking (Tier B adjustments applied)
- **Product:** margin ladder at standard vs actual cost; price-weighted mix (not "demand concentration")
- **Warehouse:** revenue per sqft, cost per order, throughput from the ledger
- **Gate:** no chart ships without a source tag

**Carry-over:** none. Sprint 01 closed all committed tasks.

> （注：部分内容由豆包 AI 生成）
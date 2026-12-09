# Sprint 01 — Submission Pack

**Siyu Yang · Week 1 · Heavy Supplier, Inventory & Warehouse Analytics**  
Solo submission. Everything below is copy-paste ready.

---

## 1 · What goes where

| Where | What |
|---|---|
| CadetX portal → your project → **Submission area** | the GitHub repository URL |
| GitHub repo | all code, reports, docs and the executed notebook |
| Keep locally / do not commit | `data/clean/` (regenerated in ~40 s by `src/data_foundation.py`) |

Nothing else is required this week. No slide deck, no video — the repository is the deliverable, and the brief asks for exactly that.

---

## 2 · Create and push the repository

Repository name: **`cadetx-warehouse-analytics`** (public — a reviewer cannot read a private repo).

```bash
cd heavy-supplier-analytics
git init -b main
git add -A
git commit -m "chore: scaffold repo, requirements, gitignore"
```

Then, on github.com → New repository → name it `cadetx-warehouse-analytics` → **public** → no README/licence (the repo already has one) → Create. Copy the two commands GitHub shows, of the form:

```bash
git remote add origin https://github.com/<your-username>/cadetx-warehouse-analytics.git
git push -u origin main
```

Check before pushing:

```bash
git status --ignored | head          # data/clean/ should appear as IGNORED
du -sh .git data/raw                 # raw CSVs are ~40 MB total, fine for GitHub
```

If `git` refuses the push over size, the raw CSVs are the likely cause — each file is under 15 MB, so the per-file limit (100 MB) is not the issue, but a slow connection is. If it fails twice, drop `data/raw/` from the commit and add a line to the README explaining where the dataset is downloaded from (`https://www.cadetx.co.uk/datasets/HeavySuppliersWarehouseDatasets.zip`). The pipeline can be re-run by any reviewer in under a minute.

---

## 3 · Commit plan that shows the work

One commit per task makes individual contribution legible, which is an explicit certification criterion. If everything is already in one commit from step 2, that is acceptable for Week 1 — but from Week 2 onward build the history as you go:

| Order | Message | Maps to |
|---|---|---|
| 1 | `chore: scaffold repo, requirements, gitignore` | — |
| 2 | `data: add raw dataset (12 CSVs) + source note` | — |
| 3 | `feat(pipeline): foundation -> 14 clean tables + 2 integrated facts` | A2, A3 |
| 4 | `feat(features): 40+ derived fields across sales, purchasing, inventory` | A4 |
| 5 | `feat(quality): 21 integrity checks + cleaning log` | A5 |
| 6 | `feat(audit): realism audit + 5 evidence figures` | self-added |
| 7 | `docs: data dictionary generated from code` | A6 |
| 8 | `docs: data quality register - 12 defects` | self-added |
| 9 | `docs: KPI framework (tier A / B / C)` | self-added |
| 10 | `docs: sprint 01 notes + 12-week solo roadmap` | Scrum Master |
| 11 | `feat(notebook): week-01 walkthrough, executed` | A1 |

---

## 4 · Text to paste into the portal Submission area

> **Sprint 01 — Data Foundation. Solo submission.**
>
> Repository: `<your-repo-URL>`
>
> Eight Data Foundation tasks completed (A1–A6 plus a data realism audit and KPI framework I added), 0 carried over. The 12 source CSVs (605,141 rows) are profiled, cleaned into 14 documented tables, integrated into two fact tables, and validated with 21 automated integrity checks and a 21-rule cleaning log. The data dictionary is generated from the pipeline rather than hand-written, so it cannot drift from the data.
>
> Headline finding: the joins are clean — 19 of 21 checks pass, zero orphan keys, all 44,000 documents reconcile to the paisa — but five fields are internally consistent and still semantically wrong. Stock balances sit ~330× above their own `max_stock` ceiling because receipts run 18× ahead of issues; `invoice_id` is not unique across 196 ids; demand is flat across all 30 SKUs (CV 1.7%), which means roughly a third of the task catalogue has no learnable signal on this dataset.
>
> Because of that I built a three-tier KPI gate (publishable / publishable-with-adjustment / methodology-demo-only) before starting any dashboard, and re-cut the 12-week roadmap to ~25 tasks chosen for defensibility over coverage. Read `week-01/02_data_quality_register.md` first, then `03_kpi_framework.md`, then the executed notebook.

Keep it under ~200 words in the portal field if it has a limit; the full version lives in `week-01/sprint-notes.md`.

---

## 5 · What a reviewer should open, in order

1. `README.md` — what the project is, what Week 1 established
2. `week-01/02_data_quality_register.md` — the 12 defects with measured evidence
3. `week-01/03_kpi_framework.md` — what is publishable and why
4. `week-01/notebooks/01_data_foundation.ipynb` — the same claims, executed
5. `reports/integrity_checks.csv`, `reports/cleaning_log.csv` — the audit trail
6. `docs/roadmap-12-weeks.md` — what happens next, and what was deliberately dropped

---

## 6 · Message to CadetX about solo delivery — send this week

The brief states that certificates, reference letters and recommendations are "earned through collaborative delivery, not solo work", and that "you work in a team". Delivering alone may therefore not qualify regardless of quality, so raise it in Week 1 rather than Week 12.

> Subject: Solo delivery — Heavy Supplier & Warehouse Analytics
>
> Hello,
>
> I am registered on the Heavy Supplier, Inventory & Warehouse Analytics programme and am completing it solo (no team assigned to me). I have submitted Week 1 in full — data foundation, quality register, KPI framework and an executed notebook — and will keep the weekly cadence for all 12 sprints, with a GitHub link in the Submission area each week.
>
> Could you confirm whether solo delivery is admissible for certification and the reference letter, and whether my work can be recorded as a one-person submission? If a team is required, I would appreciate being placed in one before Week 2 so the remaining sprints line up.
>
> Thank you,
> Siyu Yang

Whatever the answer, keep doing the work — the portfolio is worth having on its own, and the reply belongs in the repo as `docs/cadetx-response.md`.

---

## 7 · Pre-submission checklist

- [ ] `python src/data_foundation.py` runs clean from a fresh clone (no pre-existing `data/clean/`)
- [ ] `python src/realism_audit.py` regenerates all five figures
- [ ] `python src/build_docs.py` regenerates the dictionary with no diff
- [ ] notebook executed top-to-bottom with no error cells
- [ ] `README.md` opens with the repo link and states it is a solo submission
- [ ] `data/clean/` confirmed ignored, not committed
- [ ] repository is **public**
- [ ] link pasted into the portal Submission area
- [ ] screenshot of the submission confirmation kept locally

> （注：部分内容由豆包 AI 生成）
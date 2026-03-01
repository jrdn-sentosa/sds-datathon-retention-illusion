# The Retention Illusion
### 🥈 2nd Place — Zerve AI Datathon (20+ Teams) · February 2026

---

## Overview

Every digital product generates massive streams of event data. But raw events don't tell us which behaviors lead to meaningful success — or why most users never come back.

This project answers a deceptively simple question posed by Zerve AI:

> **Which user behaviors and workflows are most predictive of long-term success?**

We defined success as **retention** — a user returning for a valid second session (>1 event) within 7 days of their first. Our analysis of 400K+ events across 4,774 users uncovered why **87.7% of Zerve users are never retained**, and what the 12.3% who do return have in common.

---

## The Datathon

**Host:** Zerve AI & UNC Charlotte School of Data Science
**Event:** From Events to Outcomes — SDS Datathon  
**Date:** February 21, 2026  
**Format:** One-day competition; all analysis performed inside Zerve  
**Teams:** 20+ data science student teams (undergrad & grad) 
**Result:** 🥈 2nd Place

**Judging criteria:**
- Problem framing & definition of success
- Data understanding & feature engineering
- Analytical rigor & methodology
- Insight quality & interpretation
- Communication, storytelling & practical product impact

---

## Definitions

| Term | Definition |
|---|---|
| **Event** | A single tracked action performed by a user at a specific point in time |
| **Session** | A sequence of events with no more than 30 minutes of inactivity (Google Analytics standard; applied because `prop_$session_id` resets unreliably on browser refresh) |
| **Retained** | A user who returns for a valid second session (>1 event) within 7 days of their first session |

> **Why 7 days?** Validated against the data — 91% of returning users came back within 7 days, median return gap: 8 hours. Consistent with 14- and 30-day windows.

---

## Dataset

Real application analytics exported from Zerve, containing:
- **400,000+** user activity records
- **100+** columns: event types, timestamps, device metadata, tool usage, credit consumption
- **4,774** unique users across the analysis window (Sept–Dec 2025)

All analysis was performed exclusively on **first-session behavior** to avoid data leakage — no features from session 2 or beyond were used to predict retention.

---

## Key Findings

- **87.7%** of users are never retained within 7 days
- **Engagement breadth** (`unique_event_types`) is the single strongest predictor of retention — outperforming any individual feature in both logistic regression and decision tree models
- Users who **opened a canvas** retained at 27.7% — the highest of any single action — yet only **6.2%** of users ever opened one
- **`used_agent`** is the most triggered action (45.1% of users) but retains at only 12.5%, barely above the 12.3% baseline — high usage ≠ high stickiness
- **App users** retained at 21.5% vs. 5.7% for Website users — users who land directly in the product skip marketing friction and reach core features faster

---

## Recommendations

| Lever | Finding | Action |
|---|---|---|
| **Entry point** | App users retain 3.8× better than Website users | Reduce homepage friction; route users directly into the product |
| **Onboarding** | Current checklist shows what to click, not how to use | Require hands-on canvas, code, and agent use before completion |
| **Activation** | Canvas open is the highest-retention action but fewest users reach it | Surface canvas creation earlier and more prominently in session 1 |

> Zerve does not have a retention problem — it has an **activation problem**. Most users never experience the core product. Fix that, and retention follows.

---

## Methodology

1. **Session re-engineering** — rebuilt session boundaries from raw events using a 30-minute inactivity threshold due to unreliable native session IDs
2. **Retention labeling** — defined and validated the 7-day retention window
3. **Feature engineering** — constructed activation flags (`opened_canvas`, `ran_code`, `used_agent`, `completed_onboarding`, `hit_credit_limit`) and continuous engagement features (`session_duration_minutes`, `event_count`, `unique_event_types`) from first-session behavior only
4. **Signal analysis** — unconditional retention rates per feature vs. 12.3% baseline
5. **Predictive modeling** — logistic regression and decision tree (max_depth=3) with `class_weight='balanced'` to handle class imbalance; validated on stratified 20% holdout

**Tech stack:** Python, Pandas, NumPy, SciPy, Statsmodels, Scikit-Learn, Matplotlib, Seaborn, Zerve AI

> **Note:** The Jupyter Notebook in this repository is a copy of the original analysis, which was built and run inside [Zerve](https://zerve.ai) as required by the datathon rules. The `.ipynb` file is provided here for reference and reproducibility.

---

## Team

Group 15 · Joe Conrad · Nick Daniels · Tim Goncharov · **Jordan Sentosa**

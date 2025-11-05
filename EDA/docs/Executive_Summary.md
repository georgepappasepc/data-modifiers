# Executive Summary

Evaluations are a primary bottleneck in our funnel: every failed eval is a blocked lead due to mismatched, incomplete, or overly rigid data. We analyzed **141,925,962** evaluations across six fields to identify where small, safe data changes could recover passable users at scale. Even a **1–5% recovery** implies **1.4–7 million** additional passes.

## Scale of the Problem
| Field | Evaluations | Campaigns | Share of Total Evals |
| --- | ---:| ---:| ---: |
| State | 76,538,142 | 633 | 55.5% |
| Bank ABA | 31,714,272 | 311 | 23.0% |
| Pay Frequency | 10,007,751 | 222 | 7.0% |
| Net Monthly Income | 9,659,424 | 545 | 7.0% |
| Employer Name | 9,323,099 | 197 | 6.7% |
| Credit Card Debt Amount | 4,683,274 | 26 | 3.4% |
| **Total** | **141,925,962** | — | **100%** |

## What We Found
Not all fields are created equal. *State* and *Pay Frequency* are stable but low-upside. By contrast, **Net Monthly Income**, **Employer Name**, **Bank ABA**, and **Credit Card Debt Amount** combine **volume, variability, and fixability** — the best candidates for recovery experiments.

- **Net Monthly Income**: ~70% of income fails fall within **$2K** of thresholds → high modifier potential.  
- **Employer Name**: **295K** users have both “bad” (SSI/disability) and “good” employer values → top‑50 ruleset viable.  
- **Bank ABA**: **39%** of users with multiple ABAs have both prepaid + non‑prepaid → promising but sensitive.  
- **Credit Card Debt Amount**: **4.2M** fails from **null/zero** values → low‑effort optimization already in motion.

## Key Questions Guiding Experiments
- How often do users have **multiple unique employer names** (and can that resolve “bad income source” fails)?  
- What share of users hold **both prepaid and non‑prepaid ABAs** (and can we route to the most fundable)?  
- In **income-based evals**, how many fail just **below** thresholds (and how far can we safely adjust)?  
- Where do **null or inconsistent debt fields** silently block recoverable users?

## Recommended Next Steps
1. **Prototype modifiers** for Net Income and CC Debt; **SM ruleset** for top‑50 Employer Names.  
2. **Asymmetry checks** and monitoring to prevent skewed eligibility.  
3. **Ticketing**: Track DOIS‑2183 (Pay Frequency) and DOIS‑2193 (Debt), propose Employer Name ruleset ticket.

> See `docs/Stakeholder_Summary.md` for detailed findings and risks.
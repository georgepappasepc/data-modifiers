# Stakeholder Summary — Data Modifier EDA

## Context and Objective
Evaluations are one of the biggest friction points in our ecosystem — each failed eval blocks a lead due to data mismatches. We analyzed **141M+** evaluations across six fields to find where **SM rules** or **data modifiers** can safely convert failed evaluations into recovered passes. A **1–5%** recovery implies **1.4–7M** additional passes.

## Key Findings
- **High‑opportunity fields**: Net Monthly Income, Employer Name, Credit Card Debt Amount (targeted: Bank ABA).  
- **Low‑opportunity fields**: State, Pay Frequency (stable, limited variability).

### Estimated Potential Pass Gain (order-of-magnitude)
- State: <0.5% (SM ruleset only)  
- Bank ABA: 1–2% (SM ruleset; funding sensitivity)  
- Pay Frequency: 0.5–1% (modifier for fringe cases; DOIS‑2183)  
- Net Monthly Income: 3–5% (dynamic modifier near thresholds)  
- Employer Name: 2–3% (top‑50 “bad employer” ruleset)  
- Credit Card Debt Amount: 2–3% (highest non‑null propagation; DOIS‑2193)

## Tables
### Income Distance to Threshold (diff buckets)
(Values = failed evals grouped by absolute difference to the nearest campaign threshold.)

| value to range diff | total evals | pct |
| --- | ---: | ---: |
| 0-999 | 4,630,619 | 49.67% |
| 1000-1999 | 1,958,381 | 21.01% |
| 2000-2999 | 691,338 | 7.42% |
| (blank) | 524,711 | 5.63% |
| 3000-3999 | 275,583 | 2.96% |
| 6000-6999 | 253,656 | 2.72% |
| 12000-12999 | 218,345 | 2.34% |
| 4000-4999 | 154,330 | 1.66% |
| 5000-5999 | 131,773 | 1.41% |
| 7000-7999 | 77,187 | 0.83% |
| 10000-10999 | 63,074 | 0.68% |
| 16000-16999 | 34,871 | 0.37% |
| 8000-8999 | 30,904 | 0.33% |
| 22000-22999 | 28,936 | 0.31% |
| 9000-9999 | 26,701 | 0.29% |
| 18000-18999 | 25,865 | 0.28% |
| 15000-15999 | 25,651 | 0.28% |
| 24000-24999 | 17,896 | 0.19% |
| 14000-14999 | 16,736 | 0.18% |

## Next Steps
- **Risk & Asymmetry**: Quantify potential lead skew by source/campaign post‑modifier.  
- **Controlled Rollouts**: Feature-flagged experiments with lender‑level monitoring (pass/fail deltas, fund rates).  
- **Tickets**: Advance DOIS‑2183 and DOIS‑2193; open Employer Name ruleset ticket; scope Net Income dynamic prototype.

## Source
- *Data Modifier EDA (PDF)* — include the file under `assets/` if distributing this repo externally.
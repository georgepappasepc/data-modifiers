🚀 *Data Modifier EDA: Understanding Where We’re Failing — and How to Fix It*

Evaluations are one of the biggest friction points in our ecosystem — every failed eval represents a lead blocked by mismatched or incomplete data. We dug into over *141M evaluations* across six key fields to see where we’re losing volume and where modifiers could recover passable users. Even a *1–5% improvement* could unlock *1.4–7M additional passes* across campaigns.

The writeup explores questions at the heart of our modifier strategy:
• How often do users have multiple *employer names* (and can that resolve “bad income source” fails)?
• What % of users have both *prepaid and non‑prepaid ABAs* (and can we route to the most fundable)?
• For *income*, how many fails are just below threshold (and how far can we safely adjust)?
• Where do *null or inconsistent debt fields* silently block recoverable users?

🔍 *What we found:*
Not all fields are equal — *State* and *Pay Frequency* are stable but low‑upside, while *Net Monthly Income*, *Employer Name*, *Bank ABA*, and *Credit Card Debt* have both high evaluation frequency and clear room for intervention (best mix of volume, variability, fixability).
• *Net Income:* ~70% of fails within $2K of threshold — major recovery potential.
• *Employer Name:* 295K users with both “bad” and “good” employers — ideal for a top‑50 ruleset.
• *Bank ABA:* 39% overlap prepaid/non‑prepaid — promising but sensitive.
• *CC Debt:* 4.2M fails from nulls — fast, low‑tech win in flight.

➡️ *Next:* asymmetry checks, controlled modifier tests, and SM ruleset proposals to safely convert failed leads into recovered passes.
# Benchmarks for the revenue math

These are **rough industry rules of thumb**, not laws. They vary widely by niche, price and market. Always show them as ranges, label them "benchmark", and prefer real numbers you found in research (e.g. a competitor publicly sharing their conversion rate) over these.

## Revenue math (always do this)

Show each step in the report:

1. **Paying customers needed** = monthly revenue goal ÷ monthly price per customer
   - For one-time pricing: monthly sales needed = monthly goal ÷ price
   - For annual plans: convert to monthly
2. **Account for churn** (subscriptions): to *hold* N paying customers you must replace `N × monthly churn` every month. Show both: customers needed, and new customers needed per month at steady state.
3. **Free users / trials needed** = paying customers ÷ conversion rate (use the range below)
4. **Visitors needed** = signups ÷ visitor-to-signup rate
5. **Reality check:** compare with what the founder's channel (Q10), weekly hours (Q9) and budget (Q7) can plausibly produce by their deadline (Q5).

Then state plainly: *reachable*, *stretch*, or *not reachable on this plan*, and what would have to change (price, channel, timeline, segment).

## Conversion ranges (benchmarks)

| Step | Typical range |
|---|---|
| Website visitor → free signup | 1–5% |
| Freemium user → paid | 1–5% (2–3% is common) |
| Free trial, no card required → paid | ~10–25% |
| Free trial, card required → paid | ~40–60% |
| Cold outreach (DM/email) → reply | 1–10% |
| Waitlist signup → paying at launch | often 5–20% |

## Monthly churn (benchmarks)

| Segment | Typical monthly churn |
|---|---|
| B2C subscription apps | 5–15%+ |
| Prosumer / small business SaaS | 3–7% |
| Mid-market / enterprise B2B | under 2% |
| Student / exam-prep products | very seasonal; expect heavy churn after exams |

## Market adjustments

- **India:** consumers show low willingness to pay for subscriptions; ₹99–₹499/month is a common consumer band. UPI and UPI Autopay are expected payment methods. Many global tools offer India-specific pricing; check for it. B2B buyers often prefer annual invoices and negotiate.
- **Students:** parents often pay, not the student. Seasonal demand around exams. Strong free alternatives (YouTube, ChatGPT) cap price.
- **Global B2B SaaS:** higher prices but longer sales cycles; small teams rarely close enterprise deals in year one.

Always ask the founder's market and adjust. If unsure, state the assumption.

## Timeline sanity check

Compare the founder's build estimate (Q8) with hours per week (Q9):
- Hours available until the revenue deadline = hours/week × weeks remaining.
- Subtract build time. What's left is time for distribution and selling. If it's under ~40% of the total, flag it: most solo founders under-budget distribution.
- Compare with similar products found in research (e.g. Tier C launch posts often mention build time).
- Flag hidden scope: payments, auth, mobile apps, integrations, compliance (health, finance, kids' data), content creation.

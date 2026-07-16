# Merchant Churn Risk Dashboard: v1 Spec

Author: Siddhant Charjan
Status: v1, written before the build. Changes discovered during the build will appear as v2 notes or in the transcript, not as silent edits here.

## 1. Problem framing

A CX team at a payments aggregator (context I am assuming: an Indian payments platform serving SMB merchants, since "merchants" is the operative word in the brief) needs to know, every morning, three things: which merchants are drifting toward churn, why each one is drifting, and what the single next action for each one is. The dashboard is a work queue for a human agent, not an analytics toy. Every design choice below follows from that.

## 2. Merchant record shape

Each merchant record contains:

- `id`, `name`, `category` (business vertical), `city`
- `signup_date` (tenure)
- `take_rate_bps`: our revenue is a take rate on GMV, not a SaaS fee, so revenue at stake must be derived from volume
- `weekly_gmv`: array of up to 12 trailing weekly GMV values in INR. Shorter arrays mean a newer merchant
- `last_txn_days_ago` and `last_login_days_ago`: kept separate, because API-integrated merchants transact without ever logging in
- `payment_failure_rate`: percent, trailing 30 days
- `open_tickets` and `last_csat` (1 to 5, null if the merchant has never rated support)
- `features_adopted`: count out of 6 core platform features
- `billing_status`: `current`, `overdue_15`, or `overdue_30`

## 3. Churn signals, weights, and why

Six signals, weights sum to 100. With no historical churn labels provided, a trained model would be theatre. A transparent weighted rule score is honest, and more importantly a CX agent can read the why, which is the point of the tool.

1. **Volume trend, weight 30.** Average of the last 4 weeks vs the average of the prior weeks. Volume decline is the strongest leading indicator for a payments business: the merchant is routing money elsewhere before they ever email support. A decline of 45 percent or more maps to maximum risk, because two consecutive months down by half is effectively a churn event already in motion.
2. **Inactivity, weight 20.** Days since last transaction (80 percent of the signal) blended with days since last login (20 percent). Transactions dominate because that is the business heartbeat; login recency is secondary since integrated merchants may never log in.
3. **Payment failure rate, weight 15.** Failures above 2 percent start hurting the merchant's own customers. This is the silent killer: the merchant blames us, and leaves without complaining.
4. **Support friction, weight 15.** Open tickets (60 percent) plus last CSAT (40 percent). If CSAT is null, tickets carry the full signal rather than inventing a neutral rating.
5. **Billing delinquency, weight 10.** Current is 0 risk, 15 days overdue is half risk, 30 days overdue is full risk.
6. **Feature adoption, weight 10.** Merchants using 1 of 6 features have shallow roots and switch easily.

## 4. Scoring, bands, and one override rule

Each signal normalizes to a 0 to 1 risk. Score = sum of weight times risk, giving 0 to 100.

Bands: 0 to 29 Healthy, 30 to 54 Watch, 55 to 74 At Risk, 75 to 100 Critical.

**Red flag override:** if any single signal is at 90 percent or more of its maximum and the merchant's band is below At Risk, elevate one band, once. Red flags on merchants already At Risk or Critical are shown as chips but do not move the band, so Critical stays earned by the full score. Rationale: a weighted sum can hide a five-alarm fire in one dimension behind calm readings elsewhere. Example: GMV growing but a 16 percent payment failure rate should never sit in Healthy. The override is shown explicitly in the UI so the agent knows why the band moved.

## 5. States that are not risk scores

Two populations must be excluded from the risk queue, because scoring them would be wrong, not just noisy:

- **Dormant (effectively churned):** 45 or more days since last transaction and zero GMV in the last 4 weeks. These merchants are not "at risk", they are gone. They get a separate win-back list with their historical run rate as the recovery value. The next step is a win-back offer, not a retention call.
- **Onboarding (too new to score):** fewer than 8 weeks of GMV history. A volume trend on 3 weeks of data is fiction. These get an activation checklist instead of a risk score.

Edge case handled explicitly: a merchant whose prior period GMV is zero but whose recent GMV is positive is ramping, not trending. The trend math must treat this as zero risk, not divide by zero.

## 6. Next step engine

The signal contributing the most weighted points becomes the top driver, and maps to one concrete action with real numbers in it (for example: "Check-in call today: weekly GMV down 42 percent, from 89k to 52k"). One action per merchant. An agent with a queue of 40 does not want a paragraph of options.

Driver to action mapping: volume decline maps to a proactive check-in call, inactivity to a reactivation nudge, failures to an integration support escalation, support friction to a supervisor callback within 24 hours, billing to a dunning call with a payment plan option, low adoption to a feature walkthrough booking. Dormant maps to a win-back campaign, onboarding to an activation call.

## 7. Prioritization

Queue order = risk score times monthly revenue at stake (expected monthly loss). Revenue at stake uses the better of recent or prior run rate, times 4.33 weeks, times the take rate, because a collapsing merchant's recent volume understates what we are losing. A small merchant at 90 risk can matter less than a large one at 60; the queue reflects money, not just probability.

## 8. Persistence, and the contradiction in the brief

The brief prefers GitHub Pages, which is static hosting with no backend, yet asks how merchant data persists. Resolution: the seed dataset ships as JSON embedded in the page (works on Pages and when opened as a local file, no fetch or CORS issues). Runtime state, meaning actions logged and snoozes, persists in the browser's localStorage, with a visible reset and a JSON export. Tradeoff stated openly: persistence is per browser, which is acceptable for a single-agent demo and would become an API plus database in production.

## 9. Seed data design

No dataset is provided, so the seed data is designed to prove the edge cases rather than to look pretty: a stable healthy merchant, a deep-decline critical one, a ramping merchant with zero prior volume (the divide-by-zero trap), a conflicting-signals merchant (GMV up, operations on fire), a billing-only risk, a null-CSAT merchant, an API-integrated merchant who never logs in, a dormant merchant, and a 5-week-old merchant with insufficient history. Around 15 merchants total.

## 10. Out of scope for v1

Authentication, multi-agent assignment, real ML, live data ingestion, and notification delivery. Named so it is clear they were considered and cut, not missed.

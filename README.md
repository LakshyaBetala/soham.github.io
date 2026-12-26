# Merchant Risk Console

A CX work queue that flags merchants at risk of churning, explains why each one is flagged, and recommends one concrete next step per merchant, ordered by expected monthly revenue loss.

Built as a single self-contained `index.html`: no build step, no CDN dependencies, works on GitHub Pages and when opened directly as a local file.

**On this page** · [What it does](#what-it-does) · [Persistence](#persistence) · [Files](#files) · [Run the tests](#run-the-tests) · [Swap in real data](#swap-in-real-data)

## What it does

- Scores 15 seeded merchants on six weighted signals: volume trend, inactivity, payment failures, support friction, billing delinquency, and feature adoption
- Bands: Healthy, Watch, At Risk, Critical, plus a red flag override that rescues a single severe signal from a calm average
- Separates two populations that should never sit in a risk queue: dormant merchants (45+ days quiet, they get a win-back list) and onboarding merchants (under 8 weeks of history, a trend would be fiction)
- Prioritizes by risk score times monthly revenue at stake, because a large merchant at moderate risk can matter more than a small one at high risk
- One recommended next step per merchant with real numbers in it, mapped from the top contributing signal
- Log actions, snooze merchants for 7 days, export the full state as JSON, reset the demo

## Persistence

GitHub Pages is static hosting, so there is no backend. The seed dataset ships embedded in the page. Runtime state (actions logged, snoozes) persists in the browser's localStorage, per browser by design for this demo. In production this becomes an API and a database; the tradeoff is stated in `spec-v1.md`.

## Files

- `index.html`: the entire dashboard
- `spec-v1.md`: the v1 problem framing, written before the build
- `run-tests.mjs`: extracts the scoring engine from the shipped `index.html` and asserts the edge cases (ramping merchant with zero prior volume, dormant classification, onboarding gate, override behaviour, null CSAT, no NaN anywhere)
- `run-dom-tests.mjs`: loads the page in jsdom and drives it like a user, expanding rows, logging actions, snoozing, filtering, searching, resetting, and checking an HTML injection attempt on the action log stays escaped

## Run the tests

```
node run-tests.mjs            # 17 scoring assertions, zero dependencies
npm install jsdom
node run-dom-tests.mjs        # 25 DOM interaction assertions
```

Both suites test the shipped `index.html` itself, not a copy of the logic.

## Swap in real data

Replace the `SEED` array near the top of the script in `index.html`. The record shape is documented in `spec-v1.md` section 2; every field is required except `last_csat`, which may be `null` for merchants who have never rated support. Merchants with fewer than 8 entries in `weekly_gmv` are treated as onboarding automatically.

## Deploy to GitHub Pages

1. Create a public repo, for example `merchant-risk-console`
2. Add `index.html`, `spec-v1.md`, `README.md`, `run-tests.mjs` to the repo root and push
3. Repo Settings, then Pages, then Source: Deploy from a branch, Branch: `main`, folder `/ (root)`, Save
4. The live URL appears within a minute or two at `https://<username>.github.io/merchant-risk-console/`

# Deriv Lab: Product Foundation

## Product promise
Help people understand Deriv products, learn how automated strategies work, build simple bots, and test them safely before considering real-money use.

This is an independent educational and software product. It is not a broker, does not hold customer funds, and must not imply guaranteed returns.

## Existing baseline
The current `main` branch is a static HTML prototype. Its trading prices, account balances, trade history, bot activity, and storage are simulated. It does not yet have verified Deriv OAuth, live WebSocket market data, proposal/buy execution, or persistent user accounts. Treat all existing trading displays as demonstrations until those integrations are implemented and tested.

## Product areas
1. **Bot Studio** — visual strategy builder, editable parameters, validation, save/export, and demo execution.
2. **Bot Library** — free beginner templates with transparent rules, supported markets, risk settings, limitations, and test history.
3. **Trading Academy** — structured beginner courses with short lessons, examples, quizzes, and glossary.
4. **AI Explainer** — plain-language explanations of blocks, contracts, indicators, bot decisions, and trade outcomes. It explains mechanics; it does not issue guaranteed-profit signals.
5. **Strategy Lab** — historical/paper testing, forward demo testing, performance statistics, and reproducible test settings.
6. **Partner/referral area** — only enabled after Deriv partner approval and confirmation of the applicable terms for the user's account and jurisdiction.

## First release: demo-first vertical slice
- Keep real-money execution disabled.
- Build one complete beginner workflow: learn a concept -> open a free bot template -> inspect/edit rules -> validate -> export or run on demo -> inspect results.
- Start with a small, well-documented template library rather than dozens of untested bots.
- Display a clear demo/live status everywhere.
- Require explicit user authorization before connecting a Deriv account.
- Never collect or store Deriv account passwords. Use official OAuth/authorization flows and protect tokens.
- Provide per-bot stake limits, session loss limits, max consecutive losses, trade-count limits, cooldown, disconnect handling, audit logs, and a kill switch before any future live mode is considered.

## Initial audience
- New Deriv users who need understandable explanations.
- Existing demo traders who want to understand and test simple automation.
- Intermediate users who want editable templates and transparent strategy logic.

## Monetization hypothesis
- Free: starter bots, introductory lessons, glossary, explainers, demo testing.
- Paid: advanced courses, premium bot templates, strategy customization, deeper analytics, and optional hosted convenience features.
- Partner revenue: eligible commission from bona fide referred clients' qualifying Deriv activity, subject to written partner approval, current commission rules, correct referral attribution, risk disclosures, and local law.

Do not make affiliate commission the core product promise. Product value must stand on its own.

## Product principles
- No profit guarantees, fake win rates, fabricated testimonials, or cherry-picked backtests.
- Every bot shows its exact rules and known failure modes.
- Show sample size, date range, market, contract type, stake assumptions, fees/payout assumptions, and whether results are simulated, backtested, or forward-demo tested.
- Explain that past performance does not predict future results.
- Keep beginner education neutral and risk-aware.
- Keep trading execution separate from education and bot design.

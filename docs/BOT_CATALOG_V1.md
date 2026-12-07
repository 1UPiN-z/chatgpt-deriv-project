# Bot Catalogue V1

All initial bots are educational templates. They must be editable, inspectable, and demo-only until the live-trading safety milestone is independently approved.

## 1. Trend Follow-Through (starter)
**Purpose:** Teach how a simple trend filter and confirmation rule work.

- Inputs: market, candle/tick interval, lookback, trend threshold, confirmation count, stake, max trades.
- Logic: calculate a documented trend condition; require a separate confirmation; otherwise do nothing.
- Outputs: signal explanation, skipped-trade reason, entry/exit record, and test statistics.
- Lessons: trend vs. noise, lookback windows, confirmation lag, why sideways markets cause false signals.
- Important: no claim that the trend filter predicts the next move reliably.

## 2. Volatility Observation Bot (synthetic-index learning template)
**Purpose:** Demonstrate how volatility and threshold filters affect signal frequency.

- Inputs: selected supported synthetic index, observation window, volatility threshold, cooldown, max trades.
- Logic: observe and classify market movement; optionally generate demo-only signals when configured conditions are met.
- Outputs: volatility state, threshold crossings, signal frequency, and skipped-trade explanations.
- Lessons: volatility is not direction, clustering, regime changes, and overtrading.
- Important: do not present a volatility spike as a guaranteed directional opportunity.

## 3. Digit Contract Explorer
**Purpose:** Teach digit contracts and the difference between observed frequencies and predictive evidence.

- Inputs: supported symbol, rolling sample size, digit condition, observation window.
- Logic: calculate descriptive digit frequencies and explain the selected contract condition. Demo execution only if the selected contract is supported by the verified API integration.
- Outputs: sample size, observed distribution, expected payout/break-even explanation, and uncertainty note.
- Lessons: probability, sample bias, independence, expected value, and gambler's fallacy.
- Important: historical digit frequency alone is not evidence that a digit is due or more likely next.

## Required template metadata
Each bot must publish:
- Name, version, author, and last-updated date.
- Supported Deriv market and contract types.
- Exact entry/exit rules and editable parameters.
- Risk controls and hard limits.
- Backtest/demo status and test configuration.
- Sample size and performance metrics, where available.
- Known limitations and failure scenarios.
- Export format and compatibility version.

## Acceptance criteria
- User can inspect all rules before running.
- Invalid or unsupported contract combinations are blocked.
- Demo/live mode is explicit and cannot silently switch.
- Stake, max-loss, max-trades, cooldown, and kill-switch controls are enforced by the execution layer, not just the UI.
- Every decision and execution result is logged.
- Disconnects and API errors stop new entries safely.

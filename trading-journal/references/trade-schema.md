# Trade schema and calculation conventions

## Required visible trade-log fields (in order)

Use one row per trade. Keep the visible columns in the exact order below, regardless of output format. Do not add visible fields without the user's request.

| Column | Meaning and input type |
|---|---|
| Date | Date the trade was taken; use a consistent date format. |
| Market Name | Traded instrument or market (e.g. XAUUSD, EURUSD, BTCUSD). |
| Direction | Buy or Sell; use a two-option dropdown/select. |
| Timeframe | Chart timeframe used for entry or setup, such as 1m, 5m, 15m, 30m, 1H, 4H, 1D, or a user-specified timeframe. |
| Entry Price | Numeric executed entry price. |
| Stop Loss | Numeric original planned stop price. |
| Target Price | Numeric planned target/take-profit price. |
| Exit Price | Numeric executed exit price; blank until the position is closed. |
| Position Size (Lot Size) | Positive numeric trade quantity, in the actual lot/unit convention supplied by the user. |
| Risk-to-Reward Ratio | Editable planned ratio in risk:reward notation, e.g. 1:2 or 1:3; store as text unless a numeric format is explicitly requested. Do not confuse it with realized R. |
| Profit & Loss (P&L) | Editable signed numeric realized result, in the documented reporting currency, preferably actual net P&L from the broker. Leave blank if unknown or open. |
| Learning | Free text describing what the trader learned from the trade; always the final visible column. |

When the user requests automatic calculations, use only verified instrument specifications and costs, and provide separate calculated values or an explicitly approved replacement for manual inputs. Optional supporting fields (status, trade ID, execution/close timestamps, multiplier, fee/credit, currency conversion, strategy) may be used only where necessary for requested functionality. Keep platform-required or calculation-only metadata hidden from the main view when technically possible, not as additional visible columns. If partial closes are represented, distinguish lots from positions and avoid double counting. If dates alone are available, do not infer close timestamps.

Preserve source units and precision. Do not assume lot sizes, contract multipliers, inverse/nonlinear contract behavior, pip values, FX conversion, leverage, or unrealized valuations. Prefer broker-provided realized P&L where instrument calculations cannot be verified. Record whether source P&L is gross or net so expenses are not subtracted twice. If using multiple currencies, group separately or convert using verified rates appropriate to the transaction and explain the convention; do not sum unconverted currencies.

## Derived fields

For straightforward linear instruments, using matching positive quantity, positive multiplier and compatible currency units:
- Direction sign = +1 Buy (long); -1 Sell (short).
- Gross realized P&L = sign × (exit price − entry price) × closed quantity × multiplier.
- Net realized P&L = gross − costs + credits, using the same currency and allocated costs.
- Initial planned risk = abs(entry price − original stop price) × quantity × multiplier, only when the stop is explicitly known, lies on the loss side and differs from entry. For realized lots, allocate the initial risk consistently to lot quantity. Use one documented cost treatment for risk.
- Planned reward = sign × (target − entry) × quantity × multiplier, only when the target is on the profit side.
- Planned reward/risk = planned reward / initial risk. Represent this as risk:reward = 1:(planned reward / initial risk), e.g. 1:3. Keep user-entered ratios editable by default.
- Realized R = net realized P&L / initial planned risk, with both in same currency.
- Outcome = Win (>0), Loss (<0), or Break-even (=0), based on net P&L at consistent reporting precision.
- Duration = close time − open time; exclude inconsistent or missing timestamps.

Check status if available and required inputs first. Without status, a missing Exit Price means no realized result is expected; do not classify the trade without a recorded outcome. Missing values are unknown, not zero. Zero fees may be entered explicitly or supplied by a verified source. Do not calculate realized P&L for open or cancelled trades. Keep unrealized P&L separate, if requested, using a timestamped supplied market price. For scale-ins/scale-outs, accurately allocate basis and risk or import the broker's realized P&L. Do not mix closed and open quantities in the closed-trade calculation.

## Summary definitions

Calculate metrics using valid closed trades, excluding examples and cancelled/open rows. State the selected filters and denominator.
- Closed trades = count of valid closed trades.
- Wins/losses/break-evens = counts by outcome.
- Win rate = wins / classified closed trades (including break-evens); explicitly label if using a different denominator.
- Net P&L = sum of valid net realized P&L.
- Profit factor = sum of positive net P&L / absolute sum of negative net P&L. If no losing trades, show N/A or no losses, not zero.
- Average win and average loss = respective signed means.
- Expectancy = mean net realized P&L per valid closed trade.
- Average R = mean of trades with valid R.
- Cumulative realized P&L = running sum sorted by verified close timestamp with stable trade ID tie-breaker where available. If only trade dates are known, label the chronology by recorded trade date, not close date.
- Equity curve and drawdown: use a supplied starting balance and dated cash flows if claiming account equity; distinguish realized equity from mark-to-market equity. Track high-water mark and peak-to-trough drawdown. Do not call a cumulative P&L curve account equity if balances/cash flows are unknown. Percentage drawdown is blank where high-water mark is absent or nonpositive.
- Optional views: daily/weekly/monthly P&L, strategy and symbol breakdown, rule adherence, review notes. Group closed results by close date, open activity by open date, and indicate timezone.

Return N/A or blank on zero denominators and show meaningful metric coverage when source data is incomplete. Do not hide invalid values under a blanket error handler without a data-quality indicator.

## Check cases (fictional)

Same currency, multiplier 1:
- Long 10 at 100, exit 110, costs 2, original stop 95, target 115: gross 100, net 98, initial risk 50, planned reward/risk 3, realized R 1.96.
- Short 5 at 100, exit 108, costs 1, original stop 104: gross −40, net −41, risk 20, realized R −2.05.
- Long 1 at 100, exit 101, costs 1: net 0, break-even; unknown stop => R blank.
- An open trade with no exit price contributes no realized P&L or win-rate count.
- A closed row missing costs and without supplied net P&L is incomplete, not automatically a valid zero-cost trade.

For the first three closed cases: net P&L 57, classified closed trades 3, win rate 1/3, profit factor 98/41, expectancy 19, average R −0.045. Use these to check formulas or equivalent platform calculations; exclude examples from real performance totals.

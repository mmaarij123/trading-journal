# Excel and Notion implementation

Use these instructions with whatever file or workspace tools the agent has permission to use. They specify the expected operations and results, not tool names or a particular AI provider. Inspect real capabilities and the existing destination before writing. When unable to access or update a destination, provide a copy-ready row and say that it remains unsaved.

## Excel

Use a Trades sheet containing an expandable table with the exact 12 visible headers in the order specified by SKILL.md. Add a Dashboard, Settings/Lists, imported raw-trades sheet, or review sheet only when requested or necessary.

- Freeze headers, enable filters, use sensible column widths, accessible number/date formats, and distinct styles for editable inputs and formulas. Use dropdown validation for Direction (Buy/Sell) and common Timeframe values; allow user-defined timeframes. Use text formatting for editable Risk-to-Reward Ratio (e.g. 1:2) so Excel does not parse it as a time. Use signed currency/number formatting for P&L and wrap text for Learning. Format positive/negative results without relying on color alone.
- Keep manual P&L and risk-to-reward inputs editable unless automatic calculation is requested. If calculations or summaries are requested, use an auto-expanding design, checks for incomplete/inconsistent data and explicit denominator checks. Avoid formulas tied to the sample row count or broken links to external workbooks.
- If requested, dashboard: headline closed-trade count, net P&L, win rate, profit factor, and average R when supported; include a chronological cumulative realized P&L chart and useful period/setup breakdowns if meaningful. Use editable charts and source ranges. Show a helpful empty state.
- Follow the actual spreadsheet tooling requirements at execution time. Recalculate and inspect the saved workbook where supported, including empty and sample cases, validate the chart ranges and formula references, and reopen the final file to verify it is usable. Disclose if formula evaluation is unavailable.

## Notion

Create a Trading Journal database under the chosen parent, or reuse an existing Trading Journal database instead of nesting duplicate pages. Locate an existing journal before creating or duplicating it. Configure the main table to show the same 12 visible columns in the requested order. Use a Date property for Date where possible, select properties for Direction and Timeframe, number properties for prices, lot size and P&L, and text properties for the editable Risk-to-Reward Ratio and Learning. Account for Notion's mandatory title property: if it must remain first, use it as the visible Date label with a consistent ISO date value and a companion typed date property hidden from the main view where supported, or use a true Date property first if possible. Use title and other metadata only as required and disclose if the platform cannot establish the exact visible order.

- Add views such as All Trades, Open Trades, Closed Trades, and Monthly Review only if requested and supported. Group/filter by status, close date, or strategy. Add compact dashboard summaries and review prompts without overloading the database.
- Formula expressions must guard missing inputs and zero denominators and be verified against actual Notion behavior and the available property names. Use supported database aggregates for sums/counts/means, and relations/rollups or supported summary mechanisms only if configured correctly for cross-trade metrics. A row-level formula alone cannot calculate account-wide cumulative P&L or drawdown.
- Check the authorized integration or API client's actual create/update capabilities. If views, charts, relations, rollups, or formulas are unavailable, create only supported elements and supply precise instructions for the remaining configuration; never present static numbers as live aggregates.
- If importing data, preserve unique IDs, map explicit properties, keep dates and currencies consistent, prevent duplicate records, and verify a representative set of entries plus totals against the source.

For either platform, do not modify or delete an existing user's trades without the requested scope. A polished blank journal is a valid output; actual trading records and performance cannot be invented.

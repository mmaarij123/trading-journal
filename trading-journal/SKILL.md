---
name: trading-journal
description: Create and update trading journals in Excel (.xlsx) or Notion. Guide the user through recording a trade with one question at a time, preferring native interactive popup questions when supported, find an existing journal, and append a completed entry or create a new journal if none exists. Also use for blank trading journal templates, importing trade records, or reviewing historical trading performance.
---

# Trading Journal

## 1. Choose the format and locate the journal

Use this workflow in any AI assistant or agent that can follow written instructions. A skill tag, attached instruction file, pasted instructions, or a normal request such as "Record a trade in my trading journal" can activate it. Do not depend on a particular AI provider, a proprietary skill registry, a specific connector name, or a fixed tool API.

Detect available capabilities in the current environment before acting. Use authorized Notion integrations, official APIs, or permitted browser automation for Notion; use authorized file storage, spreadsheet applications, spreadsheet libraries, or file tools for Excel. Follow the actual environment's tool instructions and permission boundaries. Do not assume that any agent has Notion access, file-writing access, persistent memory, or a particular installed skill. If the required tools or permissions are absent, continue the interview when useful, prepare a copy-ready record, and clearly state that it has not been saved. Never claim a write or search that did not occur.

When invoked to journal a trade (including invocation with no additional instructions), start an interactive trade-entry interview.

### Preferred question interface

- Prefer the host agent's native interactive question, popup, dialog, or user-input tool whenever available and appropriate. Discover it from the tools actually exposed by that host rather than relying on any particular tool name. Use the same mechanism for format choice, journal selection, clarifications, and trade questions.
- Present **one question in each popup**, wait until the user actually submits an answer, and then ask the next unanswered question. Do not open several popups at once, auto-submit preselected choices, or treat a shown default as an answer. Include the field name and, for trade fields, a concise progress label such as "Question 3/12 — Direction".
- Choose input control by field:
  - Format: single choice, Notion or Excel.
  - Date: date picker when available; otherwise accept a typed date.
  - Market Name: free text (optionally offer known recent markets but always allow a custom value).
  - Direction: single choice, Buy or Sell.
  - Timeframe: single choice from common values such as 1m, 5m, 15m, 30m, 1H, 4H, 1D, with a way to enter a custom timeframe.
  - Entry Price, Stop Loss, Target Price, Exit Price, Position Size, P&L: numeric input if supported, otherwise free text. Preserve decimal precision, signed P&L, and user-supplied currency; do not force a positive result.
  - Risk-to-Reward Ratio: editable text such as 1:2 (not a time value).
  - Learning: free-text or multiline input.
- Allow the user to type a custom answer wherever the field permits one, correct prior answers, or explicitly skip unknown/not-applicable fields. If the popup only supports choices, use it for choices and switch to chat or an available free-text entry mechanism for other fields.
- If native popups are unavailable, disabled, or fail, continue with one concise question at a time in ordinary chat. Respect a user's preference for chat. Never fabricate a popup tool, use a fake inert control, or interrupt the interview simply because the popup feature is unavailable.

- First ask exactly one question: "Would you like to record your trading journal in Notion or Excel?" If the user already explicitly chose a format, use that format without asking again. Do not create both unless requested.
- After the choice, **check for an existing journal before collecting the trade details**. For Notion, search the user's accessible workspace using authorized Notion tools for Trading Journal or an equivalent trade database, and inspect its properties and existing entries. For Excel, check current attachments, the explicitly provided location, and accessible file storage for the relevant existing workbook. Inspect the latest workbook using the spreadsheet tooling available in the host environment.
- Reuse the matching journal. If multiple plausible journals exist, ask the user which one to use; if no journal exists, plan a new one in the chosen format. If access is unavailable or the search is inconclusive, do not claim that no journal exists: explain the blocker and ask for the journal link/file or the necessary access.
- Do not create a duplicate journal or reset previous trades. Preserve its existing entries and useful formulas/views. If a new Notion page needs a parent location, ask for it if not already known.
- If the user explicitly requests only a blank template, an import of supplied trade records, or a performance review, follow that request instead of forcing a new-trade interview.
- Use the journal for recording and analyzing historical trades, not recommending entries, exits, leverage, or individualized trading decisions.

## 2. Collect the trade, one question at a time

For a new trade entry, ask the following questions in order, **one question per interaction**, using the preferred popup interface above when supported. Wait for the user's answer before asking the next one. Do not present the full questionnaire, a bulk form, multiple questions in one message, or create a partially completed entry during the interview. Use the user's preferred language; for Roman Urdu, ask naturally in Roman Urdu.

1. Date — "On which date did you take the trade?"
2. Market Name — "Which market or instrument did you trade?"
3. Direction — "Was it a Buy or a Sell?"
4. Timeframe — "Which chart timeframe did you trade on, e.g. 5m or 15m?"
5. Entry Price — "What was your entry price?"
6. Stop Loss — "What was your stop-loss price?"
7. Target Price — "What was your target price?"
8. Exit Price — "At what price did you exit the trade?"
9. Position Size (Lot Size) — "What was your position size or lot size?"
10. Risk-to-Reward Ratio — "What was your planned risk-to-reward ratio, e.g. 1:2?"
11. Profit & Loss (P&L) — "How much profit or loss did you make?"
12. Learning — "What did you learn from this trade?"

Maintain a portable session state consisting of the selected format, verified destination or new-journal plan, ordered draft answers, and the next unanswered field. Keep state in the conversation or another user-authorized session mechanism supported by the host. Resume at the next unanswered question in subsequent turns. If an agent loses the session context, request the missing information or the existing draft; never pretend to remember values. Respect answers the user already provided, including multiple answers volunteered in one reply; do not ask again unless unclear. Validate answers as collected, clarify ambiguous dates or amounts in a separate single question, and resolve relative dates using the user's current timezone. Accept an explicit skip, unknown, or not applicable and leave the field blank. For an open trade, leave Exit Price and realized P&L blank. Do not invent, infer, or calculate missing trade values without the user's request and sufficient inputs.

After all 12 fields have been answered or explicitly skipped, use the chosen destination and write the completed record if authorized tools are available. Append one new entry to the existing journal, or create the journal and insert its first entry if none was found. Only edit a prior row if the user requests a correction; if the same trade appears to have been recorded already, clarify whether to append or correct before writing. Verify the saved row against the answers, verify prior entries remain intact, and return the updated Excel file or verified Notion journal link with a brief confirmation. If the user wants to record another trade, repeat the interview for the new entry, retaining the previously selected destination unless they change it. Do not report the trade as recorded until the write is verified.

## 3. Design the journal

Use [references/trade-schema.md](references/trade-schema.md) for field types, calculation rules, and test cases.

Make the default visible trade log in Excel and Notion contain exactly these columns, in this order:

1. Date
2. Market Name
3. Direction
4. Timeframe
5. Entry Price
6. Stop Loss
7. Target Price
8. Exit Price
9. Position Size (Lot Size)
10. Risk-to-Reward Ratio
11. Profit & Loss (P&L)
12. Learning

Use Buy or Sell for Direction and chart timeframes such as 5m and 15m. Allow the user to enter the planned risk-to-reward ratio (e.g. 1:2) and the actual P&L. Keep Learning last as a free-text reflection on what was learned from the trade. Do not add extra visible columns, dashboards, or other features unless requested; if platform-required metadata or calculation helpers are necessary, keep them out of the main visible log when possible and disclose limitations. Respect any later changes the user explicitly requests. Leave missing information blank and never invent actual trades or results.

## 4. Create or update the chosen format

- **Excel:** Use the available spreadsheet application, file API, or compatible workbook library. Follow any applicable spreadsheet-specific instructions supplied by the host and [references/formats.md](references/formats.md) for workbook structure and calculation checks. If file creation or editing is supported, deliver a usable .xlsx rather than just a chat table. Save it using the authorized storage mechanism and provide its actual path or download link.
- **Notion:** Use any available authorized Notion integration, API client, or supported workspace automation to locate or create a database in the chosen location and append or edit its rows. Follow [references/formats.md](references/formats.md) for properties, views, and formula limits. Verify the actual page, schema, row, and any configured calculations. If any required capability is unavailable, explain that limitation and give a practical manual alternative.
- **Both:** Use the same column order, trade IDs where needed, currency convention, field mapping, and metric definitions; reconcile totals between formats. Do not imply automatic synchronization unless it is actually configured and tested.
- **No write capability:** Retain the user's answers and provide a copy-ready table or properly quoted CSV with the exact 12 fields and one completed trade. State explicitly that no Notion page or Excel file was created or updated. If the agent later gains access or the user supplies the workbook or journal URL, locate the matching journal and complete the requested write; do not duplicate the draft.
- **Transfer to another agent:** The core instructions in this file are sufficient to conduct the interview, locate or plan the destination, and preserve the schema. The two relative Markdown references provide implementation details. No account ID, tool name, API key, or provider-specific feature is required by the core workflow. Optional host UI configuration is not part of the workflow and may be ignored by other agents.

## 5. Validate before delivery

When implementing automatic calculations, check representative long, short, fee-bearing, break-even, missing-data, and open-trade cases against the reference calculations. Retain the user-confirmed risk-to-reward and P&L rather than silently replacing them; flag any clear discrepancy with a derived value. Verify the exact visible headers and order, Buy/Sell choices, date and timeframe fields, editable risk-to-reward and P&L values, and Learning as the last column. Check any implemented formulas, filters, IDs, chart ranges, and empty-state behavior. When importing, reconcile trade counts and net realized P&L with the source. Explain any unsupported calculations or missing data and provide the exact Excel file or verified Notion page link. Do not report speculative or unverified performance as fact.

# Plan 2: Pocket Ledger execution plan

Status: draft for grilling. PRD: `docs/PRDs.md`, PRD 2. Depends on Plan 0.
Target: two weekends (about 20 working hours).

## Outcome

A `pocket-ledger/` CLI that reads rules, budgets and bank transactions on stdin and
prints a monthly report: spend per category, top 5 merchants, budget overruns,
uncategorized rows, and malformed rows with reasons. Ends with a verdict on
whether Zed is pleasant for everyday code.

## Decision needed before Phase B: which CSV parser

The PRD planned to reuse the parallel scan from corpus #11. The Zed repo now has
`zed/lib/formats/csv_tsv.zed` (RFC 4180, quoted fields). Plan: try the library first,
because using a library is part of "everyday code". If it cannot be imported by a
user program at the pin, fall back to adapting #11, and log it in `FRICTION.md`.

## Phases

### Phase A: Input format and oracle (2 hours)
- Freeze the stdin format: `[rules]`, `[budgets]`, `[transactions]` sections.
  Budgets line: `<category> <amount>` per month. Amounts in pence as integers.
- Write `oracle.py` first, fully, against the PRD. It is the reference for Phase G.
- Write `gen/synth.py`: synthetic year of transactions with edge cases mixed in.

### Phase B: First row (2 hours)
`one-row`: rule `contains "TESCO" -> groceries`, row `2026-01-05,TESCO,-12.34`,
expected one January groceries line. Hand-written `.out`.

### Phase C: CSV edge cases (3 hours)
Separate cases: quoted comma, doubled quote, empty field, CRLF line endings,
trailing newline missing.

### Phase D: Errors as data (3 hours)
- `bad-amount`: reported with line number and `#badAmount`; other rows still counted.
- `bad-date`: `#badDate`. `wrong-field-count`: `#badRow`.
- Report section order and wording frozen here, since every later `.out` depends on it.

### Phase E: Rules (2 hours)
`no-match` goes to `uncategorized`. `two-matches` takes the first rule.
`case-insensitive`: lowercase both sides as corpus #1 does.

### Phase F: Report sections (4 hours)
- Monthly spend per category (`group` + `sum`).
- Budget overruns: join spend with budgets (corpus #23 pattern).
- Top 5 merchants per month (corpus #22), with a tie case. Tie rule: amount desc,
  then merchant name asc. Merchant = description, trimmed and uppercased.
- Second date format `DD/MM/YYYY`.

### Phase G: Scale (2 hours)
- `synthetic-year`: `.out` from the oracle. Must match exactly.
- Real data: run against Jon's real exports in a git-ignored `private/` folder,
  diff Zed vs oracle locally. Never committed.
- Measurement: 1 million synthetic rows, Zed vs Python, and line counts of both.

### Phase H: Verdict (1 hour)
README: line-count ratio, friction count and worst entries, the 1M-row timing,
and a yes/no against each PRD success metric.

## Definition of done
- All cases green in CI. Real-data diff empty locally. Verdict committed.

## Risks
- Real bank CSVs have a header row and extra columns. The CSV headers of Jon's bank
  are still unknown. A tiny `awk`/Python pre-converter maps them to `date,description,amount`,
  kept outside the Zed program.
- Refunds and positive amounts: the PRD says "spend". Plan treats spend as the sum of
  negative amounts, and ignores positive ones in spend totals but lists them.

## Open questions for grilling
- Which bank(s), and what do their CSV headers look like? (Still unknown.)
- Are refunds netted against spend in the same category, or ignored?
- Does "top merchant" mean by total spend or by number of transactions?
- Is the stdin-only design acceptable, or is reading files by path a requirement
  for this to count as a "proper project"?
- Is 2x the Python line count the right bar if Zed lacks a date library?

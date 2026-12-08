# Plan 3: Logtide execution plan

Status: draft for grilling. PRD: `docs/PRDs.md`, PRD 3. Depends on Plan 0.
Target: two to three weekends (about 25 working hours).

## Outcome

A `logtide/` CLI that reads timestamped access-log or sensor lines, prints per-window
stats and `ALERT` lines, and runs unchanged over a file and over `tail -f`. Ends with a
verdict on the streaming and incremental claims.

## Gate before any feature work: is stdin a stream?

The whole project depends on one unknown: whether `m.stdin` is consumed as a stream
with windows emitted as their frontier closes, or read fully before anything runs.
Corpus #18 uses a declared socket port, not stdin.

**Phase 0 (3 hours, time-boxed):** read `crates/zed-driver` and corpus #17/#18, then
write a 10-line Zed program that prints one line per input line. Pipe slowly into it
with a feeder script. Outcome decides the plan:
- Streams: continue with the full plan.
- Does not stream: build file mode only (windows via `t div width`), record the gap
  as the headline finding, and drop Phase F's streaming test. Do not wait on upstream.

## Phases

### Phase A: Starting point (1 hour)
Copy corpus #17 and #18 cases in; green in CI at the pin.

### Phase B: Windows (3 hours)
`one-window`, `two-windows`, `gap-window` (empty window does not print, as in #17).
Mode chosen by the first word of input: `log` or `sensor`. Default width 60 s.
Window boundaries: `[k*width, (k+1)*width)` in epoch seconds.

### Phase C: Malformed lines (2 hours)
`malformed`: counted in its window as `bad=N`, program continues. A malformed line
with no parseable timestamp is counted in the most recent window.

### Phase D: Log stats and alerts (5 hours)
- Count, 4xx, 5xx, p50 and max latency, top 3 paths (tie: count desc, path asc).
- p50 definition fixed here: lower median (element `(n-1) div 2` of sorted latencies).
  Cases for odd and even n.
- `alert-at-threshold` and `alert-below-threshold`: 5xx rate compared in integers
  (`100 * c5xx >= threshold_pct * count`), no floats.

### Phase E: Sensor mode (3 hours)
Count, min, max, integer mean per sensor per window. Allowed range as a refinement
type such as `int[-40..=85]`. Out-of-range reading produces an `ALERT`.

### Phase F: Streaming order (4 hours, skipped if Phase 0 failed)
- `feeder/feed.py`: writes window 1 lines, waits until window 1's output line appears
  (with a timeout), then writes window 2. Test passes on order, not time.
- Measurement: 30-minute live run with a synthetic generator; log close-to-print
  delay per window and RSS every 10 s with `ps`. Stays out of CI.
- Note: a window can only close when a later event arrives. With no events the last
  window never prints. This is expected; the README must say so.

### Phase G (stretch): Incremental recompute (4 hours)
Config section at the top of input; change one threshold using the `loop`/`patch`
pattern from corpus #15. Check earlier window lines are identical and only alert lines change.
Proving that only the alert step re-ran needs runtime evidence (trace or timing); find
out if `zedc replay` gives it.

### Phase H: Verdict (1 hour)
README: file vs pipe results, latency and RSS charts or tables, friction count, and a
yes/no against each PRD success metric.

## Definition of done
- All file-mode cases green in CI. Streaming order test green locally (or documented as
  impossible at the pin). Verdict committed.

## Open questions for grilling
- If stdin does not stream, is Logtide still worth building, or does it become a port
  experiment like #18 instead?
- How should the last window be flushed at end of input in file mode? (Plan: flush it.)
- Is the incremental stretch goal provable without runtime tracing? If not, cut it.
- Should the nginx-to-simple-format converter be in scope, or are synthetic logs enough?

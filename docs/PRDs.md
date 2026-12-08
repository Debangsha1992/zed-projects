# Three personal projects to test Zed

These are three small, self-contained projects for trying out the Zed dataflow language (github.com/zedlanguage/zed). Each one tests a different headline claim of the language. Each is sized for one to three weekends, and each is a plain stdin-to-stdout command-line program, because that is the only I/O style the repo's working example programs (its "corpus") use today.

The ideas are based on the repo at commit `fc1833e` (6 Dec 2026). The plan file reports all 31 corpus programs passing. Each project starts from the nearest corpus program, so there is always a known-working example to copy.

## At a glance

| # | Project | Zed claim it tests | Closest corpus example | Effort |
|---|---|---|---|---|
| 1 | **Lifegrid**: Game of Life and heat-diffusion benchmark | Automatic multicore parallelism, with no threads or locks | `26-heat-stencil`, `06-matrix-multiply` | 1 weekend |
| 2 | **Pocket Ledger**: bank-CSV categorizer and monthly report | Grouping and joins over plain data, errors as data, and how it feels to write | `11-csv-split`, `02-histogram`, `23-join-zoo`, `19-bank-ledger` | 2 weekends |
| 3 | **Logtide**: windowed log and sensor monitor | One program that runs over a file (batch) or a live stream, plus incremental recompute | `17-sensor-pipeline`, `18-socket-wordfreq`, `15-spreadsheet` | 2 to 3 weekends |

**Suggested order:** 1, then 2, then 3. Lifegrid is the cheapest way to find out whether the parallelism claim holds on your own machine. Pocket Ledger tells you whether you would enjoy writing everyday code in Zed. Logtide uses the newest and least settled parts of the language, so it goes last.

## Shared setup (all three projects)

- **Machine:** Linux x86_64 or aarch64. The repo's CI only runs on Linux, and the maintainer has said the test crate does not build on other systems yet. On a Mac or Windows machine, use a Linux VM or WSL2 with at least 4 cores so parallel speedups can show.
- **Toolchain:** the Rust nightly that `rust-toolchain.toml` pins (`nightly-2026-11-18`). Build with `cargo build --release -p zedc`, and run programs with `zedc run file.zed < input`.
- **Pin the compiler:** record the Zed commit SHA in each project's README, and only update it on purpose. The repo changes hundreds of times a week and was completely rewritten on 29 Nov, so an unpinned build will break under you.
- **Oracle:** write a short Python reference version of every program. A test script runs both on the same input and compares the outputs. This is how you separate "my Zed code is wrong" from "the compiler is wrong".
- **Editor:** there is no syntax highlighting or LSP yet. Pick a plain text mode, and keep the corpus examples open in another pane as your syntax reference.
- **Journal:** keep a `FRICTION.md` in each project listing every compiler error you could not understand, every crash, and every time you had to read the spec to get unstuck. Across the three projects, this journal is the real answer to "is Zed viable?".

## How to test each project (test-first)

Build every project red to green, one behaviour at a time. Write one failing test case, write just enough Zed to pass it, then pick the next case based on what you learned. Don't write a whole test suite before any code.

**Seams (where the tests go). Confirm these before starting:**

- **Primary seam, for all three projects: the whole program.** A test case is a pair of files, `cases/<name>.in` and `cases/<name>.out`. The test runs `zedc run main.zed < cases/<name>.in` and compares the result with the `.out` file. This is how the repo tests its own example programs, so it is the interface least likely to change under you.
- **Leak check:** also run the same cases through `zedc test`, which the spec says fails on any memory leak. Use this only if it accepts plain programs on your pinned commit.
- **No tests on individual functions for now.** None of the repo's example programs show a syntax for in-language unit tests, and the language changes fast. Tests against internal functions would break on every refactor or compiler update without catching real bugs.

**Where expected outputs come from:**

- **Small cases:** write the `.out` file by hand from an example you work out yourself. For instance, a Game of Life glider moves one cell diagonally every 4 steps, and for a CSV row you can list its fields yourself. These cases define what correct behaviour is.
- **Large and random cases:** generate the `.out` file with the Python version. It is an independent implementation, so it is a fair check. But you write both versions, so if you misread the spec, the same mistake can appear in both. The hand-written cases guard against that.
- **Never** create an expected output by running the Zed program and saving what it printed. A test made that way cannot fail.

**Benchmarks are not tests.** Timing, speedup, line counts and the friction journal measure viability. Keep them in a separate script, so a slow run never shows up as a failed test.

---

## PRD 1: Lifegrid, a parallel grid simulator and benchmark

### Problem

Zed says it runs code across multiple cores automatically, with no threads, locks, or async code, and its plan file reports near-linear 1 to 8 core speedups. Only the project's own tests back that up. A small grid simulation is the simplest independent check you can run yourself.

### Goal

Build a command-line tool that runs Conway's Game of Life and 2D heat diffusion on an N×N grid for T steps. Measure wall-clock time at 1, 2, 4, and 8 cores, and compare it against a hand-written Rust + Rayon version.

### Non-goals

- Graphics or animation (ASCII output of the final frame is enough).
- GPU execution (planned in Zed but not usable yet).
- Arbitrary rules or file formats beyond the two listed below.

### User stories

- As Jon, I can pipe in a grid and a step count and get the final grid back, so I can check correctness against Python.
- As Jon, I can run the same program with different core counts and get a timing table, so I can see whether Zed's parallelism is real.
- As Jon, I can compare the result against a Rust + Rayon baseline, so I know whether Zed's speed is competitive or only scales well from a slow start.

### Functional requirements

1. **Input:** first line `life` or `heat`, second line the step count T, then N lines of the grid (`.`/`#` for Life, space-separated integers for heat).
2. **Life:** standard B3/S23 rules on a fixed-boundary grid (cells outside the grid count as dead).
3. **Heat:** integer-only update, `u[t][i][j] = u[t-1][i][j] + (sum of 4 neighbours - 4*u[t-1][i][j]) div 8`, with fixed boundary cells. This extends corpus #26 from one dimension to two. Integer maths keeps outputs bit-exact across core counts.
4. **Output:** the final grid in the input format, followed by a one-line checksum.
5. Write the core as an indexed family, `g[t in 0..=T][i in 0..<n][j in 0..<n] = ...`, exactly the pattern in corpus #26, and do not hand-write any parallelism.
6. **Bench script:** grids of 256², 1024², and 2048² for 100 steps. Use whatever mechanism the runtime gives to limit worker count; the plan file's tests use 1, 2, 4, and 8 workers, so find the flag or environment variable in `crates/zed-rt` first. Report the median of 5 runs.

### Zed features exercised

Indexed families over time and space, the compiler's wavefront and stencil tiling (reported done in ring R4), integer domains, and ahead-of-time builds with `zedc build`.

### Success metrics

- Output matches Python bit for bit at every core count. A single mismatch is a compiler bug worth reporting.
- Speedup at 8 cores compared with 1 core is written down. Above 4x at 1024² supports the claim, and below 2x undercuts it.
- Single-core time is within 3x of the Rust + Rayon baseline.
- The stripped binary from `zedc build` is under 1 MB, as the plan file claims.

### Milestones

Each slice is one red-to-green test case, in this order.

1. **Setup (one evening):** build `zedc`. The first passing test is corpus #26, copied as `cases/heat1d.in` and `.out`.
2. **Slice, 2D heat:** start with a 3×3 grid for 1 step, with the expected output worked out by hand. Next, a 5×5 grid with fixed edges. Then a random 64² grid checked against Python.
3. **Slice, Game of Life:** start with a blinker, which flips back and forth every step (write the expected output by hand). Next, a glider after 4 steps, which should be the same shape moved one cell diagonally. Then a random 64² grid checked against Python.
4. **Slice, same answer on every core count:** run every case at 1, 2, 4 and 8 workers. All of them must match the same `.out` file. This is the test that catches a parallel plan that gives wrong results.
5. **Measure:** write the benchmark script and the Rust + Rayon baseline, kept separate from the tests, and record the results in the README.

### Risks and fallbacks

- **Life's `if alive and neighbours in {2,3}` logic does not fit the integer-stencil pattern.** Fallback: encode cells as 0 and 1 and compute the rule arithmetically.
- **No way to set the worker count.** Fallback: use `taskset` to restrict the process to 1, 2, 4, or 8 cores.
- **The compiler crashes on 2D families.** Write a minimal reproduction and file an issue; the maintainer fixed the one bug report so far within a day.

---

## PRD 2: Pocket Ledger, a bank-CSV categorizer and monthly report

### Problem

Exported bank statements are messy CSV files with quoted fields, odd date formats, and merchant names that need sorting into categories. This is real everyday code that you would otherwise write in Python, so it is a fair test of whether Zed is pleasant for ordinary work, not just for benchmarks.

### Goal

Build a command-line tool that reads one or more bank CSV exports plus a small rules file, assigns each transaction a category, and prints a monthly report with spend per category, top merchants, and budget overruns.

### Non-goals

- Connecting to banks or any network access.
- Multiple currencies.
- A user interface. A text report is enough.
- Storing data between runs (Zed's persistent stores are still being built).

### User stories

- As Jon, I can feed in last year's bank CSVs and get a month-by-month spend table by category.
- As Jon, I can write rules like `contains "TESCO" -> groceries` in a plain text file and rerun to recategorize.
- As Jon, I see a list of uncategorized transactions so I can add rules for them.
- As Jon, I see malformed rows reported with their line numbers, instead of the program crashing or silently dropping them.
- As Jon, I can set a monthly budget per category and see which months went over.

### Functional requirements

1. **Input on stdin:** a `[rules]` section, a `[budgets]` section, then a `[transactions]` section with CSV rows `date,description,amount`. Using one stream on stdin avoids depending on file APIs that the corpus does not show yet.
2. **CSV parsing** handles quoted fields with commas and doubled quotes, reusing the parallel scan approach from corpus #11.
3. **Amounts** are parsed into integer pence or cents, so no floating point is needed. Dates in `YYYY-MM-DD` and `DD/MM/YYYY` are accepted.
4. **Rules:** `contains "<text>" -> <category>`, matched case-insensitively. The first matching rule wins. A transaction that matches nothing goes to `uncategorized`.
5. **Report sections:** monthly spend per category, top 5 merchants per month (corpus #22 top-k), budget overruns (a join of spend against budgets, like corpus #23), uncategorized transactions, and malformed rows with the reason for each.
6. Errors are handled as values. Each parse step returns a value or a tag such as `#badAmount` or `#badDate`, and the report collects those tags instead of stopping. This is Zed's "failure-as-data" model.

### Zed features exercised

The parallel scan for CSV, `group` and `count`/`sum`, top-k, joins, union-typed errors, refinement types (for example a month as `int[1..=12]`), and string handling.

### Success metrics

- Output matches the Python oracle on a full year of real exports (kept private, out of any repo) and on a synthetic file with edge cases.
- The Zed version is no more than about 2x the lines of the Python version.
- Every entry in `FRICTION.md` is resolved or understood within 30 minutes. If you spend more than an hour stuck on one error message several times, that is an important finding.
- Processing 1 million synthetic rows finishes faster than the Python oracle.

### Milestones

Each slice is one red-to-green test case, in this order. Write the expected outputs by hand until step 7.

1. **Slice, one plain row:** the rule `TESCO -> groceries` plus the row `2026-01-05,TESCO,-12.34` produces one line for January groceries.
2. **Slice, CSV edge cases:** a quoted field containing a comma, then a doubled quote, then an empty field. Make each one its own case.
3. **Slice, malformed row:** a row with a bad amount shows up in the error report with its line number, and the other rows are still processed.
4. **Slice, rules:** a row that matches no rule goes to `uncategorized`. When two rules match, the first one wins.
5. **Slice, budgets and merchants:** a budget overrun for one category in one month. Then the top 5 merchants, including a tie.
6. **Slice, second date format:** accept `DD/MM/YYYY`.
7. **Check at scale:** compare a year of synthetic data against Python. Then time 1 million rows, which is a measurement, not a test.

### Risks and fallbacks

- **Date parsing is awkward without library support.** The prelude is only about 2,300 lines and the separate standard library repo is empty. Fallback: accept only `YYYY-MM-DD` and pre-convert other formats with `sed`.
- **Case-insensitive `contains` is missing.** Fallback: lowercase both sides with `.lower`, as corpus #1 does.
- **Privacy:** never commit real bank data. Keep it in a git-ignored folder.

---

## PRD 3: Logtide, a windowed log and sensor monitor

### Problem

Zed claims a single program can run over a finished file and over a live stream without changes, with the compiler turning the batch plan into a streaming one and emitting each time window as soon as it is complete. It also claims incremental recompute, where changing one input only redoes the affected work. Both are unusual and are best tested with a realistic monitoring tool.

### Goal

Build a command-line monitor that reads timestamped events (web server access logs, or home sensor readings) and prints per-window statistics and alerts. The same source code should work on a log file and on a live `tail -f` pipe.

### Non-goals

- Dashboards or charts.
- Long-term storage.
- Distributed or multi-machine running.
- Sliding windows. Tumbling (back-to-back, non-overlapping) windows are enough.

### User stories

- As Jon, I can run `zedc run logtide.zed < access.log` and get per-minute request counts, error rates, and the slowest paths.
- As Jon, I can run `tail -f access.log | zedc run logtide.zed` and see each minute's line appear soon after that minute ends, not when I press Ctrl-C.
- As Jon, I get an `ALERT` line when a window's 5xx error rate is over a threshold, or when a sensor reading is outside its allowed range.
- As Jon, malformed lines are counted per window, not fatal.

### Functional requirements

1. **Input formats:** a simplified access-log line `epoch_seconds method path status latency_ms`, and a sensor line `epoch_seconds sensor value` (the same as corpus #17). The first word of the input picks the mode. A small `awk` script converts real nginx logs into the simple format.
2. **Windows:** tumbling windows of a configurable width (default 60 s), using the `.window(width:, time:)` call from corpus #17 and #18.
3. **Per window (logs):** request count, 4xx and 5xx counts, p50 and max latency, and the top 3 paths by count.
4. **Per window (sensors):** count, min, max, and mean (as an integer) per sensor, plus a range check in which each sensor's allowed range is a refinement type such as `int[-40..=85]`.
5. **Alerts:** a line starting `ALERT` when a threshold is crossed.
6. **Streaming:** in pipe mode, each window's line appears within one window width after the window closes.
7. **Stretch goal, incremental:** a config section at the top of the input (thresholds, width). Use the `loop`/`patch` pattern from corpus #15 to show that changing one threshold only re-runs the alert step. This tests the incremental engine.

### Zed features exercised

Streams and windows, frontier-based emission, grouping inside windows, refinement types for valid ranges, errors as data for malformed lines, and (stretch) incremental recompute.

### Success metrics

- File mode output matches the Python oracle exactly.
- In pipe mode, measured delay from window close to printed line stays under one window width across a 30-minute live run. Script this with timestamps.
- Memory stays flat over a 30-minute stream. Zed claims reference counting with no garbage-collector pauses, so watch RSS with `ps`.
- One source file runs in both modes with no changes.

### Milestones

Each slice is one red-to-green test case, in this order.

1. **Setup:** check that corpus #17 and #18 pass on your pinned commit, and copy them in as the first test cases.
2. **Slice, windows:** one window with one request produces one line (write the expected output by hand). Then two windows. Then an empty window between two busy ones, which should not appear in the output, matching corpus #17.
3. **Slice, malformed line:** it is counted in its window and does not stop the program.
4. **Slice, 5xx alert:** the alert fires at the threshold and does not fire just below it. Make these two cases.
5. **Slice, statistics:** p50 latency and the top 3 paths, with both an odd and an even number of requests.
6. **Slice, sensor mode:** a reading outside its allowed range triggers an alert.
7. **Slice, streaming order:** a small feeder script writes window 1's lines, waits, and checks that window 1's output appears before it sends window 2. The test checks the order of output, not how many seconds it took, so it won't fail at random. After that, run the 30-minute latency and memory check as a measurement.
8. **Stretch slice, incremental:** change one threshold. The output for earlier windows stays the same, and only the alert lines change.

### Risks and fallbacks

- **The corpus header for #17 says `.window`'s real signature was still to be written.** Its form may change. Check that corpus #17 and #18 pass on your pinned commit before starting, and fall back to grouping by `t div width` (file mode only) if streaming is not wired to stdin.
- **Live stdin may only act as a stream when declared as a stream port** (as `sock` is in corpus #18). Find out early how the test harness feeds ports, under `crates/zed-driver`.
- **Percentiles need sorting.** If sorting a window's values is awkward, report max and mean only.

---

## What to do with the results

After each project, write a short "verdict" paragraph in its README: what worked, what broke, how long the friction journal is, and the benchmark numbers. Three verdicts together will tell you far more about Zed than its own status files do. The earlier research found that those status files disagree with each other. If you hit a real compiler bug with a small reproduction, filing it as a GitHub issue is the most useful contribution an outside user can make right now.

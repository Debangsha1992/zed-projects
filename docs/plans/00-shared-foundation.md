# Plan 0: Shared foundation for all three Zed projects

Status: draft for grilling. Source PRDs: `docs/PRDs.md`.
Must be finished before Plan 1, 2 or 3 starts. Target: one evening.

## Why a shared foundation

All three projects need the same things: a pinned `zedc`, a test runner that
compares `.in`/`.out` files, a Python oracle per program, a friction journal,
and CI. Building these once keeps each project plan about Zed, not plumbing.

## Facts checked against the Zed repo (8 Dec 2026, commit `6bf7cda`)

These changed or were confirmed since the PRDs were written at `fc1833e`:

- Toolchain is still `nightly-2026-11-18`. The toolchain file says the workspace
  uses no nightly-only features and builds on any Edition 2024 toolchain.
- `zedc` subcommands: `check`, `run`, `build`, `test`, `fmt`, `replay`, `pin`, `info`.
  `check` supports `--format json`, which the test runner can use for error output.
- The corpus is still 31 programs in `zed/corpus/`, with a Rust reference oracle
  in `zed/corpus/ref/`.
- There is now a TextMate grammar in `editors/textmate/`. The PRDs said there was
  no syntax highlighting. This changes the editor setup step.
- There is a CSV/TSV library at `zed/lib/formats/csv_tsv.zed` (RFC 4180, quoted
  fields). This affects Pocket Ledger's parser decision.
- No worker-count flag or environment variable was found in `zed-rt`, `zedc` or
  `zed-driver`. Lifegrid must plan on `taskset` from the start.

## Repo layout (this repo, `zed-projects`)

```
zed-projects/
  ZED_PIN                 # one line: the Zed commit SHA all projects build against
  tools/
    build-zedc.sh         # clones zed at $ZED_PIN, builds zedc --release, caches binary
    run-cases.sh          # runs every cases/*.in through zedc, diffs with .out
    run-oracle.sh         # same cases through the Python oracle (sanity check)
  lifegrid/       { main.zed, oracle.py, cases/, bench/, FRICTION.md, README.md }
  pocket-ledger/  { main.zed, oracle.py, cases/, gen/, FRICTION.md, README.md }
  logtide/        { main.zed, oracle.py, cases/, feeder/, FRICTION.md, README.md }
  .github/workflows/ci.yml
```

## Tasks

1. **Pin the compiler.** Write `ZED_PIN` with the SHA chosen on day one. Upgrading
   it is its own commit with a note in each `FRICTION.md` about what broke.
2. **`tools/build-zedc.sh`.** Shallow-fetch zed at `ZED_PIN`, `cargo build --release -p zedc`,
   copy the binary to `.zedc/<sha>/zedc`. Skip the build if that binary exists.
3. **Prove the pin works.** Run corpus #26, #11, #17 and #18 through the pinned
   `zedc` and diff with their `.out` files. If any fail, pick another pin.
4. **`tools/run-cases.sh <project>`.** For each `cases/*.in`: run `zedc run main.zed`,
   diff with `.out`, print PASS/FAIL, exit non-zero on any failure. Supports
   `--only <name>` for re-running one case. Optional `--workers-list 1,2,4,8`
   wraps each run in `taskset` (used by Lifegrid).
5. **Leak check (optional).** Try `zedc test` on one plain program at the pin. If it
   accepts it, add a `--leaks` mode to the runner. If not, note it and drop it.
6. **CI.** GitHub Actions on `ubuntu-latest`: cache `.zedc/<sha>` keyed on
   `ZED_PIN`, build zedc on cache miss, run `run-cases.sh` for every project.
   Benchmarks never run in CI.
7. **Editor.** Install the TextMate grammar from `editors/textmate/` in your editor.
8. **Friction journal template.** Each `FRICTION.md` entry: date, what I was trying
   to do, the exact error, time lost, how it was resolved (or not), compiler bug y/n.

## Definition of done

- `ZED_PIN` committed, the four corpus programs pass at that pin, locally and in CI.
- `run-cases.sh` fails CI when a single `.out` differs.
- CI turns green on an empty project with one copied corpus case.

## Open questions for grilling

- Where does development actually happen: in the cloud (as decided on 6 Dec) or
  on Jon's machine? Lifegrid's benchmarks need a known core count; CI runners do not give one.
- How long can CI take? A cold `zedc` build may take many minutes. Is the cache enough?
- When is it allowed to bump `ZED_PIN`, and who decides a regression is a Zed bug?

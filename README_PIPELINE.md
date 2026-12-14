# daily_pipeline.py — Daily GeM Pipeline

Runs the whole daily job with one command, remembers which steps are finished,
and continues where it stopped. Run all commands from the project folder (the
folder that holds `daily_pipeline.py`).

Flowchart of every step: [PIPELINE_FLOWCHART.md](PIPELINE_FLOWCHART.md).

## Run commands

| Command | What it does |
|---|---|
| `python daily_pipeline.py` | Normal run. On **Sunday** the daily step reads the whole ongoing list (takes longer) |
| `python daily_pipeline.py --no-full` | Never reads the whole list, also not on Sunday |
| `python daily_pipeline.py --full` | Reads the whole ongoing list today, on any day |
| `python daily_pipeline.py --dry-run` | Shows the three steps without running them |

## What runs when you start it

Each of the commands above (except `--dry-run`) runs these **three steps in order**.
A step starts only after the one before it has finished.

| Step | Command it runs | What it does | Usual time |
|---|---|---|---|
| 1/3 | `python -m gem_bids daily` | Updates the bid list (details below) | 2–5 hours |
| 2/3 | `python -m gem_bids docs` | Downloads and parses the PDFs of the new bids (EMD, turnover, quantity, …) | 30–60 min |
| 3/3 | `python -m gem_bids export --format structured` | Writes the full structured export | 5–10 min |

### Inside step 1 (`daily`)

| Part | What it does |
|---|---|
| 1. Cancelled | Finds cancelled bids and marks them `cancelled` |
| 2. New | Reads the ongoing list, newest first, and adds bids not yet in the database. Stops at the day of the last run |
| 3. Closed + extended (yesterday) | Bids that ended yesterday: if in GeM's ended list, marks them `closed`. Searches the rest by bid number: if the end date moved later, marks them `extended` and saves the new date |
| 4. Export | Writes the day's files to `data/exports/daily_<date>/` |

On **Sunday** with plain `python daily_pipeline.py`, or any day with `--full`, part 2
reads the **whole ongoing list** instead of only the new bids. That catches anything
the week's runs missed, but takes several hours longer.

### What you see in the terminal

```
===== PIPELINE 1/3 | python -m gem_bids daily
===== STEP 1/4 CANCELLED ...
===== STEP 2/4 NEW ...
===== STEP 3/4 CLOSED + EXTENDED (yesterday) ...
===== STEP 4/4 EXPORT ...
===== PIPELINE 2/3 | python -m gem_bids docs
===== PIPELINE 3/3 | python -m gem_bids export --format structured
Pipeline success | structured export: data/exports/structured_<date>_<time>
```

The last line can also say `partial` (fine, the next run fixes it) or show a failed step.

## If a run stops

| Command | When to use it |
|---|---|
| `python daily_pipeline.py` | Run stopped today: the **same command again** continues where it stopped (add `--no-full` if you started with it) |
| `python daily_pipeline.py --resume-date 2026-12-13` | Run started before midnight and you restart after midnight |
| `python daily_pipeline.py --rerun` | Today's run already finished and you want to run it again from the start |

Finished steps are skipped. The daily step also continues from its own saved progress.

## Automatic restart

If a step **fails** (for example GeM is down), the pipeline waits **1 hour** and
continues by itself, at most **5 tries** in total. It does **not** restart after a
`partial` result or after Ctrl+C.

| Command | What it does |
|---|---|
| `python daily_pipeline.py --no-auto-retry` | Does not restart by itself after a failure |
| `python daily_pipeline.py --retry-wait-min 30` | Waits 30 minutes (default 60) before restarting |
| `python daily_pipeline.py --max-attempts 10` | Allows up to 10 tries (default 5) |

Options can be combined, for example `python daily_pipeline.py --no-full --retry-wait-min 30`.
`--full` and `--no-full` cannot be used together; neither can `--resume-date` and `--rerun`.

## Weekly commands (not in the pipeline)

| Command | What it does |
|---|---|
| `python -m gem_bids corrigenda` | Checks amendments (EMD, turnover, quantity, specs, new documents) |
| `python -m gem_bids docs` | Downloads the amendment PDFs. Run it right after `corrigenda` |
| `python daily_pipeline.py --full` | Reads the whole list as a weekly backup |

## Check results

| Command | What it shows |
|---|---|
| `python -m gem_bids stats` | Counts and recent runs |
| `cat data/exports/daily_<date>/summary.json` | Daily step report: success / partial, counts, alerts |
| `cat data/logs/daily_pipeline_<date>.json` | Which pipeline steps finished |
| `tail -n 50 data/logs/gem_bids.log` | Last 50 log lines |

Final file of open bids: `data/exports/daily_<date>/active_bids.csv` and `.jsonl`.

| Result | Meaning | What to do |
|---|---|---|
| `success` | Everything done | Nothing |
| `partial` | Small part missed (often 1–2 bids) | Nothing. The next run fixes it |
| `failed` | A step failed | It restarts by itself after 1 hour. Or run the same command again |

## Important

| Rule | Why |
|---|---|
| Keep `data/bids.db` and never delete it | It holds all the data and tells the pipeline what is already collected |
| Run only one pipeline at a time | A second one stops with "Another daily pipeline is already running" |
| Don't run `python -m gem_bids daily` by hand on the same day | The pipeline doesn't know about it and would run the daily step again |
| `GeM dropped the connection ... retrying` is normal | Every request is retried automatically |
| Delete old `data/exports/structured_*` folders | Each one is a few GB; nothing is deleted automatically |

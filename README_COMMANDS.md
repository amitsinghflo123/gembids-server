# GeM Bid Scraper — Terminal Commands

Every command you need to set up, run, check and maintain the scraper.
Run all commands from the project folder (the folder that holds `daily_pipeline.py`).

Commands are shown for a **Linux server**. Where Windows is different, it is shown too.

---

## 1. First-time setup

### Linux server
```bash
git clone <repo-url>
cd <repo-folder>

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
pip install -r requirements-dev.txt     # only needed to run the tests

cp .env.example .env                    # then edit .env and fill in the values
```

### Windows (PowerShell)
```powershell
git clone <repo-url>
cd <repo-folder>

python -m venv .venv
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
pip install -r requirements-dev.txt

copy .env.example .env
```

### Check that everything works (no internet needed)
```bash
pytest -q
```
All tests should pass.

---

## 2. Continue from existing data (do not start from zero)

If you received a `bids.db` file, put it here before the first run:
```
<repo-folder>/
└── data/
    └── bids.db
```

The scraper reads `bids.db` to see which bids are already collected, when the
last run was, and which PDFs are already downloaded. It then collects **only new
changes**.

- First run **within 7 days** of the copy: run the normal daily command (section 3).
- First run **more than 7 days** after the copy: run once with `--full`:
  ```bash
  python daily_pipeline.py --full
  ```

### Make a safe copy of the database (to send it to someone)
Make sure no run is going, then:
```bash
mkdir -p send_to_manager/data
python -c "import sqlite3; s=sqlite3.connect('data/bids.db'); d=sqlite3.connect('send_to_manager/data/bids.db'); s.backup(d); d.close(); s.close(); print('done')"
```
Do not copy `data/bids.db` with a normal file copy while a run is going: the copy can be broken.

---

## 3. Daily use (the one command)

```bash
python daily_pipeline.py --no-full
```

This runs three steps, one after another:

| Step | Command it runs | What it does |
|---|---|---|
| 1/3 | `python -m gem_bids daily` | Cancelled, new, closed and extended bids |
| 2/3 | `python -m gem_bids docs` | Downloads and parses PDFs of new bids |
| 3/3 | `python -m gem_bids export --format structured` | Full structured export |

Usual time: about 3–7 hours. It depends on how many connections GeM drops.

### `daily_pipeline.py` options

| Command | What it does |
|---|---|
| `python daily_pipeline.py` | Normal run. On **Sunday** it reads the whole ongoing list (longer) |
| `python daily_pipeline.py --no-full` | Never reads the whole list, also not on Sunday |
| `python daily_pipeline.py --full` | Reads the whole ongoing list today, on any day |
| `python daily_pipeline.py --dry-run` | Shows the steps without running anything |
| `python daily_pipeline.py --resume-date 2026-12-13` | Continues a stopped pipeline from that date (after midnight) |
| `python daily_pipeline.py --rerun` | Runs today's pipeline again from the start |
| `python daily_pipeline.py --no-auto-retry` | Does not wait and restart by itself after a failure |
| `python daily_pipeline.py --retry-wait-min 30` | Waits 30 minutes (instead of 60) before an automatic restart |
| `python daily_pipeline.py --max-attempts 10` | Tries up to 10 times (instead of 5) |

**Automatic restart:** if the pipeline **fails**, it waits 1 hour and continues by
itself, up to 5 tries. It does **not** restart after a `partial` result or after Ctrl+C.

**Resume:** if a run stops (Ctrl+C, power cut, GeM down), run the **same command
again**. Finished steps are skipped.

---

## 4. Weekly commands

Amendments (changed EMD, turnover, quantity, specs, new documents) are **not**
in the daily pipeline. Run them once a week:
```bash
python -m gem_bids corrigenda
python -m gem_bids docs
```

Once a week, also read the whole list as a backup (or let the plain
`python daily_pipeline.py` do it on Sunday):
```bash
python daily_pipeline.py --full
```

---

## 5. All `gem_bids` commands

Format: `python -m gem_bids <command> [options]`

### `daily` — nightly update
```bash
python -m gem_bids daily              # normal (whole list on Sunday)
python -m gem_bids daily --no-full    # never read the whole list
python -m gem_bids daily --full       # read the whole list today
python -m gem_bids daily --fresh      # ignore today's saved progress, start today's run again
```
Output: `data/exports/daily_<date>/`

| File | What it holds |
|---|---|
| `active_bids.csv` / `active_bids.jsonl` | **Final file**: open bids (status active, end date in the future) |
| `new_bids.csv` | Bids added in this run |
| `extended_bids.csv` | Old end date → new end date |
| `cancelled_bids.csv` | Bids cancelled in this run |
| `closed_bids.json` | Bids closed in this run (JSON array, one bid per line) |
| `summary.json` | Run report: success / partial / failed, counts, alerts |

### `docs` — PDFs
```bash
python -m gem_bids docs               # download + parse PDFs that are missing or changed
python -m gem_bids docs --limit 100   # at most 100 PDFs (test run)
```

### `corrigenda` — amendments
```bash
python -m gem_bids corrigenda
python -m gem_bids corrigenda --limit 500
```

### `export` — export files
```bash
python -m gem_bids export                         # JSONL, open bids
python -m gem_bids export --format csv            # CSV, open bids
python -m gem_bids export --format structured     # full structured export (folder)
python -m gem_bids export --all                   # include closed / cancelled bids
```

### `list` and `run` — full collection (normally not needed)
Use these only to build the database from zero.
```bash
python -m gem_bids list                    # read the whole ongoing list
python -m gem_bids list --days 30          # only bids ending in the next 30 days
python -m gem_bids list --max-pages 5      # test run: stop after 5 pages
python -m gem_bids list --fresh            # ignore saved listing progress

python -m gem_bids run                     # list, then docs (first full build: ~22–27 hours)
python -m gem_bids run --doc-limit 1000    # at most 1000 PDFs in the docs part
```
Do not use `run` every night: `daily` is the nightly command.

### Other commands
```bash
python -m gem_bids attachments             # download linked buyer files (ATC, spec, BOQ)
python -m gem_bids attachments --limit 200
python -m gem_bids reparse                 # re-parse PDFs after a parser change
python -m gem_bids reparse --all           # re-parse every PDF
python -m gem_bids stats                   # counts and recent runs
python -m gem_bids columns                 # list the data columns
python -m gem_bids labels                  # which PDF labels map to a column
python -m gem_bids coverage                # how much PDF text reached the export
python -m gem_bids --help                  # help for all commands
python -m gem_bids daily --help            # help for one command
```

---

## 6. Schedule the nightly run (cron, Linux)

Edit the schedule:
```bash
crontab -e
```

Add this line to run every night at 1:00 AM **if the server clock is IST**:
```
0 1 * * * cd /path/to/repo && .venv/bin/python daily_pipeline.py --no-full >> data/logs/cron.log 2>&1
```

If the server clock is **UTC**, 1:00 AM IST is 19:30 UTC:
```
30 19 * * * cd /path/to/repo && .venv/bin/python daily_pipeline.py --no-full >> data/logs/cron.log 2>&1
```

Check the server timezone:
```bash
timedatectl
```

Optional weekly amendments, Sunday 10:00 AM IST:
```
0 10 * * 0 cd /path/to/repo && .venv/bin/python -m gem_bids corrigenda && .venv/bin/python -m gem_bids docs >> data/logs/cron.log 2>&1
```

Only one pipeline can run at a time. A second one exits with
"Another daily pipeline is already running".

---

## 7. Check the results

```bash
python -m gem_bids stats                                  # counts and recent runs
cat data/exports/daily_<date>/summary.json                # last daily report
tail -n 50 data/logs/gem_bids.log                         # last 50 log lines
tail -f data/logs/gem_bids.log                            # follow the log live
grep -v "dropped the connection" data/logs/gem_bids.log | tail -n 30   # log without drop warnings
cat data/logs/daily_pipeline_<date>.json                  # pipeline step report
```

Windows:
```powershell
Get-Content data\exports\daily_<date>\summary.json
Get-Content data\logs\gem_bids.log -Tail 50
Get-Content data\logs\gem_bids.log -Wait -Tail 20
```

### What the last line means

| Result | Meaning | What to do |
|---|---|---|
| `success` | Everything done | Nothing |
| `partial` | Data is fine, a small part was missed (often 1–2 bids) | Nothing. The next run fixes it |
| `failed` | The run stopped | The pipeline restarts by itself after 1 hour. Or run the same command again |

---

## 8. When something goes wrong

| You see | Meaning | What to do |
|---|---|---|
| `GeM dropped the connection ... retrying` | GeM's server closed the connection. Normal | Nothing. Each request is retried up to 15 times |
| `giving up on ... after 15 dropped connections` | One page failed 15 times | Nothing. It is read again at the end |
| `HTTP 502 / 503 / 429` or `Read timed out` | GeM is slow | Nothing. It retries and slows down |
| `GeM seems down` | 10 requests failed in a row; the run stops and saves progress | Wait 10–15 minutes, run the same command again |
| `Another daily pipeline is already running` | A pipeline is already running | Wait for it to finish |
| `No pipeline checkpoint for <date>` | Wrong `--resume-date` | Check the date, or run without `--resume-date` |

---

## 9. Disk space

`bids.db` and the PDFs only grow; nothing is deleted automatically. Each
`structured_*` export folder is a few GB and a new one is made every night.

Check space:
```bash
df -h .
du -sh data/bids.db data/pdfs data/exports
```

Delete old exports (keep the newest 2 structured folders and the newest 30 daily folders):
```bash
ls -dt data/exports/structured_* | tail -n +3 | xargs -r rm -rf
ls -dt data/exports/daily_2*     | tail -n +31 | xargs -r rm -rf
```

**Never delete `data/bids.db`.** It holds all the data and the scraper's memory.

---

## 10. Settings (`.env`)

Copy `.env.example` to `.env` and edit it. Main settings:

| Setting | What it does |
|---|---|
| `GEM_DATA_DIR` | Folder for the database, PDFs, logs and exports (default `data`) |
| `GEM_REQUEST_DELAY` | Seconds between requests |
| `GEM_WORKERS` | Parallel downloads for PDFs |
| `GEM_USER_AGENT` | Name (and optional contact) sent to GeM |
| `GEM_CANCEL_LOOKBACK_DAYS` | Days back to look for bids cancelled after their end date |
| `GEM_DAILY_MAX_SEARCHES` | Most bids searched one by one per daily run |
| `GEM_CORRIGENDUM_DAILY_BUDGET` | Extra open bids checked per `corrigenda` run |

`.env` is never committed to git.

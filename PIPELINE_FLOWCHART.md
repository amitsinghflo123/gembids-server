# Flowchart: what happens when you run `python daily_pipeline.py`

GitHub draws these charts automatically. There are four charts:

1. [The whole pipeline](#1-the-whole-pipeline): the three steps, resume and automatic restart
2. [Inside step 1: `daily`](#2-inside-step-1-daily): cancelled, new, closed + extended, export
3. [The bid-number search](#3-the-bid-number-search): how one missing bid gets its status
4. [Stop and resume](#4-stop-and-resume): what happens after Ctrl+C, a power cut or "GeM is down"

---

## 1. The whole pipeline

```mermaid
flowchart TD
    START(["python daily_pipeline.py"]) --> LOCK{"Another pipeline<br/>already running?"}
    LOCK -- yes --> BUSY(["Stop, exit 2<br/>Another daily pipeline is already running"])
    LOCK -- no --> CK{"Report for today?<br/>data/logs/daily_pipeline_DATE.json"}

    CK -- "no report" --> D1
    CK -- "already finished<br/>(success or partial)" --> DONE0(["Nothing runs: Already finished<br/>use --rerun to run again"])
    CK -- "stopped or failed" --> SKIP["Skip the finished steps,<br/>start again at the stopped step"]
    SKIP --> D1

    D1["STEP 1/3 · daily<br/>python -m gem_bids daily<br/>(chart 2)"] --> R1{"Result?"}
    R1 -- "success / partial" --> D2["STEP 2/3 · docs<br/>python -m gem_bids docs<br/>PDFs of the new bids"]
    R1 -- failed --> FAIL

    D2 --> R2{"Result?"}
    R2 -- "success / partial" --> D3["STEP 3/3 · export<br/>python -m gem_bids export --format structured"]
    R2 -- failed --> FAIL

    D3 --> R3{"Result?"}
    R3 -- success --> ANY{"Was any step<br/>partial?"}
    R3 -- failed --> FAIL

    ANY -- no --> OK(["Pipeline success · exit 0"])
    ANY -- yes --> PART(["Pipeline partial · exit 1<br/>data kept, no automatic restart"])

    FAIL["Pipeline failed · exit 2<br/>finished work is saved"] --> TRY{"Tries left?<br/>(at most 5)"}
    TRY -- yes --> WAIT["Wait 60 minutes<br/>countdown in the terminal"]
    WAIT --> SKIP
    TRY -- no --> GIVEUP(["Stop · exit 2<br/>run the command again later"])
```

| Step | Command | What it does | Usual time |
|---|---|---|---|
| 1/3 | `python -m gem_bids daily` | Cancelled, new, closed and extended bids | 2.5–4 hours |
| 2/3 | `python -m gem_bids docs` | Downloads and parses the PDFs of the new bids | 30–60 min |
| 3/3 | `python -m gem_bids export --format structured` | Full structured export | 5–10 min |

- **Ctrl+C** at any moment: progress is saved, exit code 130, **no** automatic restart.
- **`--dry-run`** prints the three steps and runs nothing.

---

## 2. Inside step 1: `daily`

```mermaid
flowchart TD
    P["PLAN<br/>yesterday = today − 1<br/>new bids since yesterday 00:00<br/>Sunday or --full: read the whole list"] --> RS{"A run stopped<br/>earlier today?"}
    RS -- yes --> RSY["Resume: parts already done today are skipped"]
    RS -- no --> S1A
    RSY --> S1A

    subgraph ST1 ["STEP 1/4 · CANCELLED"]
        S1A["1A · GeM Cancelled list<br/>end date today … +365 days, every page"] --> S1A2["each bid → cancelled"]
        S1A2 --> S1B["1B · each of the last 5 end-date days<br/>(GEM_CANCEL_LOOKBACK_DAYS, includes yesterday)"]
        S1B --> S1BQ{"GeM's count for that day<br/>changed since last time?"}
        S1BQ -- no --> S1BS["skip the day"]
        S1BQ -- yes --> S1BR["read that day's list<br/>each bid → cancelled"]
    end

    S1BS --> S2Q
    S1BR --> S2Q

    subgraph ST2 ["STEP 2/4 · NEW"]
        S2Q{"Sunday with the plain command,<br/>or --full?"}
        S2Q -- yes --> FULL["Read the WHOLE ongoing list<br/>about 4,500 pages · nothing is closed"]
        S2Q -- no --> NEWP["Read the next ongoing page<br/>newest start date first"]
        NEWP --> NEWQ{"Start date older than<br/>yesterday 00:00?"}
        NEWQ -- "no: keep reading" --> NEWP
        NEWQ -- yes --> NEWD["Stop reading.<br/>Failed pages are read once more"]
        FULL --> NEWR["Bids not yet in the database → new (active)<br/>later end date than saved → extended"]
        NEWD --> NEWR
    end

    NEWR --> C0

    subgraph ST3 ["STEP 3/4 · CLOSED + EXTENDED (yesterday)"]
        C0["Bids an older run left as 'closing' → closed"] --> EL["Read GeM's Bid/RA Status list<br/>for yesterday's end date"]
        EL --> ELQ{"Got every bid?<br/>(read count = GeM's count)"}
        ELQ -- no --> EL2["Read the list again in the other order<br/>(2nd pass)"]
        ELQ -- yes --> ELS
        EL2 --> ELS["each bid in the list → closed<br/>(bids already cancelled stay cancelled)"]
        ELS --> MISS["Database bids that end yesterday<br/>but are NOT in that list"]
        MISS --> SRCH["Search each one by exact bid number<br/>(chart 3)"]
    end

    SRCH --> EX

    subgraph ST4 ["STEP 4/4 · EXPORT"]
        EX["data/exports/daily_DATE/<br/>active_bids.csv · active_bids.jsonl<br/>new_bids.csv · extended_bids.csv<br/>cancelled_bids.csv · closed_bids.json<br/>summary.json"]
    end

    EX --> RES{"Anything missed?"}
    RES -- no --> SUC(["daily: success"])
    RES -- yes --> PAR(["daily: partial<br/>reasons in summary.json → why_partial"])
```

What makes a run **partial** (the data is still usable; the next run fixes it):

| Reason in `why_partial` | Meaning |
|---|---|
| `ended list incomplete` | GeM's Bid/RA Status list gave fewer bids than its own count (often 1 bid short) |
| `2 new: page N could not be read` | A page of new bids failed even on the retry |
| `search limit reached` | More than `GEM_DAILY_MAX_SEARCHES` bids needed a search; the rest wait for the next run |

---

## 3. The bid-number search

Used in step 3 for every bid that ended yesterday but is missing from GeM's Bid/RA Status list.
A bid's status changes **only when GeM shows proof**.

```mermaid
flowchart TD
    B(["One missing bid, e.g. GEM/2026/B/8273020"]) --> REQ{"Did the search<br/>request work?"}
    REQ -- "no (GeM dropped it 15 times)" --> KEEP(["Leave the bid unchanged<br/>search it again in the next run"])
    REQ -- yes --> Q1{"Found in the<br/>Ongoing list?"}
    Q1 -- yes --> Q1D{"End date later than<br/>the saved one?"}
    Q1D -- yes --> EXT(["EXTENDED<br/>stays active · new end date saved<br/>listed in extended_bids.csv"])
    Q1D -- no --> OPEN(["Still open, same date<br/>it was only missed in the list"])
    Q1 -- no --> Q2{"Found in the<br/>Cancelled list?"}
    Q2 -- yes --> CAN(["CANCELLED"])
    Q2 -- no --> Q3{"Found in the<br/>Bid/RA Status list?"}
    Q3 -- yes --> CLO(["CLOSED"])
    Q3 -- no --> NF(["Not found anywhere<br/>left unchanged + alert in summary.json"])
```

Only the **exact** bid number counts. GeM's search also returns related bids
(for example a B bid's RA); those are ignored.

---

## 4. Stop and resume

```mermaid
flowchart TD
    RUN["Pipeline running"] --> EV{"What stopped it?"}
    EV -- "Ctrl+C" --> SAVE1["Progress saved · exit 130<br/>no automatic restart"]
    EV -- "GeM down<br/>(10 requests in a row failed)" --> SAVE2["Progress saved · exit 2<br/>automatic restart after 60 min"]
    EV -- "power cut / PC shut down" --> SAVE3["Work committed so far is kept"]

    SAVE1 --> AGAIN
    SAVE3 --> AGAIN
    SAVE2 --> AGAIN

    AGAIN{"When do you start it again?"}
    AGAIN -- "same day" --> SAME["python daily_pipeline.py<br/>(same options as before)"]
    AGAIN -- "after midnight" --> NEXT["python daily_pipeline.py --resume-date DATE<br/>DATE = the day it started"]

    SAME --> SKIPS
    NEXT --> SKIPS
    SKIPS["Finished pipeline steps are skipped.<br/>Inside daily: finished parts, read pages<br/>and searched bids are skipped too."] --> CONT(["Continues where it stopped"])
```

| What is remembered | Where |
|---|---|
| Which pipeline steps finished | `data/logs/daily_pipeline_DATE.json` |
| Progress inside `daily` (parts done, page reached, bids searched) | `daily_state` table in `data/bids.db` |
| All bids, statuses, PDFs already downloaded | `data/bids.db` |

---

## Bid statuses

| Status | Meaning | In `active_bids`? |
|---|---|---|
| `active` | Open on GeM | Yes, if its end date is still in the future |
| `closed` | Ended (in GeM's Bid/RA Status list) | No |
| `cancelled` | Cancelled by the buyer | No |
| `unlisted` | Removed from GeM without being closed or cancelled | No |

Nothing is ever deleted from `data/bids.db`: a bid that ends or is cancelled only changes status.

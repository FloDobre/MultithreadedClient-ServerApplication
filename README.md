# Multithreaded Client–Server Application

A Flask web server that answers statistical questions about a CDC nutrition/obesity dataset.
Requests are not computed inline: each one is turned into a job, pushed onto a thread-safe queue,
and executed by a fixed pool of worker threads stored on disk as JSON. The client polls a job
endpoint until the result is ready.

```
client ──POST /api/<metric>──────▶ Flask route ──put(job)──▶ queue.Queue ──▶ worker × N
   ▲                                                                          │
   └── GET /api/get_results/<id> ◀────── results/<job_id>.json ◀──────────────┘
```

The goal of the exercise is the concurrency design: one thread pool reused across requests, no
per-task threads, a bounded number of workers, and graceful shutdown.

## Setup

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
make install                    # pip install -r requirements.txt
```

`requirements.txt` pins nothing; the project expects `pandas`, `numpy`, `flask`, `requests`,
`deepdiff`, and `pylint`.

## Run

Start the server **from the repository root** — the dataset path and the `results/` folder are both
relative:

```bash
flask --app api_server run
# equivalent: python -m flask --app api_server run
```

> `make run_server` runs a bare `flask run`, which only auto-detects `app.py` / `wsgi.py`. This
> project's entry module is `api_server.py`, so use `flask --app api_server run` (or export
> `FLASK_APP=api_server`).

The server listens on `http://127.0.0.1:5000` by default, which is what the checker assumes. Set
the worker count with an environment variable before starting:

```bash
TP_NUM_OF_THREADS=8 flask --app api_server run
```

If unset, the pool uses `os.cpu_count()` threads. (Setting it currently fails — see
[Known issues](#known-issues).)

## API

Every metric endpoint is `POST` + JSON and returns immediately with a job id:

```json
{ "job_id": "job_id_3" }
```

| Endpoint | Request body | Result |
|---|---|---|
| `/api/states_mean` | `{"question": "..."}` | `{"State": mean, ...}`, sorted ascending |
| `/api/state_mean` | `{"question": "...", "state": "..."}` | `{"State": mean}` |
| `/api/best5` | `{"question": "..."}` | Five best states, per the question's direction |
| `/api/worst5` | `{"question": "..."}` | Five worst states, per the question's direction |
| `/api/global_mean` | `{"question": "..."}` | `{"global_mean": value}` |
| `/api/diff_from_mean` | `{"question": "..."}` | `{"State": global_mean - state_mean, ...}` |
| `/api/state_diff_from_mean` | `{"question": "...", "state": "..."}` | `{"State": difference}` |
| `/api/mean_by_category` | `{"question": "..."}` | `{"('State', 'Category', 'Subcategory')": mean, ...}` |
| `/api/state_mean_by_category` | `{"question": "...", "state": "..."}` | `{"State": {"('Category', 'Subcategory')": mean}}` |

Other routes:

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/get_results/<job_id>` | `{"status": "running"}` or `{"status": "done", "data": {...}}` |
| `GET` | `/api/graceful_shutdown` | Stop accepting work, drain the queue |
| `GET` | `/` or `/index` | List the registered routes |
| `POST` | `/api/post_endpoint` | Echo endpoint, kept from the skeleton |

Example session:

```bash
curl -s -X POST http://127.0.0.1:5000/api/global_mean \
     -H 'Content-Type: application/json' \
     -d '{"question": "Percent of adults aged 18 years and older who have an overweight classification"}'
# {"job_id":"job_id_1"}

curl -s http://127.0.0.1:5000/api/get_results/job_id_1
# {"data":{"global_mean":35.1...},"status":"done"}
```

## How it works

- `app/__init__.py` builds the Flask app, instantiates `ThreadPool`, starts its threads at import
  time, loads the CSV once via `DataIngestor`, and creates `results/`.
- `DataIngestor` precomputes, per question: rows restricted to `2011 ≤ YearStart` and
  `YearEnd ≤ 2022`, a per-state mean (`LocationDesc`), and a category view grouped by
  `(LocationDesc, StratificationCategory1, Stratification1)`.
- `ThreadPool` reads `TP_NUM_OF_THREADS` (or `os.cpu_count()`), creates that many `TaskRunner`
  threads over one shared `queue.Queue`, one `Event` for wake-ups, and one shutdown `Event`.
- Each route enqueues `{job_id, type, data}`, registers the job in `job_id_status`, and sets the
  event.
- A worker picks a job, resolves the compute function by name (`globals()[type]`), calls it with
  `(question)` or `(question, state)`, writes `results/<job_id>.json`, and flips the status to
  `done`.

The dataset is `nutrition_activity_obesity_usa_subset.csv` — a ~6.9 MB slice of the CDC BRFSS
nutrition/activity/obesity indicators. Two hard-coded question lists decide whether a low or a high
value is "best" (`questions_best_is_min` / `questions_best_is_max`).

## Testing

The repository ships a grading harness and reference outputs:

```
tests/<endpoint>/input/in-<n>.json     request bodies
tests/<endpoint>/output/out-<n>.json   expected results
```

Start the server, then in a second terminal:

```bash
make run_tests        # python checker/checker.py
```

`checker.py` POSTs every input file, polls `/api/get_results/<job_id>` (3 s per job, 5 min total),
and compares with `DeepDiff(..., math_epsilon=0.01)`. It also runs `pylint` with `pylintrc` over
`app/` and requires a score of at least 8. Use `unittests/` for your own tests — it is empty.

## Repository layout

| Path | Contents |
|---|---|
| `app/` | Flask app factory, routes, thread pool, data ingestion |
| `api_server.py` | Entry point imported by the Flask CLI |
| `states_mean.py`, `state_mean.py`, `best5.py`, `worst5.py`, `global_mean.py`, `diff_from_mean.py`, `state_diff_from_mean.py`, `mean_by_category.py`, `state_mean_by_category.py` | One compute function per metric |
| `checker/` | Automated checker (requests + DeepDiff + pylint) |
| `tests/` | Reference inputs and outputs for all nine metrics |
| `pylintrc` | Lint configuration used by the checker |
| `Tema1_ASC.zip` | Original assignment archive |
| `error.txt`, `app/errors.txt` | Captured pylint output |
| `Makefile` | venv guard, install, run, test targets |

## Known issues

- **`TP_NUM_OF_THREADS` is used as a string.** `os.getenv()` returns `str`, so
  `range(NUM_THREADS)` raises `TypeError` when the variable is set. Wrap it in `int(...)`.
- **Wake-up race.** All workers share one `Event` that is cleared after a job completes. With more
  queued jobs than workers, a worker can stay blocked while the queue is non-empty until the next
  HTTP request sets the event again.
- **Graceful shutdown never finishes.** `shutdown_event` is set but no worker checks it, and the
  route then joins the worker threads, which loop forever.
- **Unknown job ids return `None`.** `get_response()` falls through without a response when the id
  is not found, producing a 500 instead of a 404.
- **Shared mutable status list.** `job_id_status` and `job_counter` are plain attributes updated
  from request threads without a lock.

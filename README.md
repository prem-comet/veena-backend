# queuectl

Minimal CLI-based background job queue with workers, retries (exponential backoff), DLQ and persistence (SQLite).

Overview
- Enqueue jobs containing a shell command
- Start workers to process jobs in parallel
- Failed jobs retry with exponential backoff and move to DLQ after exhausting retries
- Persisted using SQLite (`queuectl.db` in working directory)

Quickstart

1. Enqueue a job:

```bash
python queuectl.py enqueue '{"id":"job1","command":"echo hello","max_retries":3}'
```

2. Start 2 workers:

```bash
python queuectl.py worker start --count 2
```

3. Show status:

```bash
python queuectl.py status
```

4. List DLQ jobs:

```bash
python queuectl.py dlq list
```

Architecture
- `queuectl/db.py`: SQLite-backed persistence (jobs, config, control)
- `queuectl/worker.py`: Worker loop that atomically claims jobs, executes commands, retries with exponential backoff
- `queuectl/cli.py`: CLI entrypoints

Assumptions & trade-offs
- Uses SQLite for persistence for simplicity and portability.
- Worker processes check a control flag in the DB for graceful shutdown.
- Commands are executed with `shell=True` (convenient for simple CLI but potentially unsafe for untrusted input).

Testing
- See `test_script.py` for a simple demo that enqueues jobs and shows worker behavior.

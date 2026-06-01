# Run event stream

Automax records run events in SQLite and mirrors them to an append-only JSONL stream beside the run state database:

```text
.automax/runs/<run-id>/events.jsonl
```

Each line uses the `automax.event.v1` shape with sequence, timestamp, run id, event type, optional node/target fields and a redaction-safe payload.

## Export

Use the CLI to export the event stream for one stored run:

```bash
automax runs events RUN_ID --state-dir .automax/runs
automax runs events RUN_ID --state-dir .automax/runs --format=json
automax runs events RUN_ID --state-dir .automax/runs --output dist/events.jsonl
```

JSONL is the preferred integration format for CI summaries, dashboards, audit collectors and release evidence. JSON output is useful for local inspection.

## Evidence bundles

`automax runs bundle` includes event data as:

```text
events/events.jsonl
events/events.json
```

Existing runs can still be exported because `automax runs events` reconstructs the stream from SQLite when needed.

# Business evidence

Base `39db249f6c861d9f067bac078d62e21efef651f3` could not collect the full
suite in the initially synchronized environment because SQLAlchemy async
sessions could not import `greenlet`.

After adding `greenlet>=3.0` to the declared development dependencies and
resynchronizing the existing uv lock, the suite collected and ran:

```text
uv run python -m pytest -q
970 passed, 1 skipped, 1 failed
```

The sole failure is the job-search gate integration test named above. The test
made external search requests; the run did not assert an offline-only boundary.
No live email send was observed, and `gmail_send` remained mocked in the
test. This evidence does not establish production provider reliability.

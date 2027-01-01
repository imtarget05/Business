# Business handoff

- Repository: <https://github.com/imtarget05/Business>
- Base: `39db249f6c861d9f067bac078d62e21efef651f3`
- Feature branch: `fix/test-runtime-dependencies`
- PR: [#1](https://github.com/imtarget05/Business/pull/1) (open; not merged)
- Scope: make the declared async test runtime reproducible by adding the
  `greenlet` development dependency required by SQLAlchemy async sessions.
- No live customer data, deployment, payment, or service write was used.

## Verification

- `uv lock` and `uv sync --extra dev` completed.
- `uv run python -m pytest -q`: 1 failed, 1 skipped, 970 passed.
- The failure is
  `tests/unit/test_jobsearch_gate_integration.py::test_v2_gate_blocks_auto_send_when_zero_verified`.
  The test performed external search requests and did not reach the expected
  gate prompt in the captured run.
- Full-suite output contains warnings for un-awaited async mocks and
  dependency deprecations; they are not resolved by this dependency slice.
- No production-ready or live-provider claim is made.

## Next action

Open a reviewable PR for the dependency repair. Separately, replace or isolate
the job-search gate test's external search path with deterministic offline
fixtures before using it as a reliability gate.

## 2027-01-02 prompt-cache key boundary fix

- Branch `fix/test-runtime-dependencies` remains at
  starting HEAD `d0a273b1e2f6ab7343ba9fcf5d4b0247c7401c5c`; local test and fix
  commits are `f274b290ddf82043d9a41d4fbecc725a8fde15b2` and
  `b210a4e36c14a7d264cd31d82343ac614955b478`. Neither was pushed.
- Changed paths: `packages/core/llm_cost.py`,
  `tests/unit/test_llm_cost.py`, `docs/EVIDENCE.md`, and `docs/HANDOFF.md`.
- Fixed delimiter ambiguity in `prompt_cache_key` by hashing a compact JSON
  pair of system/prompt strings. Added a synthetic regression using two
  distinct pairs that previously generated identical key input.
- RED: focused test failed with identical old digest
  `aabcdf4ea60470430288507f06d49a51e310f56e609afed5c48f9d0de80d8df2`.
  GREEN: focused test passed; existing LLM-cost test module passed all 5 tests.
  Logs: `checkouts/docs/evidence/business-prompt-cache-key-red-20270102.log`,
  `business-prompt-cache-key-green-20270102.log`, and
  `business-llm-cost-module-20270102.log`.
- Cache-key format change causes old cache entries to miss once. Current
  `_summarize_food` caller uses a constant system prompt; no end-to-end
  cross-system cache scenario was tested. Full suite, lint/build, and the
  previously observed external-search test failure remain unverified here.

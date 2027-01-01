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

## 2027-01-02 prompt-cache key boundary regression

- Repository/branch: `imtarget05/Business`, `fix/test-runtime-dependencies`.
- Starting HEAD: `d0a273b1e2f6ab7343ba9fcf5d4b0247c7401c5c`.
  Local TDD commits: regression test
  `f274b290ddf82043d9a41d4fbecc725a8fde15b2`; implementation
  `b210a4e36c14a7d264cd31d82343ac614955b478`. Neither was pushed.
- Root cause: `packages/core/llm_cost.py::prompt_cache_key` hashed
  `f"{system}|||{prompt}"`; the delimiter can occur in either input, so
  distinct argument pairs `("a|||b", "c")` and `("a", "b|||c")` had the same
  pre-hash bytes. `agents/monitoring/telegram_bot.py::_summarize_food` calls
  this helper with a system prompt and user prompt.
- Regression test added:
  `tests/unit/test_llm_cost.py::test_prompt_cache_key_distinguishes_prompt_system_boundary`.
  RED, before the implementation change:
  `python -m pytest --noconftest -p no:cacheprovider tests/unit/test_llm_cost.py::test_prompt_cache_key_distinguishes_prompt_system_boundary -q`
  failed as intended; both inputs produced SHA-256
  `aabcdf4ea60470430288507f06d49a51e310f56e609afed5c48f9d0de80d8df2`
  (exit 1).
- GREEN: the same selector passed (exit 0), followed by
  `python -m pytest --noconftest -p no:cacheprovider tests/unit/test_llm_cost.py -q`
  with all five module tests passing (exit 0). The existing `.venv` Python
  3.14.6 / pytest 9.1.1 was used; no packages were installed. The only output
  warning was LangGraph's `LangChainPendingDeprecationWarning`.
- Fix: serialize `[system, prompt]` as compact UTF-8 JSON before hashing,
  making the pair boundary unambiguous. This changes cache keys, so previously
  stored entries will cold-miss once; no legacy-key fallback was added.
- Raw logs are outside the repository at
  `checkouts/docs/evidence/business-prompt-cache-key-red-20270102.log`,
  `business-prompt-cache-key-green-20270102.log`, and
  `business-llm-cost-module-20270102.log`.
- Scope/limitations: synthetic strings only; no provider/network calls, live
  data, database writes, full suite, build, or lint run. `--noconftest` keeps
  this pure unit independent of repository-wide integration fixtures. The
  current food-summary caller uses a constant system prompt, so this proves
  the helper's general pair-identity contract, not an end-to-end incident at
  that caller. The existing full suite's external-search failure remains
  unresolved and was not repeated.

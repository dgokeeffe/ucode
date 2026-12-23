- date: 2026-12-23
- test: `tests/test_agent_pi.py::TestModelEntries::test_unrecognized_claude_ids_keep_limits_without_guessing_thinking`
- kind: caught regression
- PR: #2541

Pi enabled budget thinking for every Claude endpoint, even when its name gave no
evidence of support. Unrecognized models keep their limits and remain selectable
without advertising thinking.

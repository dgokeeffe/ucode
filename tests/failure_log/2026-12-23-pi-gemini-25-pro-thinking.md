- date: 2026-12-23
- test: `tests/test_agent_pi.py::TestModelEntries::test_thinking_levels_match_the_documented_levels`
- kind: caught regression
- PR: #2541

Pi offered `off` for Gemini 2.5 Pro, which rejects the resulting zero thinking
budget. The level map hides `off` for Pro and its variants. Gemini 2.5 Flash
retains the full range of budget levels.

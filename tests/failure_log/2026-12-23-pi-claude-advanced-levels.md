- date: 2026-12-23
- test: `tests/test_agent_pi.py::TestModelEntries::test_newer_claude_releases_keep_the_5_5_level_restrictions`
- kind: caught regression
- PR: #2541

Exact version checks offered `off` and `minimal` again and lost `xhigh` for
Opus and Sonnet versions after 5.5. The generated Pi configuration now carries
the 5.5 level restrictions forward.

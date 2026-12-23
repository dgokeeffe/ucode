- date: 2026-12-23
- test: `tests/test_cli.py::TestConfigureSharedStatePiModelLimits::test_failed_listing_after_a_workspace_switch_keeps_only_that_workspace_limits`
- kind: test bug
- PR: #2617

Running this test alone exposed a mock that survived teardown. The workspace
switch first imported Codex Desktop routing while the fixture had replaced
`ucode.state.save_state`. The fixture now patches the Desktop copy first so
monkeypatch restores both references.

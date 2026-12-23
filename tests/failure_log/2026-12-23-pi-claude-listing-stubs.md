- date: 2026-12-23
- test: `tests/test_cli.py::TestConfigureSharedStateUsePat::test_configure_saves_every_listed_claude_version` and `test_configure_drops_a_stale_claude_version_list`
- kind: change detector
- PR: #449

The two listing stubs accepted only a workspace. They now accept the credential
argument that configure passes to the cache. The tests still check which Claude
versions configure saves and when it removes an old list.

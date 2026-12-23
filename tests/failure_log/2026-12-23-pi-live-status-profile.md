- date: 2026-12-23
- test: `tests/test_cli.py::TestStatusLiveModels::test_refreshes_pi_claude_versions_from_the_live_listing` and `TestStatusLiveManagedConfig::test_refreshes_with_saved_profile_without_persisting[True]`
- kind: caught regression
- PR: #449

With a saved custom OAuth login and an older profile for the same workspace,
status fetched the older profile's models and managed configuration. Status
now uses `state_cli_profile` for both requests and the profile it displays.
The model test primes the listing cache with the previous login first.

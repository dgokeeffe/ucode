- date: 2026-12-23
- test: `tests/test_cli.py::TestConfigureSharedStatePiModelLimits::test_saves_the_listed_limits`, `test_failed_listing_keeps_the_saved_limits`, `test_failed_listing_after_a_workspace_switch_keeps_only_that_workspace_limits` and `TestStatusLiveModels::test_refreshes_models_with_the_saved_profile_without_persisting`
- kind: caught regression
- PR: #449

After #2530 keyed model listings by credential, configure and status still passed
only the workspace to the cache. Both raised TypeError while collecting Claude
versions for Pi. Both now pass the credential used for discovery.

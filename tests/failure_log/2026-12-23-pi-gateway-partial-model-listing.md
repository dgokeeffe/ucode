- date: 2026-12-23
- test: `tests/test_databricks.py::TestDiscoverModelServicesByApiTypes::test_gateway_fallback_keeps_known_families_and_discovers_new_chat_models`
- kind: caught regression
- PR: #449

After a UC refusal, the gateway registry omitted routes for GPT and Kimi and listed only
MLflow for Gemini. Discovery dropped the first two models, put Gemini on the wrong route and
offered a model with tool calling disabled. Discovery now keeps known chat families on their
usual routes for gateway listings and checks tool capability on both listings.

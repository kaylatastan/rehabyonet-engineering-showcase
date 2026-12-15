# Verification record

## Private application

`REHAB_DATA_DIR=$(mktemp -d) .venv/bin/python -B -m unittest backend.tests.test_migrations_and_money backend.tests.test_encryption_and_keys backend.tests.test_encrypted_backups_and_restore backend.tests.test_phase4_auth_rbac_security`

```text
...............
----------------------------------------------------------------------
Ran 15 tests in 15.807s

OK
```

Starlette also emitted a TestClient deprecation warning about httpx. This targeted run excludes the full application suite. The application also uses Vitest and Playwright.

## Standalone experiment

With model configuration unset, calling the Python orchestrator for December returned OK for all four tools. This exercises a minimal client and server together. Protocol conformance against independent clients and model quality remain untested.

## Public demo

Chromium automation exercised six periods at each of four widths (320, 390, 900 and 1600 pixels), opened analysis, parsed all four tool previews, switched privacy tabs, submitted a question, adjusted the slider and triggered CSV download. No page errors or HTTP requests occurred during local file playback. Document width matched each viewport.

To repeat manually, open demo/index.html, select December and compare TRY 812,400 income with TRY 658,200 expenses. Expect TRY 154,200 profit and 19.0% margin. Set transport reduction to 20% and expect TRY 12,240 monthly savings. Switch to July and verify the previous expense result is null.

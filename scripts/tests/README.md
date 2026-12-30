commit and push# Integration checks for Guidepost API ✅

Purpose
- Small set of manual, executable integration checks for the Guidepost API.
- Designed for quick smoke-testing of a local development instance.

Prerequisites
- bash and curl available on your PATH.
- Optional: `jq` (for stricter JSON validation).
- A running Guidepost webserver (Apache + mod_perl2) with `handler/Guidepost/Table.pm` mounted (see root `README.md`).

Usage
```bash
chmod +x scripts/tests/integration_checks.sh
# Basic (default):
BASE="http://localhost/table/1" ./scripts/tests/integration_checks.sh
# With Host header for vhosts:
BASE="http://localhost/table/1" HOST_HEADER="api.openstreetmap.social" ./scripts/tests/integration_checks.sh
```

What the script checks
1. GET /ping → expects `pong`
2. GET /count → expects a numeric result
3. GET /all?output=geojson&limit=1 → expects a GeoJSON FeatureCollection (skipped or relaxed if DB empty)
4. GET /licenseinfo → expects the response to mention "license"
5. A small set of web pages (`/project/project.html`, `/projectlist/projectlist.html`, `/editor/editor.html`, `/upload.old/dialog.html`) include the upgraded `jquery-3.6.4.min.js` and `jquery-migrate-3.4.1.min.js` bundles (skipped if pages are not served).

Notes
- These checks are read-only and safe to run against a development server. They may return reduced output or be skipped if an empty DB is installed.
- To add write/modify checks (e.g., `tags`, `project`), set up a disposable test DB and credentials and add assertions that clean up after themselves.
- If you add more checks, keep them idempotent and document any required test data in this README.

Manual tag case check (#4)

Use a disposable copy of the bundled `guidepost` database on a local instance. Approve any pending edits before reloading and discard the copy afterwards.

1. Open `/table/id/10` and check that the editor shows `ref:PS015`. Delete it and verify the DELETE request ends in `/tags/10/ref:PS015`. Reload to confirm it is gone.
2. Type `ref:Ab123`, then paste `ref:XY004;ref:Zy005`. After approval, reload and check that all three values retain their original case.
3. Try adding `ref:ab123` to the same photo. Expect HTTP 400 and only the original `ref:Ab123` after reloading.

Extending the tests
- The tests are a single Bash script; add new steps (curl + simple validation) or convert to a small test harness (e.g., bats or a short Python script) if you want more structured assertions and reporting.

Feedback
- Open an issue or send a PR to expand/modify tests. Include required DB setup instructions and example curl commands for reproducibility.

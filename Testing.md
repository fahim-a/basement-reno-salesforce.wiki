# Testing & Coverage

## Running the Test Suite
```powershell
python -m unittest discover -s tests -v
```

### What's Covered
- **`tests/test_unit.py`:**
  - `TestTimestampParsing`: Salesforce relative (`Today`, `Yesterday`, `Two days ago`), absolute, and fallback date strings.
  - `TestBuildTimeline`: `data.js` generation, `user_data/` merging, `YYYY-MM-DD/photos/` copying, and preserving Vite `index.html` / `assets/`.
  - `TestAnalyzePhotos`: Graceful skip when Ollama is offline, auto-pulling missing models (`/api/pull`), early exit on `0` pending photos, and token tracking (`prompt_eval_count` + `eval_count`).
  - `TestRunPipeline`: `--mode sync` / `--mode analyze` and error handling resetting `dist/progress.json`.
  - `TestSyncPortalFixture`: Headless Playwright test against a local sanitized Salesforce HTML fixture server.
- **`tests/test_e2e.py`:**
  - `TestServerE2E`: Live `ThreadingHTTPServer` tests for `/api/readme`, `GET/POST /api/settings`, `/api/ollama`, `/api/progress`, `/api/logs` (150-line tailing), `/api/sync/cancel`, `/api/posts` (base64 PNG upload), and `/api/reset` (`keep_user_data: true` vs `false`).

## Measuring Coverage
```powershell
pip install coverage
python -m coverage run --concurrency=thread -m unittest discover -s tests
python -m coverage report -m src/*.py
```

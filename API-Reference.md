# API Reference (`src/server.py`)

`src/server.py` serves `dist/timeline/` on port `8090` and exposes these JSON endpoints:

| Method & Path | Description |
| :--- | :--- |
| `GET /api/settings` | Returns `.env` / environment config (`OLLAMA_MODEL`, `OLLAMA_URL`, `ANALYZE_WORKERS`, `MAX_IMAGE_DIM`, `OLLAMA_TEMPERATURE`, `SF_*`) plus `_last_synced` and `_last_analyzed` timestamps. |
| `POST /api/settings` | Updates `.env` and `os.environ` in-process. |
| `GET /api/ollama?url=...` | Pings `<url>/api/tags` (2s timeout) and returns `{"ok": bool, "models": [...]}`. |
| `POST /api/sync` | Spawns `src/run.py --mode <all|sync|analyze>` (with optional `--reset` / `--force`). |
| `POST /api/sync/cancel` | Terminates the active `run.py` process tree and resets `dist/progress.json` to `idle` (`Cancelled`). |
| `GET /api/progress` | Returns `dist/progress.json` (`stage`, `done`, `total`, `detail`, `rate`). |
| `GET /api/logs` | Returns the last 150 lines of `dist/debug.log`. |
| `GET /api/readme` | Returns `README.md` live from disk for the in-app **Help** modal. |
| `POST /api/posts` | Saves a custom user post & base64 photos to `dist/user_data/` (with `user_` IDs) and rebuilds `dist/timeline/`. |
| `POST /api/reset` | Clears `dist/raw_downloads/`, `seen_posts.json`, `photo_metadata.json`, `last_analysis.json`, and `dist/timeline/YYYY-MM-DD/` (and `dist/user_data/` if `keep_user_data` is `false`). |

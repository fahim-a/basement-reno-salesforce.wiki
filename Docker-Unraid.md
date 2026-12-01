# Docker & Unraid Deployment

## Multi-Stage `Dockerfile`
1. **Stage 1 (`node:22-slim`):** Installs `frontend/` dependencies (`npm ci`) and builds the Vite + React + Tailwind v4 UI (`npm run build`) into `/dist/timeline`.
2. **Stage 2 (`mcr.microsoft.com/playwright/python:v1.50.0-noble`):** Installs `requirements.txt`, copies `/dist/timeline`, `README.md`, and `src/`, exposes port `8090`, and runs `src/server.py` alongside a 6-hour `src/run.py` loop.

## `docker-compose.yml`
Starts two services:
- `basement-reno` (port `8090`, mounts `./dist:/app/dist` for persistent downloads, `user_data/`, and `photo_metadata.json`)
- `ollama` (`ollama/ollama:latest`, auto-pulling `qwen3-vl:2b` on startup)

Set `OLLAMA_URL=http://ollama:11434/api/generate` in Docker/Unraid so the app container talks to the `ollama` service.

## Pre-built GHCR Image
Tagged releases (`v*`) publish `ghcr.io/fahim-a/basement-reno-salesforce:latest` and `:<version>`.

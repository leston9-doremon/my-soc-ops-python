# Copilot Workspace Instructions

## Development Checklist

Before making changes, verify:

- [ ] `uv run pytest` passes
- [ ] `uv run ruff check .` passes
- [ ] `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000` starts the app
- [ ] The app is opened in a real browser at `http://localhost:8000`
- [ ] Changes keep the HTMX-driven UI intact and preserve server-side state handling

## Project Overview

**Soc Ops** is a Python-based Social Bingo game built with:

- FastAPI for HTTP routing and HTMX partial rendering
- Jinja2 templates for server-rendered views
- HTMX for incremental page updates without full reloads
- itsdangerous for signed cookie state persistence

## Key Files

- `app/main.py` — FastAPI app configuration, routes, and entrypoint
- `app/game_logic.py` — bingo board generation and win detection
- `app/game_service.py` — game session management and cookie signing
- `app/models.py` — Pydantic models for game state and board squares
- `app/data.py` — question bank used for bingo cards
- `app/templates/` — Jinja2 templates for the UI
- `app/static/` — CSS and HTMX JavaScript
- `tests/` — end-to-end and unit tests

## Key Commands

```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
uv run pytest
uv run ruff check .
```

## Browser Notes

- Open the app in a normal desktop browser at `http://localhost:8000`
- Do not use VS Code Simple Browser; HTMX requires a real browser environment to work correctly

## Agent Guidance

- Prefer changes that keep server-side game state simple and explicit
- Preserve the existing Jinja2 + HTMX structure rather than converting to a SPA
- Focus on the `app/` and `tests/` folders for feature and bug fixes
- Use `uv run pytest` to validate behavior after edits

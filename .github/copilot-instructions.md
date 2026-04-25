# Copilot Workspace Instructions

## Mandatory Dev Checklist
- [ ] Lint: `uv run ruff check .`
- [ ] Build: `uv sync`
- [ ] Test: `uv run pytest`

## Principles
- Link, don’t embed: Reference [README.md], [CONTRIBUTING.md], and workshop guides.
- No Simple Browser: Use `$BROWSER http://localhost:8000` (never VS Code Simple Browser).
- Follow the Lab Guide: See [README.md] or `workshop/` for setup/build/test.
- Structure: `app/` (main), `tests/`, `workshop/`.

## Key Commands
- Lint: `uv run ruff check .`
- Build: `uv sync`
- Test: `uv run pytest`
- Dev server: `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`

## Example Prompts
- "Set up the project for local development."
- "Run all tests and show results."
- "Add a new bingo question to the game logic."

---
See: [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md), [workshop/](workshop/)

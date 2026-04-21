# Copilot Workspace Instructions

## ✅ Development Checklist (Before Committing)

```bash
uv run ruff check .          # Lint with ruff
uv run pytest                # Run all tests
uv run uvicorn app.main:app --reload --port 8000  # Test locally
```

- [ ] Linting passes with no errors
- [ ] All tests pass
- [ ] Code follows Python conventions (snake_case, type hints)
- [ ] No unused imports or variables

---

## Quick Start

**Run Development Server**
```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

## Project Overview

**Soc Ops** is a Social Bingo game for in-person mixers. Players find people matching questions and mark squares to get 5 in a row.

**Stack**: FastAPI (Python 3.13+) • Jinja2 + HTMX • Custom CSS utilities • Cookie sessions

---

## Architecture

```
app/
├── main.py              # FastAPI routes & HTMX endpoints
├── game_service.py      # Session management (GameSession)
├── game_logic.py        # Board generation & bingo detection
├── models.py            # Pydantic models (GameState, BingoSquareData)
├── data.py              # Question bank (QUESTIONS, FREE_SPACE)
├── templates/           # Jinja2 (base, home, components/)
└── static/css/app.css   # Utility classes & styling
tests/
├── test_api.py          # Endpoint tests (httpx.Client)
└── test_game_logic.py   # Logic unit tests
```

### Key Concepts

- **GameSession**: In-memory state container (board, status, session ID)
- **Board**: 5×5 grid (24 questions + center FREE_SPACE, always marked)
- **HTMX**: Endpoints return HTML fragments; swap into DOM on interaction

---

## Development Conventions

- **Type Hints**: Required on all function signatures and class attributes
- **Naming**: `snake_case` functions/variables, `PascalCase` classes
- **Models**: Immutable Pydantic models for all state (GameState enum, BingoSquareData)
- **Templates**: Jinja2 in `app/templates/`, components in `components/`
- **Routing**: No form data; state changes via URL parameters (e.g., `/toggle/12`)

---

## Common Tasks

**Add Route**: Create endpoint in `main.py` → render template with `templates.TemplateResponse()`

**Add Questions**: Edit `app/data.py`, add to `QUESTIONS` list (board draws 24 random)

**Modify Board**: Edit `game_logic.py` → `BOARD_SIZE`, `CENTER_INDEX`, `_get_winning_lines()`

**Testing**: `test_game_logic.py` (unit), `test_api.py` (integration with `httpx.Client`)

---

## Related Resources

- [CSS Utilities](/.github/instructions/css-utilities.instructions.md)
- [Frontend Design](/.github/instructions/frontend-design.instructions.md)
- [General Instructions](/.github/instructions/general.instructions.md)
- [Workshop Guide](./workshop/GUIDE.md)
- [README](./README.md)

---

## Troubleshooting

**Port 8000 in use?** → `uv run uvicorn app.main:app --reload --port 8001`

**Session issues?** → Check `SessionMiddleware` and `request.session` usage in `main.py`

**HTMX not working?** → Verify endpoint returns `HTMLResponse` with correct `hx-target`

**Tests fail?** → Run `uv run pytest -v` for verbose output; check `GameSession` mocking


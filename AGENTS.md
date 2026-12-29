# AGENTS.md

Conventions for contributors and coding agents working in this repository.

## Commands

Run from `backend/`:

```bash
pip install -e ".[dev]"
ruff check app
pytest tests --ignore=tests/e2e    # no database or API keys needed
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

`tests/e2e` and `agent eval` talk to a running backend and spend real tokens.

## Conventions

- Treat LLM output as a suggestion: arguments go through `app/agents/validation.py`,
  and destructive tools belong in `CONFIRM_TOOLS` (`app/agents/constants.py`).
- To add or change an agent tool, follow
  [`.agents/skills/cozypup-tool-dev/SKILL.md`](.agents/skills/cozypup-tool-dev/SKILL.md).
- The iOS client is in a private repository. Changes to the SSE contract or a card
  payload need a matching client change.
- Never commit secrets, `.env` files, signing keys or user data.

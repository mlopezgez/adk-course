# CLAUDE.md

## Project Overview

Educational repository demonstrating AI agent development using **Google ADK (Agent Development Kit)**. Contains four progressively complex agent implementations: a basic multi-tool agent, a weather agent with real APIs, an MCP-integrated agent, and a production-ready FastAPI service.

## Tech Stack

- **Language:** Python 3.11+
- **Package Manager:** [uv](https://docs.astral.sh/uv/) (Rust-based, uses `pyproject.toml` + `uv.lock`)
- **AI Framework:** Google ADK (`google-adk>=1.5.0`) with Gemini models
- **Web Framework:** FastAPI + Uvicorn (in `api/`)
- **LLM:** `gemini-2.0-flash` (default model, configurable)

## Repository Structure

```
adk-course/
├── api/                    # FastAPI production service wrapping an ADK agent
│   ├── main.py             # FastAPI app with lifespan, endpoints, session mgmt
│   ├── agent.py            # Agent definition with weather tools
│   ├── config.py           # App constants and env var loading
│   └── README.md           # API-specific docs
├── weather_agent/          # Advanced weather agent with real APIs
│   ├── agent.py            # Agent with geocoding, timezone, Open-Meteo tools
│   └── .env.example
├── mcp_agent/              # MCP (Model Context Protocol) agent
│   ├── agent.py            # LlmAgent with filesystem + Google Maps MCP servers
│   └── .env.example
├── multi_tool_agent/       # Basic learning example
│   ├── agent.py            # Simple agent with mock weather + time tools
│   ├── __init__.py
│   └── .env.example
├── pyproject.toml          # Project config and dependencies
├── uv.lock                 # Locked dependency versions
├── .python-version         # Python 3.11
├── .env.example            # Root env template
└── README.md               # Main documentation
```

## Common Commands

```bash
# Setup
uv sync                          # Install all dependencies
cp .env.example .env             # Configure environment (set GOOGLE_API_KEY)

# Run agents interactively (ADK web UI)
adk web                          # From repo root; select agent module

# Run FastAPI server
uvicorn api.main:app --reload    # API at http://localhost:8000

# Lint & format (ruff)
ruff check .                     # Lint
ruff format .                    # Format

# Tests (pytest — no test suite exists yet)
python -m pytest                 # Run tests
```

## Environment Variables

All agents require `GOOGLE_API_KEY`. Copy the relevant `.env.example` and fill in values.

| Variable | Required By | Description |
|---|---|---|
| `GOOGLE_API_KEY` | All agents | Gemini API key |
| `GOOGLE_GENAI_USE_VERTEXAI` | Root config | Set to `FALSE` for direct API access |
| `GOOGLE_MAPS_API_KEY` | `mcp_agent` | Google Maps MCP server key |

## Key Patterns & Conventions

### Agent Definition
- Agents use `Agent` or `LlmAgent` from `google.adk.agents`
- Each agent module exposes a top-level `agent` or `root_agent` variable
- Agent instructions are written as detailed prompt strings in the agent definition

### Tool Functions
- Tools are plain Python functions with type-annotated parameters
- Return `dict` with `{"status": "success"|"error", "data"|"error_message": ...}`
- Tools are passed to the agent via the `tools=` parameter

### Session Management
- Uses `InMemorySessionService` for conversation state
- Sessions keyed by `(app_name, user_id, session_id)`
- The `Runner` class orchestrates agent execution and event generation

### Error Handling
- Try/except blocks with user-friendly error messages in tool returns
- FastAPI endpoints use `HTTPException` with appropriate status codes
- Logging via Python `logging` module

### Code Style
- No strict linter config enforced yet; use `ruff` for consistency
- Flat module layout — each agent is a top-level package
- `.env.example` files document required config per module
- No tests directory exists yet

## Architecture Notes

- **No CI/CD pipeline** configured
- **No pre-commit hooks** set up
- The `api/` module is the most production-oriented, with Pydantic validation, health checks, and OpenAPI docs
- Weather data comes from Open-Meteo (free, no API key) with 1-hour request caching and retry logic
- MCP agents spawn tool servers as subprocesses managed by `MCPToolset`

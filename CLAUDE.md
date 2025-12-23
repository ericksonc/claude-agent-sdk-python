# Principles

- **Public API boundary**: Only exports from `client.py`, `query.py`, and `types.py` are public API. Everything in `_internal/` is implementation detail and can change without notice.
- **Type safety**: All public interfaces have complete type annotations. Run `mypy` before committing changes to `src/`.
- **Transport abstraction**: The SDK communicates with Claude CLI via a transport layer (`_internal/transport/`). The design should remain transport-agnostic even though we currently only have subprocess.

# Workflow

```bash
# Lint and style
# Check for issues and fix automatically
python -m ruff check src/ tests/ --fix
python -m ruff format src/ tests/

# Typecheck (only done for src/)
python -m mypy src/

# Run all tests
python -m pytest tests/

# Run specific test file
python -m pytest tests/test_client.py
```

# Codebase Structure

- `src/claude_agent_sdk/` - Main package
  - `client.py` - ClaudeSDKClient for interactive sessions
  - `query.py` - One-shot query function
  - `types.py` - Type definitions
  - `_internal/` - Internal implementation details
    - `transport/subprocess_cli.py` - CLI subprocess management
    - `message_parser.py` - Message parsing logic

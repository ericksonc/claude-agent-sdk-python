# Claude Agent SDK for Python

This is the Python SDK for Claude Agent (Claude Code). It provides programmatic access to Claude's agentic capabilities.

## Workflow

```bash
# Lint and format (auto-fix enabled)
python -m ruff check src/ tests/ --fix
python -m ruff format src/ tests/

# Type checking (strict mode, src/ only)
python -m mypy src/

# Run all unit tests
python -m pytest tests/

# Run specific test file
python -m pytest tests/test_client.py

# Run e2e tests (requires ANTHROPIC_API_KEY)
python -m pytest e2e-tests/ -v -m e2e
```

## Installation

```bash
# Install with dev dependencies
pip install -e ".[dev]"
```

## Codebase Structure

### Main Package (`src/claude_agent_sdk/`)

```
src/claude_agent_sdk/
├── __init__.py           # Public exports, @tool decorator, create_sdk_mcp_server()
├── client.py             # ClaudeSDKClient - interactive bidirectional sessions
├── query.py              # query() - one-shot/unidirectional queries
├── types.py              # All type definitions and dataclasses
├── _errors.py            # Error hierarchy (ClaudeSDKError, ProcessError, etc.)
├── _version.py           # Package version
├── _cli_version.py       # Bundled CLI version
└── _internal/            # Internal implementation (not public API)
    ├── client.py         # InternalClient for query processing
    ├── query.py          # Query class - control protocol handler
    ├── message_parser.py # CLI output parsing to typed messages
    └── transport/
        ├── __init__.py       # Transport abstract base class
        └── subprocess_cli.py # SubprocessCLITransport implementation
```

### Key Public APIs

| Export | Purpose |
|--------|---------|
| `query()` | One-shot queries, stateless, fire-and-forget |
| `ClaudeSDKClient` | Interactive bidirectional conversations |
| `ClaudeAgentOptions` | Configuration options |
| `@tool` decorator | Define custom MCP tools |
| `create_sdk_mcp_server()` | Create in-process MCP servers |
| `HookMatcher` | Configure hooks for tool events |

### Test Structure

```
tests/               # Unit tests (no API key required)
├── conftest.py
├── test_client.py
├── test_types.py
├── test_errors.py
├── test_transport.py
├── test_message_parser.py
├── test_streaming_client.py
├── test_tool_callbacks.py
├── test_sdk_mcp_integration.py
└── ...

e2e-tests/           # End-to-end tests (ANTHROPIC_API_KEY required)
├── conftest.py
├── test_hooks.py
├── test_agents_and_settings.py
├── test_tool_permissions.py
├── test_sdk_mcp_tools.py
└── ...
```

## Architecture Concepts

### query() vs ClaudeSDKClient

**Use `query()`** for:
- Simple one-off questions
- Batch processing
- Scripts where all inputs are known upfront
- Stateless operations

**Use `ClaudeSDKClient`** for:
- Interactive conversations
- Multi-turn sessions with state
- When you need to react to responses
- Interrupt capabilities
- Custom tools and hooks

### Transport Layer

`Transport` is an abstract base class (`_internal/transport/__init__.py`) that defines the I/O interface:
- `connect()` / `close()` - lifecycle management
- `write()` - send data to CLI stdin
- `read_messages()` - async iterator for parsed messages
- `end_input()` - close stdin for CLI to complete

`SubprocessCLITransport` is the default implementation that spawns the Claude Code CLI as a subprocess.

### Control Protocol

The SDK communicates with the CLI via a bidirectional JSON protocol:
- **Control requests** - SDK → CLI (initialize, interrupt, permissions)
- **Control responses** - CLI → SDK (success/error)
- **SDK messages** - user/assistant/system/result messages

### Message Types

| Type | Description |
|------|-------------|
| `UserMessage` | User prompts and tool results |
| `AssistantMessage` | Claude's responses with content blocks |
| `SystemMessage` | System events and metadata |
| `ResultMessage` | Final message with cost/usage info |
| `StreamEvent` | Partial message updates (streaming) |

### Content Blocks

| Block | Description |
|-------|-------------|
| `TextBlock` | Plain text content |
| `ThinkingBlock` | Extended thinking (reasoning) |
| `ToolUseBlock` | Tool invocation |
| `ToolResultBlock` | Tool execution result |

### Hooks

Hooks intercept tool execution at specific points:
- `PreToolUse` - Before tool executes (can deny/modify)
- `PostToolUse` - After tool executes (add context)
- `UserPromptSubmit` - When user sends prompt
- `Stop` / `SubagentStop` - When agent stops
- `PreCompact` - Before context compaction

### SDK MCP Servers

In-process MCP servers run in your Python application:

```python
@tool("greet", "Greet user", {"name": str})
async def greet(args):
    return {"content": [{"type": "text", "text": f"Hello, {args['name']}!"}]}

server = create_sdk_mcp_server("tools", tools=[greet])
```

Benefits over external servers:
- No subprocess overhead
- Direct access to application state
- Easier debugging

## Code Conventions

### Typing

- **Strict mode** enabled in mypy
- All public APIs must be fully typed
- Use `TypedDict` for structured dicts
- Use `Literal` for string enums
- Import from `typing_extensions` for Python 3.10 compatibility

### Async Patterns

- Use `anyio` for async operations (trio/asyncio compatible)
- AsyncIterator for message streams
- `async with` for client lifecycle
- `async for` for message iteration

### Error Handling

Error hierarchy:
```
ClaudeSDKError (base)
├── CLIConnectionError
│   └── CLINotFoundError
├── ProcessError
├── CLIJSONDecodeError
└── MessageParseError
```

### Naming Conventions

- Python-safe names use trailing underscore: `async_`, `continue_`
- These are converted to CLI names (`async`, `continue`) internally
- Use `camelCase` in TypedDicts matching CLI/API format
- Use `snake_case` for Python function/variable names

## Development Guidelines

### Adding New Features

1. Add types to `types.py`
2. Update `__init__.py` exports
3. Add unit tests in `tests/`
4. Add e2e tests if API interaction needed
5. Update examples if user-facing

### Modifying CLI Integration

1. Check `SubprocessCLITransport._build_command()` for CLI args
2. Check `Query._handle_control_request()` for control protocol
3. Check `message_parser.py` for new message types

### Testing

- Unit tests don't require API key
- E2e tests require `ANTHROPIC_API_KEY`
- Use `@pytest.mark.e2e` for e2e tests
- Keep e2e prompts simple to minimize API costs

### Pre-commit Checks

Run before committing:
```bash
python -m ruff check src/ tests/ --fix
python -m ruff format src/ tests/
python -m mypy src/
python -m pytest tests/
```

## CI/CD

### Workflows (`.github/workflows/`)

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `lint.yml` | PR, push to main | Ruff + mypy checks |
| `test.yml` | PR, push to main | Unit + e2e tests (matrix) |
| `publish.yml` | Manual | Build wheels, publish to PyPI |
| `create-release-tag.yml` | Manual | Create release tags |

### Test Matrix

- **OS**: ubuntu-latest, macos-latest, windows-latest
- **Python**: 3.10, 3.11, 3.12, 3.13

### Building Wheels

```bash
pip install build twine
python scripts/build_wheel.py
```

Options:
- `--version`: Package version
- `--cli-version`: Claude Code CLI version to bundle
- `--clean`: Remove bundled CLI after building
- `--skip-download`: Use existing CLI

## Key Files Reference

| File | Purpose |
|------|---------|
| `pyproject.toml` | Package config, dependencies, tool settings |
| `CHANGELOG.md` | Release history |
| `README.md` | User documentation |
| `scripts/build_wheel.py` | Wheel building with bundled CLI |
| `scripts/update_version.py` | Version bumping |
| `.claude/commands/` | Claude Code slash commands |

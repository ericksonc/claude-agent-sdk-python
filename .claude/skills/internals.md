---
name: internals
description: Internal implementation patterns for _internal/ code. Use when working on transport layer, message parsing, or other internal SDK machinery.
---

# SDK Internals Guide

Use this when working on `_internal/` code. These are implementation details that can change without notice - the goal is consistency within internals, not external stability.

## Directory Structure

```
_internal/
├── transport/
│   ├── __init__.py          # Transport protocol (abstract base)
│   └── subprocess_cli.py    # CLI subprocess implementation
├── message_parser.py        # Parse CLI JSON output → typed Messages
├── query.py                 # Internal query orchestration
└── client.py                # Internal client implementation
```

## Transport Layer (`transport/`)

The transport layer abstracts how we communicate with Claude CLI.

### Transport Protocol

Any transport must implement:
- `connect()` - Establish connection
- `close()` - Clean up resources
- `write(data: str)` - Send data
- `end_input()` - Signal end of input stream
- `read_messages()` - AsyncIterator yielding parsed dicts
- `is_ready()` - Check connection state

### SubprocessCLITransport Patterns

**Lifecycle:**
1. `__init__` - Store config, don't start process yet
2. `connect()` - Spawn process, setup streams
3. `read_messages()` / `write()` - Active communication
4. `close()` - Terminate process, cleanup

**Key patterns:**
- Use `anyio` for async subprocess management (not asyncio directly)
- Buffer JSON across stream chunks - CLI output may be split mid-line
- Handle both streaming mode (stdin open) and print mode (stdin closed immediately)
- Track `_ready` state to prevent writes after close
- Use `_write_lock` to prevent race conditions between write and close

**Error handling:**
- `CLINotFoundError` - CLI binary not found
- `CLIConnectionError` - Process communication failed
- `ProcessError` - Non-zero exit code

**Platform concerns:**
- Windows has 8191 char command line limit - use temp files for long args
- CLI path discovery order: bundled → PATH → common locations

## Message Parser (`message_parser.py`)

Converts raw CLI JSON output into typed `Message` objects.

### Message Types

| CLI type | SDK type | When emitted |
|----------|----------|--------------|
| `user` | `UserMessage` | User input echoed back |
| `assistant` | `AssistantMessage` | Claude's response |
| `system` | `SystemMessage` | System events |
| `result` | `ResultMessage` | Conversation complete |
| `stream_event` | `StreamEvent` | Partial streaming updates |

### Content Blocks

Assistant messages contain content blocks:
- `TextBlock` - Plain text output
- `ThinkingBlock` - Extended thinking (with signature for verification)
- `ToolUseBlock` - Tool invocation (id, name, input)
- `ToolResultBlock` - Tool execution result

### Error Handling

- Raise `MessageParseError` for malformed messages
- Include the raw data in errors for debugging
- Use match/case for exhaustive type handling

## Testing Internal Code

```python
# Test transport in isolation
transport = SubprocessCLITransport(prompt="test", options=options)
await transport.connect()
async for msg in transport.read_messages():
    # Raw dicts, not typed Messages
    pass
await transport.close()

# Test parser in isolation
from claude_agent_sdk._internal.message_parser import parse_message
msg = parse_message({"type": "assistant", "message": {...}})
```

## Common Gotchas

1. **Stream buffering**: TextReceiveStream can split lines - always buffer and speculatively parse JSON
2. **Stdin lifecycle**: In print mode, close stdin immediately. In streaming mode, keep it open.
3. **Process cleanup**: Always terminate and wait, even on error paths
4. **Lock ordering**: Acquire `_write_lock` before checking `_ready` to prevent TOCTOU
5. **Stderr handling**: Can be callback-based or file-based (legacy) - support both

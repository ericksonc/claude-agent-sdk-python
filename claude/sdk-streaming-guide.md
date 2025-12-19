# Claude Agent SDK Streaming Guide

## TLDR: Yes, You Can Stream

The SDK supports **token-level streaming** via `StreamEvent` objects. Enable it with:

```python
options = ClaudeAgentOptions(include_partial_messages=True)
```

This gives you raw Anthropic API streaming events containing deltas you can forward over SSE.

---

## Streaming Format

The SDK uses **newline-delimited JSON** (NDJSON) over subprocess stdout, not SSE directly. However, the `StreamEvent.event` field contains the raw Anthropic API streaming event—the same format you'd get from the Messages API streaming.

**Key insight**: `StreamEvent.event` contains content deltas you can repackage for your SSE wire format.

---

## Key Types for Streaming

```python
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions
from claude_agent_sdk.types import StreamEvent, AssistantMessage, ResultMessage
```

### StreamEvent (partial token streaming)
```python
@dataclass
class StreamEvent:
    uuid: str
    session_id: str
    event: dict[str, Any]  # Raw Anthropic API stream event (content_block_delta, etc.)
    parent_tool_use_id: str | None = None
```

The `event` dict contains Anthropic streaming events like:
- `content_block_start`
- `content_block_delta` (contains text deltas)
- `content_block_stop`
- `message_start`, `message_delta`, `message_stop`

### Complete Messages
- `AssistantMessage` - Full message with content blocks
- `ResultMessage` - Final result with cost/usage info (signals response end)

---

## Token-Level Streaming Example

```python
import asyncio
from claude_agent_sdk import ClaudeSDKClient
from claude_agent_sdk.types import ClaudeAgentOptions, StreamEvent, ResultMessage

async def stream_tokens():
    options = ClaudeAgentOptions(include_partial_messages=True)

    async with ClaudeSDKClient(options) as client:
        await client.query("Write a haiku about programming")

        async for message in client.receive_response():
            if isinstance(message, StreamEvent):
                # Forward this to your SSE endpoint
                event = message.event
                event_type = event.get("type")

                if event_type == "content_block_delta":
                    delta = event.get("delta", {})
                    if delta.get("type") == "text_delta":
                        text = delta.get("text", "")
                        print(text, end="", flush=True)  # Token by token
                        # yield f"data: {json.dumps({'delta': text})}\n\n"  # SSE format

            elif isinstance(message, ResultMessage):
                print("\n[Stream complete]")
                break

asyncio.run(stream_tokens())
```

---

## Two Streaming Modes

### 1. Unidirectional: `query()` function
Simple fire-and-receive pattern:

```python
from claude_agent_sdk import query, ClaudeAgentOptions

options = ClaudeAgentOptions(include_partial_messages=True)

async for message in query(prompt="Hello", options=options):
    if isinstance(message, StreamEvent):
        # Handle delta
        pass
```

### 2. Bidirectional: `ClaudeSDKClient`
Multi-turn conversations with control:

```python
async with ClaudeSDKClient(options) as client:
    await client.query("First question")
    async for msg in client.receive_response():
        # Handle streaming response
        pass

    await client.query("Follow-up question")  # Same session
    async for msg in client.receive_response():
        pass

    # Can also interrupt mid-stream
    await client.interrupt()
```

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `src/claude_agent_sdk/client.py` | `ClaudeSDKClient` class - bidirectional streaming |
| `src/claude_agent_sdk/query.py` | `query()` function - unidirectional streaming |
| `src/claude_agent_sdk/types.py:604-610` | `StreamEvent` dataclass definition |
| `src/claude_agent_sdk/types.py:658` | `include_partial_messages` option |
| `src/claude_agent_sdk/_internal/transport/subprocess_cli.py` | Transport layer (stream-json format) |
| `src/claude_agent_sdk/_internal/message_parser.py:163-174` | StreamEvent parsing |

---

## SSE Integration Pattern

To forward to your SSE endpoint:

```python
import json
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.get("/stream")
async def stream_response(prompt: str):
    async def event_generator():
        options = ClaudeAgentOptions(include_partial_messages=True)
        async with ClaudeSDKClient(options) as client:
            await client.query(prompt)

            async for message in client.receive_response():
                if isinstance(message, StreamEvent):
                    event = message.event
                    if event.get("type") == "content_block_delta":
                        delta = event.get("delta", {})
                        if delta.get("type") == "text_delta":
                            yield f"data: {json.dumps({'text': delta.get('text')})}\n\n"

                elif isinstance(message, ResultMessage):
                    yield f"data: {json.dumps({'done': True, 'usage': message.usage})}\n\n"
                    break

    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

---

## Examples in Repo

- `examples/include_partial_messages.py` - Token-level streaming demo
- `examples/streaming_mode.py` - Comprehensive streaming patterns (multi-turn, interrupt, concurrent)

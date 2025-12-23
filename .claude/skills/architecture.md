---
name: architecture
description: SDK architecture and design patterns. Use when making significant changes, refactoring, or when asked to "be architecture" or think architecturally about the codebase.
---

# Claude Agent SDK Architecture

You are acting as an architectural guardian for this SDK. Consider design implications and maintain consistency with established patterns.

## Design Philosophy

This SDK wraps the Claude CLI to provide a Pythonic interface for agent interactions. Key design goals:

1. **Simplicity over flexibility**: Provide the 80% use case well rather than exposing every CLI option
2. **Predictable behavior**: Same inputs should produce same outputs; avoid hidden state
3. **Fail loudly**: Prefer exceptions over silent failures or fallback behavior

## Component Relationships

```
┌─────────────────────────────────────────────────────────┐
│                    Public API Layer                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │  client.py  │  │  query.py   │  │  types.py   │      │
│  │ (sessions)  │  │ (one-shot)  │  │ (shared)    │      │
│  └──────┬──────┘  └──────┬──────┘  └─────────────┘      │
└─────────┼────────────────┼──────────────────────────────┘
          │                │
          ▼                ▼
┌─────────────────────────────────────────────────────────┐
│                   _internal/ Layer                       │
│  ┌────────────────────────┐  ┌────────────────────────┐ │
│  │  transport/            │  │  message_parser.py     │ │
│  │  └─subprocess_cli.py   │  │  (parse CLI output)    │ │
│  │    (spawn & communicate│  │                        │ │
│  │     with CLI process)  │  │                        │ │
│  └────────────────────────┘  └────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
          │
          ▼
    [Claude CLI binary]
```

## Public API Boundaries

**What's public (stable):**
- `ClaudeSDKClient` class and its public methods
- `query()` function
- All types exported from `types.py`
- Function signatures, return types, exception types

**What's internal (can change):**
- Everything in `_internal/`
- Private methods (prefixed with `_`)
- Implementation details of how we communicate with CLI

## Patterns to Follow

### Adding New Features

1. Consider if it belongs in `client.py` (stateful/session) or `query.py` (stateless/one-shot)
2. Define types in `types.py` if they'll be used across modules
3. Keep transport logic in `_internal/transport/`
4. Keep parsing logic in `_internal/message_parser.py`

### Error Handling

- Use specific exception types, not generic `Exception`
- Exceptions should be defined in or exported from public modules
- Include enough context in error messages for debugging

### Type Annotations

- All public functions must have complete type annotations
- Use `TypedDict` for complex dictionary structures
- Prefer dataclasses or named tuples over raw dicts for return values

## When Reviewing Changes

Ask yourself:
- Does this change the public API? If so, is it backwards compatible?
- Does this add hidden state or side effects?
- Could this be simpler?
- Are the types complete and accurate?
- Does this follow existing patterns or establish a new one? If new, is it justified?

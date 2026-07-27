# 4. Thinking Mode & Tool Calls

Kimi K3 was designed as an agentic model from the ground up. Its thinking mode and tool-call patterns differ from both OpenAI and Anthropic conventions.

## Thinking is Always On

Kimi K3 **always has thinking enabled** — there is no non-thinking mode. Every response includes `reasoning_content` in addition to `content`. [CERTAINTY: HIGH]

### Reasoning Effort Levels

Configure thinking depth via the top-level `reasoning_effort` field:

| Level | Behavior | Use Case |
|-------|----------|----------|
| `"low"` | Minimal thinking, faster responses | Simple Q&A, classification, translation |
| `"high"` | Moderate thinking | Standard coding tasks, data analysis |
| `"max"` (default) | Full reasoning chain | Complex debugging, architecture design, multi-step agents |

```python
response = client.chat.completions.create(
    model="kimi-k3",
    messages=[{"role": "user", "content": "Refactor this 500-line module"}],
    reasoning_effort="max",
    max_tokens=4096
)
```

[CERTAINTY: HIGH — from official documentation]

## Preserved Thinking History (CRITICAL)

This is the most important difference from other models. Kimi K3 uses **preserved thinking history mode** — for multi-turn conversations, the complete assistant message (including `reasoning_content` and `tool_calls`) must be passed back as-is.

### Correct Pattern

```python
import openai

def chat_with_preserved_thinking(client: openai.OpenAI, model_name: str):
    messages = [
        {
            "role": "user",
            "content": "Tell me three random numbers."
        },
        {
            "role": "assistant",
            "reasoning_content": "I'll start by listing five numbers: 473, 921, 235, 215, 222, and I'll tell you the first three.",
            "content": "473, 921, 235"
        },
        {
            "role": "user",
            "content": "What are the other two numbers you have in mind?"
        }
    ]

    response = client.chat.completions.create(
        model=model_name,
        messages=messages,
        stream=False,
        max_tokens=4096,
        reasoning_effort="max",
    )
    # The assistant should mention 215 and 222 from the prior reasoning_content
    print(f"response: {response.choices[0].message.reasoning}")
    return response.choices[0].message.content
```

[CERTAINTY: HIGH — code directly from the official model card]

### Wrong Pattern (DON'T DO THIS)

```python
# BROKEN: Dropping reasoning_content breaks Kimi K3's context continuity
messages.append({
    "role": "assistant",
    "content": response.choices[0].message.content  # Missing reasoning_content!
})
```

**Why this matters:** Kimi K3 uses its previous reasoning chain to maintain context. Dropping `reasoning_content` is equivalent to amnesia — the model loses track of its own thought process and degrades significantly on follow-up turns. [CERTAINTY: HIGH]

## Tool Calls

Kimi K3 supports standard OpenAI-compatible tool calling via the `tools` array:

```python
tools = [{
    "type": "function",
    "function": {
        "name": "search_codebase",
        "description": "Search the codebase for a pattern",
        "parameters": {
            "type": "object",
            "properties": {
                "query": {"type": "string"},
                "file_pattern": {"type": "string"}
            },
            "required": ["query"]
        }
    }
}]

response = client.chat.completions.create(
    model="kimi-k3",
    messages=messages,
    tools=tools,
    reasoning_effort="max"
)
```

**Tool call preservation:** When Kimi K3 returns `tool_calls`, you must include the full assistant message (with `reasoning_content` + `tool_calls`) AND the tool result in the next turn:

```python
# After receiving a tool call
assistant_msg = response.choices[0].message
messages.append(assistant_msg)  # Preserves reasoning_content + tool_calls

# Execute the tool
tool_result = execute_tool(assistant_msg.tool_calls[0])

# Append the tool result
messages.append({
    "role": "tool",
    "tool_call_id": assistant_msg.tool_calls[0].id,
    "content": tool_result
})
```

## Additional Features

The Kimi K3 Quickstart covers additional capabilities not detailed in the model card:

- **Vision input:** Pass images via standard `image_url` content blocks
- **Structured output:** JSON mode for deterministic parsing
- **Partial mode:** Stream partial responses for incremental UI updates
- **Dynamic tool loading:** Load tools at runtime without reinitializing
- **Context caching:** Cache the 1M-token context for repeated queries

[CERTAINTY: MEDIUM — mentioned in model card as available features; consult the Quickstart for exact API]

## Pitfalls

- **Always include `reasoning_content` in multi-turn.** Dropping it causes context amnesia.
- **`reasoning_effort` is a top-level field**, not inside `messages`. Setting it inside a message dict will be silently ignored.
- **Tool calls require preserved history** — the same `reasoning_content` rule applies to tool-call turns.
- **Streaming vs non-streaming:** The preserved thinking pattern works with both. For streaming, accumulate the full message before appending to history.

## Sources

- Official model card (Model Usage section): https://huggingface.co/moonshotai/Kimi-K3
- Kimi K3 Quickstart: https://platform.kimi.ai/docs
- Thinking Effort documentation: linked from model card

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://platform.kimi.ai/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://platform.kimi.ai/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Reasoning Effort

> Use `reasoning_effort` values `low`, `high`, and `max` to balance Kimi K3.1 Pro reasoning depth, latency, and token usage.

Kimi K3.1 Pro always reasons and configures **reasoning effort** with the top-level `reasoning_effort` request field. It supports `"low"`, `"high"`, and `"max"`, with `"max"` as the default.

## Set the reasoning effort

Set `reasoning_effort` at the top level of the Chat Completions request:

```json theme={null}
{
  "model": "kimi-k3.1-pro",
  "messages": [{"role": "user", "content": "Derive the general formula for this sequence: 1, 4, 9, 25, 64, ..."}],
  "reasoning_effort": "high"
}
```

When migrating from K2.x to `kimi-k3.1-pro`, remove the K2.x `thinking` configuration and use top-level `reasoning_effort` as needed.

> [tab] curl
>
> ```bash theme={null}
> $ curl https://api.moonshot.ai/v1/chat/completions \
>     -H "Content-Type: application/json" \
>     -H "Authorization: Bearer $MOONSHOT_API_KEY" \
>     -d '{
>         "model": "kimi-k3.1-pro",
>         "messages": [
>             {
>                 "role": "user",
>                 "content": "Derive the general formula for this sequence: 1, 4, 9, 25, 64, ..."
>             }
>         ],
>         "reasoning_effort": "high"
>     }'
> ```

> [tab] python
>
> ```python theme={null}
> import os
> from openai import OpenAI
>
> client = OpenAI(
>     api_key=os.environ["MOONSHOT_API_KEY"],
>     base_url="https://api.moonshot.ai/v1",
> )
>
> completion = client.chat.completions.create(
>     model="kimi-k3.1-pro",
>     messages=[
>         {"role": "user", "content": "Derive the general formula for this sequence: 1, 4, 9, 25, 64, ..."},
>     ],
>     reasoning_effort="high",
> )
>
> message = completion.choices[0].message
> if hasattr(message, "reasoning_content"):
>     print(getattr(message, "reasoning_content"))
> print(message.content)
> ```

## Fields

| Field | Type | Required | Description |
| - | - | - | - |
| `reasoning_effort` | string | No | K3's top-level reasoning-effort field; supports `"low"`, `"high"`, and `"max"`, with `"max"` as the default. |

For multi-turn conversations and tool calls, K3 requires the complete assistant message returned by the API to be passed back to `messages` as-is, including `reasoning_content` and `tool_calls`.

## Related reading

* [Kimi API Tool Calling Best Practices](tool-calling-best-practices.md): reasoning-effort configuration guidance for tool-calling scenarios
* [Thinking Mode](use-thinking-models.md): per-model thinking behavior and Preserved Thinking
* [Model Parameter Reference](../api/models-overview.md): parameter differences across models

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

# Dynamically Loaded Tools

> Append tool definitions to Kimi conversations on demand to reduce token usage, improve tool selection, and preserve prefix caching.

When your application needs a large number of tools, declaring all of them up front in the top-level `tools` field of every request leads to **Tool Definition Bloat**: every request carries the descriptions and parameter schemas of all tools, driving up token usage, and the more candidate tools there are, the more likely the model picks the wrong tool or constructs invalid call arguments.

Dynamically Loaded Tools let you **inject tools on demand** during a conversation: start with only a few core tools, and insert additional tools into `messages` when the conversation actually needs them, which reduces token usage and improves tool-selection accuracy at the same time. Because tool declarations are only ever **appended** to the end of `messages`, the existing conversation prefix stays unchanged, so dynamic loading does not break the prefix cache you have already built up and can be combined with [Context Caching](context-caching.md) to further reduce cost and latency. For the reasoning behind this design (lazy loading, tool registry) and combined practices, see [Kimi API Tool Calling Best Practices](tool-calling-best-practices.md).

![Dynamically loaded tools at a glance: fetch only the tools you need, when you need them](https://mintcdn.com/moonshotai/shUqCColwVByinAO/assets/pics/dynamically-loaded-tools.jpg?fit=max\&auto=format\&n=shUqCColwVByinAO\&q=85\&s=a48a51647477d774f628a4516e299aa5)

## Inject tool declarations into messages

Insert a message with `role` set to `system` into `messages`, and declare the tools to load through that message's `tools` field. The declaration format is identical to the top-level `tools` field of the request, and must contain the **complete** tool definition (`name`, `description`, `parameters`):

```json theme={null}
{
  "messages": [
    {
      "role": "system",
      "content": "You are Kimi, an AI assistant developed by Moonshot AI.\nYou are capable of a wide range of tasks, including:\n📝 Q&A & Explanation – Answer all kinds of questions, ranging from scientific knowledge to daily life matters\n✍️ Writing Assistance – Draft essays, emails and reports, or polish your written text\n💻 Coding Support – Write and debug code, and explain technical concepts\n🔍 Analysis & Summarization – Process lengthy documents, extract key points and analyze data\n🌍 Translation – Support mutual translation between multiple languages\n💡 Brainstorming – Help you expand ideas and generate creative inspirations\nYou also accept extremely long context inputs, making you ideal for users who need analysis or summaries of lengthy documents."
    },
    {
      "role": "user",
      "content": "Calculate fuel consumption."
    },
    {
      "role": "system",
      "tools": [
        {
          "type": "function",
          "function": {
            "name": "Calculator",
            "description": "A calculator that evaluates a single arithmetic expression",
            "parameters": {
              "type": "object",
              "properties": {
                "expr": {
                  "type": "string",
                  "description": "An arithmetic expression in JavaScript syntax; supports basic arithmetic, exponentiation, logarithms, and trigonometric functions"
                }
              },
              "required": ["expr"]
            }
          }
        }
      ]
    }
  ]
}
```

A few things to know:

* A `system` message carrying `tools` has the **same standing as ordinary input messages**: the tools become visible to the model starting from the position where the message appears in the `messages` list;
* Dynamically loaded tools **coexist** with the global tools declared in the top-level `tools` field, and the model can see both;
* A dynamically injected tool declaration must be a **complete** tool definition; you cannot pass only a tool name or reference a tool already declared globally.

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
>                 "role": "system",
>                 "content": "You are Kimi, an AI assistant developed by Moonshot AI.\nYou are capable of a wide range of tasks, including:\n📝 Q&A & Explanation – Answer all kinds of questions, ranging from scientific knowledge to daily life matters\n✍️ Writing Assistance – Draft essays, emails and reports, or polish your written text\n💻 Coding Support – Write and debug code, and explain technical concepts\n🔍 Analysis & Summarization – Process lengthy documents, extract key points and analyze data\n🌍 Translation – Support mutual translation between multiple languages\n💡 Brainstorming – Help you expand ideas and generate creative inspirations\nYou also accept extremely long context inputs, making you ideal for users who need analysis or summaries of lengthy documents."
>             },
>             {
>                 "role": "user",
>                 "content": "Help me compute 23 * 47."
>             },
>             {
>                 "role": "system",
>                 "tools": [
>                     {
>                         "type": "function",
>                         "function": {
>                             "name": "Calculator",
>                             "description": "A calculator that evaluates a single arithmetic expression",
>                             "parameters": {
>                                 "type": "object",
>                                 "properties": {
>                                     "expr": {
>                                         "type": "string",
>                                         "description": "An arithmetic expression in JavaScript syntax; supports basic arithmetic, exponentiation, logarithms, and trigonometric functions"
>                                     }
>                                 },
>                                 "required": ["expr"]
>                             }
>                         }
>                     }
>                 ]
>             }
>         ]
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
>         {"role": "system", "content": "You are Kimi, an AI assistant developed by Moonshot AI.\nYou are capable of a wide range of tasks, including:\n📝 Q&A & Explanation – Answer all kinds of questions, ranging from scientific knowledge to daily life matters\n✍️ Writing Assistance – Draft essays, emails and reports, or polish your written text\n💻 Coding Support – Write and debug code, and explain technical concepts\n🔍 Analysis & Summarization – Process lengthy documents, extract key points and analyze data\n🌍 Translation – Support mutual translation between multiple languages\n💡 Brainstorming – Help you expand ideas and generate creative inspirations\nYou also accept extremely long context inputs, making you ideal for users who need analysis or summaries of lengthy documents."},
>         {"role": "user", "content": "Help me compute 23 * 47."},
>         # Dynamically load tools: insert a system message carrying a tools field
>         {
>             "role": "system",
>             "tools": [
>                 {
>                     "type": "function",
>                     "function": {
>                         "name": "Calculator",
>                         "description": "A calculator that evaluates a single arithmetic expression",
>                         "parameters": {
>                             "type": "object",
>                             "properties": {
>                                 "expr": {
>                                     "type": "string",
>                                     "description": "An arithmetic expression in JavaScript syntax; supports basic arithmetic, exponentiation, logarithms, and trigonometric functions",
>                                 }
>                             },
>                             "required": ["expr"],
>                         },
>                     },
>                 }
>             ],
>         },
>     ],
> )
>
> print(completion.choices[0].message.tool_calls)
> ```

## Implementing tool search with dynamic loading

There is no dedicated tool search API. If you have a large tool inventory, your backend can implement a `search_tools` function to retrieve candidate tools by keyword during the conversation, and then inject the full declarations of matching tools into `messages` via a `system` message. No matter how large the total tool inventory is, each request then only carries a handful of tool declarations, keeping both the context window and the model's selection pressure under control.

For the complete retrieval workflow, including how to force first-turn retrieval with `tool_choice: "required"` and how to set `reasoning_effort`, see [Kimi API Tool Calling Best Practices](tool-calling-best-practices.md).

## Impact on context caching

Dynamically loaded tools can be combined with [Context Caching](context-caching.md). Context caching works by prefix matching: only the leading portion of the current request that is identical to a previous request can hit the cache, and any change within the prefix invalidates the cache from that point onward. How you inject tool declarations therefore directly determines your cache hit rate. Follow these principles to keep a high hit rate while loading tools on demand:

* **Append, never insert**: always append new tool declarations to the end of `messages`. The existing prefix stays unchanged and the established cache is unaffected. Inserting or modifying any message in the middle of the conversation (including an already injected tool declaration) invalidates the cache from that point onward;
* **Keep injected declarations**: dynamic tool declarations apply per request and are not retained by the server. We recommend carrying previously loaded declarations unchanged in subsequent requests, as this keeps the tools available and preserves a stable prefix for consistent cache hits; you may, however, adjust this behavior according to your business requirements. If a declaration is omitted, it ceases to apply, and the model cannot invoke that tool unless it is declared elsewhere. In addition, because `messages` has changed, the prefix following that point may no longer hit the cache;
* **Pin core tools at the top level and leave them unchanged**: declare the tools you need every turn as global tools in the top-level `tools` field, and keep them unchanged afterwards. Top-level global tool declarations do not affect cache hits, so keeping them stable preserves the effectiveness of the prefix cache. Use dynamic injection only for on-demand tools.

| Operation | Effect on the prefix cache |
| :- | :- |
| Appending a tool declaration at the end of `messages` | Existing prefix cache unaffected |
| Carrying previously injected declarations unchanged | Prefix remains stable, sustaining cache hits |
| Deleting or modifying a message mid-conversation, or inserting a new declaration mid-conversation | Cache after the point of change may be invalidated |
| Declaring global tools in the top-level `tools` field | Cache hits unaffected |

Note that the cache is stored in blocks: any partial block that does not fill a whole block cannot be written to the cache and is billed as a cache miss. See [Context Caching](context-caching.md) for details.

## Notes

* Dynamic tool declarations use **exactly the same format** as global `tools` declarations, so you maintain a single schema and migration stays cheap;
* A `system` message carrying `tools` also consumes context length, so only inject the tools the current conversation genuinely needs;
* K2-series models (`kimi-k2.6`, `kimi-k2.7-code`, etc., scheduled for full deprecation by the end of December 2026) do not support dynamically loaded tools; requests on these models fail with a `tokenization failed` error. K3 and later models support this capability;
* A `system` message carrying `tools` must not also carry a `content` field, otherwise the request fails with a 400 error (`cannot be used with content`); with the OpenAI SDK you can pass the `tools` field through directly in `messages`, with no `extra_body` needed.

## Related reading

* [Kimi API Tool Calling Best Practices](tool-calling-best-practices.md): combined practices for dynamic loading, tool\_choice, and reasoning effort
* [Tool Choice](use-tool-choice.md): constrain the model's tool-calling behavior with `tool_choice`
* [Use Kimi API for Tool Calls](use-kimi-api-to-complete-tool-calls.md): the complete tool-calling workflow and examples
* [Model Parameter Reference](../api/models-overview.md): per-model support for parameters such as `tool_choice`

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

# Hosted Agents Pricing

> Review Kimi Hosted Agents sandbox, model inference, and plugin pricing.

Kimi Hosted Agents costs consist of cloud sandbox usage, model inference, and plugins, billed by runtime, model token usage, and plugin request count respectively:

**Total cost = Sandbox runtime (hours) × \$0.02/hour + Model inference costs + Σ(Plugin requests × Plugin unit price)**

## Sandbox Pricing

Each Kimi Hosted Agents session runs in an isolated cloud sandbox, and sandbox usage is billed by runtime.

<table>
  <thead>
    <tr />
  </thead>

  <tbody />
</table>

## Model Inference Pricing

Model token consumption during Hosted Agents execution is billed at the selected model's inference price. See [Model Pricing](chat.md) for details.

## Plugin Pricing

After plugins are attached to an agent, plugin usage is billed by request count. The table below groups plugins by price per request:

<table>
  <thead>
    <tr />
  </thead>

  <tbody />
</table>

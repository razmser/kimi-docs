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

# Configure ModelScope MCP Server in Playground

> Sync and enable ModelScope-hosted MCP services in Kimi Playground so models can call your configured tools.

Through an official partnership between the Kimi API Platform and ModelScope, you can sync all hosted MCP service configurations under your ModelScope account into Kimi Playground with a single API token. Follow this page when you want models in Playground to call MCP tools.

## Sync ModelScope-Hosted MCP Services

Log in to Kimi Playground ([https://platform.kimi.ai/playground](https://platform.kimi.ai/playground)) and make sure you can have basic conversations with `kimi-k3.1-pro`.

MCP services are added in "MCP Server Settings", where ModelScope is selected as the default MCP service provider. If you haven't used the ModelScope MCP marketplace before, first refer to the [ModelScope official documentation](https://modelscope.cn/mcp/kimi-playground) to select and host your MCP services; you can also discover numerous MCP servers in the ModelScope community.

### Open MCP Server Settings

Click the configuration button to open "MCP Server Settings":

![mcp-server-setting](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/config-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=698d460d6b8f4bfcf7ae4e370b10fa08)

### Enter Your ModelScope API Token and Sync

In the panel that appears, choose to sync with the external platform:

![syc](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/syc-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=f2a2d3477ec9438b9756234bf4fc327f)

You can obtain the API token from the [ModelScope Homepage - Access Token](https://modelscope.cn/my/myaccesstoken) page:

![keys](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/get-keys-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=63b9ba39f0f7169a6e1c4bf5084ababe)

Paste the token into the field in Step 3 and click "Start Sync":

![start-syc](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/start-syc-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=186f9650a2485d22afa8a22da4764232)

Once syncing completes, all configured and connected ModelScope Hosted MCP services appear in the available MCP services list in Kimi Playground:

![mcp-list](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/mcp-list-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=d4b27ecfeaabffb6eec332586fc25911)

### Incrementally Sync MCP Services

If you later add or remove hosted MCP services in the ModelScope MCP marketplace, click the sync button in "Settings - MCP Server - Sync Server" to perform an incremental update:

![add-mcp](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/add-mcp-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=a11227134a055c1301c855af7d8a9dfe)

## Enable MCP Services in a Conversation

After syncing, the imported "MCP Services List" appears on the left side of the Kimi Playground page. Multi-select and enable the MCP services you want to use in the current conversation:

![manage-mcp](https://mintcdn.com/moonshotai/dink2O4VJx7ks4ld/assets/pics/modelscope/manage-mcp-en.png?fit=max\&auto=format\&n=dink2O4VJx7ks4ld\&q=85\&s=542cb613831a37e780deeeaaeb2fa3b2)

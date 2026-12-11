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

# What is Zero Data Retention (ZDR)?

> Learn about Zero Data Retention (ZDR), the data protection mode available to enterprise customers on the Kimi Open Platform.

Zero Data Retention (ZDR) is a data protection mode available to enterprise customers on the Kimi Open Platform. When ZDR is enabled, your request content is processed only while the response is being generated and is deleted as soon as the response is returned. We do not retain this content, except where required by applicable laws and regulations.

## Data processing under ZDR

* **Prompts**: Used only for the current inference request and deleted after the response is returned.
* **Model responses**: Deleted after they are returned and not retained.
* **Model training**: Enterprise customer data is not used to train models.

> By default, the Kimi Open Platform does not use enterprise customer data to train models. ZDR further extends this protection by eliminating content retention.

## Security

ZDR changes only how content is retained; it does not change the platform's usage policies. Automated safeguards, including content safety reviews, continue to apply to all traffic. If we identify abusive behavior, we may take action under our usage policies, including terminating ZDR service.

## Who can enable ZDR?

ZDR is available on request to enterprise customers. If your business handles sensitive data or operates in an industry with data-retention requirements, contact our sales team to request an evaluation.

## Frequently asked questions

### Does ZDR change how I use the API?

No. ZDR is a server-side data-processing policy. The API, parameters, and billing remain unchanged.

### Can I still troubleshoot issues with ZDR enabled?

The platform does not retain request content, so we cannot trace the content of an individual request after the fact. Retain request logs in your own systems for troubleshooting.

### Does ZDR apply to all data types?

No. Please note the following exceptions:

1. **Batch Job service**: The [Batch API](use-batch-api.md) does not support ZDR for batch jobs.
2. **Directly uploaded images and videos**: ZDR cannot be guaranteed for images or videos submitted directly through the [File Upload API](../api/files-upload.md).
3. **Kimi Hosted Agents**: ZDR cannot be guaranteed for data processed with [Kimi Hosted Agents](../hosted-agents/quickstart.md).
4. **Operational data**: Operational data, such as security logs and [billing records](account-and-payments.md), is outside the scope of zero data retention.
5. **Third-party services**: Data processed by third-party models, [connectors](../hosted-agents/mcp.md), or [plugins](../hosted-agents/plugins.md) is not covered by this ZDR policy.

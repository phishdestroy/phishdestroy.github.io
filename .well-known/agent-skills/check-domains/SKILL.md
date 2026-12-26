---
name: check-domains
description: Check up to 25 domains against PhishDestroy in one call and report each record status with its date and report link, without treating a missing record as safe.
---

# Check domains

Call the tool `lookup_domains` on the PhishDestroy MCP server `https://phishdestroy.io/api/mcp.php` (Streamable HTTP, no authentication). Plain HTTP works too: POST this body with `Content-Type: application/json`.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup_domains","arguments":{"domains":["example.com","example.org"]}}}
```

- Up to 25 domains per call. URLs, Unicode names and defanged `[.]` input are accepted; only the host is used.
- `listed`: in the PhishDestroy list, with `first_recorded_at`, `takedown_confirmed` and `report_url`.
- `not_found`: PhishDestroy has no record. It is not a safety verdict.
- `removed` and `withdrawn`: taken out after review.
- For a listed domain, call `get_domain_report` with `{"domain": "…", "detail": "summary"}` for third-party verdicts with dates, availability and evidence links.
- Quote timestamps and cite `report_url`. Answer schema: `https://phishdestroy.io/api/schemas/domain-lookup.v1.json`.

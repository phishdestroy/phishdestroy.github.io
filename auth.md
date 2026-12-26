---
version: "1"
type: "none"
audience: "ai-agents"
identity_types_supported: ["public", "anonymous"]
register_uri: null
claim_uri: null
revocation_uri: null
skill: "https://phishdestroy.github.io/auth.md"
---

# auth.md — PhishDestroy GitHub Pages Agent Access

`phishdestroy.github.io` hosts PhishDestroy's public open-source forensics tools (`PDFWitness v2.0`, `TgWitness`), free phishing domain blocklists (`Destroylist`), and public abuse-evidence archives.

## Agent Audience

This file is intended for autonomous AI agents, LLM crawlers, WebMCP browsers, and MCP/A2A clients accessing PhishDestroy's GitHub Pages surface.

## Agent Registration & Authentication

**No registration, API key, OAuth client, or bearer token is required.**

- **Identity model:** `anonymous` / `public`. All pages, `llms.txt` indexes, `SKILL.md` guides, and static JSON/IOC feeds are read-only and publicly accessible without credentials.
- **Interactive offline tools:** `PDFWitness v2.0` (`/taylor-wessing-data-breach-toolkit/`) runs 100% locally in browser memory under `Content-Security-Policy: connect-src 'none'` and exposes read-only offline WebMCP tools directly in the browser.
- **Live CTI MCP & A2A services:** Programmatic queries against PhishDestroy's live threat-intelligence platform are served anonymously at `https://phishdestroy.io/api/mcp.php` (MCP Streamable HTTP) and `https://phishdestroy.io/api/a2a.php` (A2A JSON-RPC); see [https://phishdestroy.io/auth.md](https://phishdestroy.io/auth.md).

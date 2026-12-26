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

# auth.md — PhishDestroy GitHub Pages Agent Authentication

`phishdestroy.github.io` hosts PhishDestroy's open-source forensics tools (`PDFWitness v2.0`, `TgWitness`), free phishing domain blocklists (`Destroylist`), and public registrar-abuse evidence archives. This document tells AI agents how to authenticate with, and if necessary register for, PhishDestroy GitHub Pages resources. **Short version: no registration and no credentials are required** — every public page, tool, and feed is anonymous, read-only, and open.

## Agent Audience

This file is for autonomous AI agents, LLM crawlers, WebMCP browsers, and MCP / A2A clients accessing PhishDestroy's GitHub Pages surface and linked threat-intelligence tools.

## Agent Registration

**No registration is required.** PhishDestroy does not issue API keys, OAuth client IDs, or bearer tokens for `phishdestroy.github.io`.

- **Identity model:** `anonymous`. Agents access all static resources, `llms.txt` indexes, `SKILL.md` guides, and offline WebMCP tools directly with no prior handshake, provisioning step, or onboarding.
- **`register_uri` / `claim_uri`:** `https://phishdestroy.io/.well-known/agent-register` — machine-readable descriptor of PhishDestroy's anonymous access policy. Registration is **not required**.
- **Credential types:** none (`anonymous.credential_types_supported: ["none"]`). No credentials are issued.
- **Revocation:** not applicable (`revocation_uri: null`) — there are no credentials to revoke.

## Authentication Type

**None.** All public pages, `llms.txt` documents, `SKILL.md` artifacts, and offline browser workbenches are freely accessible without registration, API keys, or tokens.

## Access

Agents may access all read-only resources directly:

- `GET /llms.txt` — index of PhishDestroy GitHub Pages projects
- `GET /taylor-wessing-data-breach-toolkit/` — PDFWitness v2.0 offline browser workbench (WebMCP-enabled, `CSP connect-src 'none'`)
- `GET /taylor-wessing-data-breach-toolkit/llms.txt` — PDFWitness v2.0 concise machine-readable reference
- `GET /taylor-wessing-data-breach-toolkit/llms-full.txt` — PDFWitness v2.0 complete CVE & forensic benchmark reference
- `GET /.well-known/agent-skills/index.json` — verified `SKILL.md` discovery index
- `GET /.well-known/ai-catalog.json` — Agentic Resource Discovery (ARD) catalog
- `POST https://phishdestroy.io/api/mcp.php` — live read-only PhishDestroy CTI MCP server (anonymous)
- `POST https://phishdestroy.io/api/a2a.php` — live read-only PhishDestroy CTI A2A agent (anonymous)

## Elevated or Non-Public Access

There is no self-serve registration on `phishdestroy.github.io`. For higher API rate limits or non-public datasets on `phishdestroy.io`, see [https://phishdestroy.io/auth.md](https://phishdestroy.io/auth.md) or email **abuse@phishdestroy.io**.

## Contact

abuse@phishdestroy.io — security reports, dataset inquiries, or abuse coordination.

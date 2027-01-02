# Security Policy

**EZ Meals** is operated by **JDE Technical Services LLC**. This document summarizes the security architecture of the hosted EZ Meals MCP server (`https://mcp.ezmealsplan.com/mcp`) and how to report vulnerabilities.

## Authentication & Authorization

- **OAuth 2.1:** All MCP requests authenticate using OAuth 2.1 Bearer JWTs verified server-side on every request.
- **RFC 9728 Protected Resource Metadata:** Clients discover authorization metadata automatically at `https://mcp.ezmealsplan.com/.well-known/oauth-protected-resource` with supported scopes `openid`, `profile`, `email`, `public_metadata`, and `offline_access`.
- **No Local API Keys or Secrets:** Users never generate, copy, or store static API keys on their local machine. Access can be revoked at any time from your EZ Meals account or your AI client's connected apps settings.

## Household Data Isolation & Guardrails

- **Strict Per-Household Scoping:** Every tool call and resource read resolves the authenticated user's active household on the server and enforces household ownership checks across recipes, meal plans, Kitchen Playbook settings, and shopping lists.
- **Consent-Based Preference Updates:** Server instructions direct connected assistants to ask for explicit user confirmation before saving recurring brand or store preferences to your Kitchen Playbook.
- **No Permanent Recipe or Account Deletions via MCP:** The MCP server intentionally does not expose tools to delete recipes, delete user accounts, delete households, remove household members, or modify billing. Those permanent actions can only be performed directly inside the authenticated EZ Meals web or mobile app.
- **Public URL Validation:** The `import_recipe_from_url` tool strictly validates `http`/`https` schemes and blocks local, loopback, link-local, and private network addresses.
- **Encrypted Transport:** All traffic between MCP clients, the authorization server, and `mcp.ezmealsplan.com` is encrypted in transit over HTTPS/TLS.

## Reporting a Vulnerability

If you discover a security issue or suspect unauthorized access involving EZ Meals or the EZ Meals MCP server, please report it responsibly by emailing:

**Email:** [admin@ezmealsplan.com](mailto:admin@ezmealsplan.com)

Please include a clear description of the issue, steps to reproduce (if applicable), and any relevant timestamps or request context. Do not publicly disclose vulnerabilities until we have had a reasonable opportunity to investigate and resolve them.

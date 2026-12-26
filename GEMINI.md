# DocKernel Extension for Google Gemini CLI

You have access to the **DocKernel Technical Documentation OS** remote MCP server (`https://dockernel.techwrittech.com/api/mcp`), which operates with **0-day stateless execution** (no payloads, source code, or prompts are stored).

## Available Read-Only Tools

1. `ask_docs` — Query verified DocKernel documentation with grounded citations (`question`, optional `wsSlug`).
2. `audit_doc_plan` — Audit a product roadmap, RFC, or legacy documentation text for missing sections and compliance gaps (`docText`, optional `wsSlug`).
3. `get_attestation` — Retrieve cryptographic SHA-256 documentation proof attestation for a workspace (optional `wsSlug`).
4. `list_industries_and_packspecs` — List DocKernel's 9 canonical industry pillars and 12 PackSpec documentation templates.
5. `verify_doc_standards` — Run stateless read-only structural and secret-hygiene lint verification on a Markdown/MDX snippet (`markdown`).

## Privacy & Safety Guidance

- Never paste live secrets, `.env` files, private keys, or unredacted customer PII/PHI into remote tool calls.
- All tools are read-only and stateless (`X-DocKernel-Retention: 0-days-stateless`).
- Full Privacy Policy & Data Retention Timelines: https://dockernel.techwrittech.com/privacy

# DocKernel — Google Gemini CLI Extension

[![Gemini CLI Extension](https://img.shields.io/badge/Gemini%20CLI-Extension-4285F4?logo=google)](https://geminicli.com/extensions)
[![Zero Retention MCP](https://img.shields.io/badge/MCP-0--Day%20Stateless-10B981)](https://dockernel.techwrittech.com/privacy)

Official Google Gemini CLI extension for **[DocKernel — Technical Documentation OS](https://dockernel.techwrittech.com)**.

Connects Gemini CLI directly to DocKernel's stateless, zero-retention MCP Streamable HTTP endpoint (`https://dockernel.techwrittech.com/api/mcp`) with **zero source code exposed** in this repository.

## Install

```bash
gemini extensions install https://github.com/ranganathpaveda-collab/dockernel-gemini-extension
```

## Included Read-Only Tools

| Tool | Description |
|---|---|
| `ask_docs` | Ask technical questions against verified DocKernel documentation |
| `audit_doc_plan` | Audit product roadmaps or legacy docs for documentation gaps & prioritized plans |
| `get_attestation` | Retrieve signed SHA-256 documentation proof attestations |
| `list_industries_and_packspecs` | List DocKernel's 9 canonical industries and 12 PackSpec templates |
| `verify_doc_standards` | Run stateless Markdown/MDX structural and secret-hygiene verification |

## Discovery & Compliance

- **MCP Streamable HTTP:** `https://dockernel.techwrittech.com/api/mcp`
- **Vertex AI / Gemini REST Bridge:** `https://dockernel.techwrittech.com/api/gemini-tools`
- **Google A2A Agent Card:** `https://dockernel.techwrittech.com/.well-known/agent.json`
- **OpenAPI 3.1 Spec:** `https://dockernel.techwrittech.com/.well-known/openapi-gemini.json`
- **Privacy & Data Retention Timelines (0-day stateless):** `https://dockernel.techwrittech.com/privacy`
- **AI Plugin Page:** `https://dockernel.techwrittech.com/ai-plugin`

## License

MIT — see [LICENSE](./LICENSE).

# `cell:ce.agent_directory@1.0.0` (`ce://agent-directory`)

Pure Blood `0.0.26` AI-Agent Capability & MCP Discovery Directory (`TRANA-CAP-CONTENT-1.0`).

- **URI:** `ce://agent-directory`
- **Engine:** `pure-blood-0.0.26` (16-worker concurrent HTTP/1.1, loopback-only)
- **Endpoints:** `GET /`, `GET /.well-known/ce-capability.json`, `GET /api/health`, `GET /api/trana/catalog`, `GET /api/agents/capabilities`, `GET /api/agents/mcp-tools`, `GET /api/verify-deny`, `POST /api/agents/capabilities/register`, `POST /api/agents/revoke`
- **Security:** `CE-SCOPE-20` default-deny capability gate, pure `ce://` URI enforcement, 10 secret-family rejection, 4 hardware passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` -> `ce://approve`).

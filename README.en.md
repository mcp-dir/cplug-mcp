# CPlug (ConnectPlug)

### CPlug (ConnectPlug) for Claude, Cursor and AI agents

ConnectPlug (CPlug) POS and ERP for restaurants, food service and retail, with the full official REST API v3 (api.connectplug.com.br), products and catalog, inventory, sales and orders, POS, finance, purchases, e-invoices and reports (P&L, statistics). Read and write. Pairs with the iFood MCP, CPlug aggregates iFood, Rappi and Uber Eats orders, and with the Banco MCP for reconciliation. Auth via the email and password of an API-enabled CPlug user.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/customize/connectors?modal=add-custom-connector&mcpName=CPlug%20(ConnectPlug)&mcpServerUrl=https%3A%2F%2Fapi.mcp.ai%2Fp_cplug)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+** → **Add custom connector** → name `CPlug (ConnectPlug)`, URL `https://api.mcp.ai/p_cplug`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=cplug&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jcGx1ZyJ9)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=cplug&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_cplug%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_cplug
```

---

## 1 tool

| Tool | Description |
|---|---|
| `search_tools` | Single entrypoint for MCP catalog. action=search returns available tools ordered by relevance. action=describe returns tool schema. action=invoke executes a tool by ID. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_cplug` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.

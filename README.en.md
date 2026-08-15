# Mandados de Prisão (CNJ)

### Mandados de Prisão (CNJ) for Claude, ChatGPT and AI agents

Checks for open arrest warrants in the CNJ national database for a person, from the CPF and name. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Mandados de Prisão (CNJ)`, URL `https://api.mcp.ai/p_mandados_prisao`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mandados_prisao&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9tYW5kYWRvc19wcmlzYW8ifQ==)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=mandados_prisao&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_mandados_prisao%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_mandados_prisao
```

---

## 1 tool

| Tool | Description |
|---|---|
| `mandados_prisao_consultar` | Verifica se há mandados de prisão em aberto no Banco Nacional do CNJ para uma pessoa, a partir do CPF e do nome. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_mandados_prisao` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.

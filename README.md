# CPlug (ConnectPlug)

### CPlug (ConnectPlug) para Claude, Cursor e agentes de IA

PDV e ERP da ConnectPlug (CPlug) para restaurantes, food service e varejo, com a API REST oficial v3 completa (api.connectplug.com.br), produtos e catálogo, estoque, vendas e pedidos, PDV, financeiro, compras, NF-e e relatórios (DRE, estatísticas). Consulta e operação. Combina com o iFood MCP, a CPlug centraliza os pedidos de iFood, Rappi e Uber Eats, e com o Banco MCP para conciliação. Autenticação por e-mail e senha do usuário com acesso à API (habilitado na conta CPlug).

- 📊 **1 ferramenta**
- 🔒 **Somente leitura**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/customize/connectors?modal=add-custom-connector&mcpName=CPlug%20(ConnectPlug)&mcpServerUrl=https%3A%2F%2Fapi.mcp.ai%2Fp_cplug)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **+** → **Adicionar conector personalizado** → cole **Nome** `CPlug (ConnectPlug)` e **URL** `https://api.mcp.ai/p_cplug`.

### Cursor

[➕ Instalar CPlug (ConnectPlug) no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=cplug&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jcGx1ZyJ9)

### VS Code (Copilot Chat)

[➕ Instalar CPlug (ConnectPlug) no VS Code](vscode:mcp/install?name=cplug&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_cplug%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_cplug
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Qual foi meu faturamento de vendas este mês?
Liste os produtos com estoque baixo
Mostre o DRE da loja no último trimestre
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `search_tools` | Single entrypoint for MCP catalog. action=search returns available tools ordered by relevance. action=describe returns tool schema. action=invoke executes a tool by ID. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Planos a partir do tier grátis. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: ConnectPlug, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_cplug`.


---

## Suporte

- 📧 [cplug@mcp.ai](mailto:cplug@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/cplug-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_cplug` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.

# Ferramentas

CPlug (ConnectPlug) expõe 1 ferramenta (todas somente leitura).

### 1. `search_tools`
**Input**: `action` (opcional), `query` (opcional), `min_score` (opcional), `force_reindex` (opcional), `queries` (opcional), `tool_id` (opcional), `arguments` (opcional)

Single entrypoint for MCP catalog. action=search returns available tools ordered by relevance. action=describe returns tool schema. action=invoke executes a tool by ID.

## Prompts de exemplo

```
Qual foi meu faturamento de vendas este mês?
Liste os produtos com estoque baixo
Mostre o DRE da loja no último trimestre
```

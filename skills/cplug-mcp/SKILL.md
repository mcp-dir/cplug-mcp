---
name: cplug-mcp
description: Skill da REST API do CPlug (ConnectPlug) na MCP.AI: 545 endpoints em /api/cplug. PDV e ERP da ConnectPlug (CPlug) para restaurantes, food service e varejo, com a API REST oficial v3 completa (api.connectplug.com.br), produtos e catálogo, estoque, vendas e pedidos, PDV, financeiro, compras, NF-e e relatórios (DRE, estatísticas). Consulta e operação. Combina com o iFood MCP, a CPlug centraliza os pedidos de iFood, Rappi e Uber Eats, e com o Banco MCP para conciliação. Autenticação por e-mail e senha do usuário com acesso à API (habilitado na conta CPlug). Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# CPlug (ConnectPlug) — REST API skill

Você tem acesso à **CPlug (ConnectPlug)** REST API na MCP.AI.

> PDV e ERP da ConnectPlug (CPlug) para restaurantes, food service e varejo, com a API REST oficial v3 completa (api.connectplug.com.br), produtos e catálogo, estoque, vendas e pedidos, PDV, financeiro, compras, NF-e e relatórios (DRE, estatísticas). Consulta e operação. Combina com o iFood MCP, a CPlug centraliza os pedidos de iFood, Rappi e Uber Eats, e com o Banco MCP para conciliação. Autenticação por e-mail e senha do usuário com acesso à API (habilitado na conta CPlug).

## Base URL

```
https://api.mcp.ai/api/cplug
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/cplug/advance/production/order \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"productionOrderId":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/cplug/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (545)

#### `cplug_advance_production_order`

Avança etapa da ordem de produção (POST /api/v3/production-orders/{productionOrderId}/advance). [write] _(POST /api/cplug/advance/production/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productionOrderId` | string | Sim | Path param "productionOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_batch_delete_companies`

Deleta empresas em massa (POST /api/v3/companies/batch-delete). [write] _(POST /api/cplug/batch/delete/companies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_batch_delete_customers`

Deleta clientes em massa (POST /api/v3/customers/batch-delete). [write] _(POST /api/cplug/batch/delete/customers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_cancel_production_order`

Cancela uma ordem de produção (POST /api/v3/production-orders/{productionOrderId}/cancel). [write] _(POST /api/cplug/cancel/production/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productionOrderId` | string | Sim | Path param "productionOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_close_pos`

Fechar caixa (POST /api/v3/pos/{posId}/drawer-close). [write] _(POST /api/cplug/close/pos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `posId` | string | Sim | Path param "posId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_create_cash_register`

Criar caixa registradora (POST /api/v3/cash-registers). [write] _(POST /api/cplug/create/cash/register)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_create_emitted_documents_schedules`

Cria um envio automático (POST /api/v3/nfes/emitted-documents/schedules). [write] _(POST /api/cplug/create/emitted/documents/schedules)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_create_icon`

Cria um novo ícone (POST /api/v3/icons). [write] _(POST /api/cplug/create/icon)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_create_production_order`

Cria uma ordem de produção (POST /api/v3/production-orders). [write] _(POST /api/cplug/create/production/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_app_product_category`

Apaga uma categoria de produto do aplicativo (DELETE /api/v3/apps/{appId}/categories/{categoryId}). [write] _(POST /api/cplug/delete/app/product/category)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `categoryId` | string | Sim | Path param "categoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_apps`

Apaga um aplicativo (DELETE /api/v3/apps/{appId}). [write] _(POST /api/cplug/delete/apps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_apps_card_contract`

Desvincular contrato de cartão (DELETE /api/v3/apps/{appId}/card-contracts/{cardContractId}). [write] _(POST /api/cplug/delete/apps/card/contract)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `cardContractId` | string | Sim | Path param "cardContractId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_apps_item_grids`

Apaga uma grade de preço de um produto (DELETE /api/v3/apps/{appId}/items/{productId}/grids/{gridId}). [write] _(POST /api/cplug/delete/apps/item/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `gridId` | string | Sim | Path param "gridId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_apps_item_options`

Apaga uma opção de um produto (DELETE /api/v3/apps/{appId}/items/{productId}/options/{optionId}). [write] _(POST /api/cplug/delete/apps/item/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `optionId` | string | Sim | Path param "optionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_attributes`

Apaga um atributo (DELETE /api/v3/attributes/{attributeId}). [write] _(POST /api/cplug/delete/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_attributes_options`

Apaga uma opção (DELETE /api/v3/attributes/{attributeId}/options/{optionId}). [write] _(POST /api/cplug/delete/attributes/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `optionId` | string | Sim | Path param "optionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_bank_account`

Apaga uma conta bancária (DELETE /api/v3/bank-accounts/{bankAccountId}). [write] _(POST /api/cplug/delete/bank/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bankAccountId` | string | Sim | Path param "bankAccountId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_batch_attributes`

Apaga atributos em massa (DELETE /api/v3/attributes/batch-delete). [write] _(POST /api/cplug/delete/batch/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_bulk_destroy`

Apaga um lote (DELETE /api/v3/bulks/{kind}/destroy). [write] _(POST /api/cplug/delete/bulk/destroy)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `kind` | string | Sim | Path param "kind" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_cards_contract`

Apaga um contrato de cartão (DELETE /api/v3/cards/contracts/{cardContractId}). [write] _(POST /api/cplug/delete/cards/contract)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `cardContractId` | string | Sim | Path param "cardContractId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_carriers`

Apaga uma transportadora (DELETE /api/v3/carriers/{carrierId}). [write] _(POST /api/cplug/delete/carriers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `carrierId` | string | Sim | Path param "carrierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_cash_register`

Excluir caixa registradora (DELETE /api/v3/cash-registers/{cashRegisterId}). [write] _(POST /api/cplug/delete/cash/register)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `cashRegisterId` | string | Sim | Path param "cashRegisterId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_categories`

Apaga uma categoria (DELETE /api/v3/categories/{categoryId}). [write] _(POST /api/cplug/delete/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `categoryId` | string | Sim | Path param "categoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_command_series`

Apaga uma série de comanda (DELETE /api/v3/command-series/{commandSeriesId}). [write] _(POST /api/cplug/delete/command/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `commandSeriesId` | string | Sim | Path param "commandSeriesId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_companies_id`

Apaga uma empresa (DELETE /api/v3/companies/{companyId}). [write] _(POST /api/cplug/delete/companies/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_cost_centers`

Apaga um centro de custo (DELETE /api/v3/cost-centers/{costCenterId}). [write] _(POST /api/cplug/delete/cost/centers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `costCenterId` | string | Sim | Path param "costCenterId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_customer_category`

Apaga uma categoria de cliente (DELETE /api/v3/customer-categories/{customerCategoryId}). [write] _(POST /api/cplug/delete/customer/category)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerCategoryId` | string | Sim | Path param "customerCategoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_customers`

Apaga um cliente (DELETE /api/v3/customers/{customerId}). [write] _(POST /api/cplug/delete/customers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_customers_id_addresses_id`

Apaga um endereço (DELETE /api/v3/customers/{customerId}/addresses/{addressId}). [write] _(POST /api/cplug/delete/customers/id/addresses/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `addressId` | string | Sim | Path param "addressId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_customers_id_documents_document_type`

Apaga um documento (DELETE /api/v3/customers/{customerId}/documents/{documentType}). [write] _(POST /api/cplug/delete/customers/id/documents/document/type)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `documentType` | string | Sim | Path param "documentType" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_customization`

Apaga uma customização (DELETE /api/v3/customizations/{customizationId}). [write] _(POST /api/cplug/delete/customization)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customizationId` | string | Sim | Path param "customizationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_customization_media`

Apaga uma mídia de uma customização (DELETE /api/v3/customizations/{customizationId}/media/{mediaId}). [write] _(POST /api/cplug/delete/customization/media)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customizationId` | string | Sim | Path param "customizationId" (obrigatório) |
| `mediaId` | string | Sim | Path param "mediaId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_delivery_areas`

Apaga uma área de entrega (DELETE /api/v3/delivery-areas/{deliveryAreaId}). [write] _(POST /api/cplug/delete/delivery/areas)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `deliveryAreaId` | string | Sim | Path param "deliveryAreaId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_emitted_documents_schedules`

Apaga um registro (DELETE /api/v3/nfes/emitted-documents/schedules/{id}). [write] _(POST /api/cplug/delete/emitted/documents/schedules)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_filters`

Apaga um filtro (DELETE /api/v3/filters/{filterId}). [write] _(POST /api/cplug/delete/filters)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `filterId` | string | Sim | Path param "filterId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_financial_account_plans`

Apaga um plano de contas (DELETE /api/v3/financial/account-plans/{accountPlanId}). [write] _(POST /api/cplug/delete/financial/account/plans)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `accountPlanId` | string | Sim | Path param "accountPlanId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_financial_group`

Apaga um grupo financeiro (DELETE /api/v3/financial/groups/{groupId}). [write] _(POST /api/cplug/delete/financial/group)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `groupId` | string | Sim | Path param "groupId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_financial_transaction`

Apaga uma transação financeira (DELETE /api/v3/financial/transactions/{transactionId}). [write] _(POST /api/cplug/delete/financial/transaction)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_financial_transactions_files`

Apaga um anexo (DELETE /api/v3/financial/transactions/{transactionId}/files/{fileId}). [write] _(POST /api/cplug/delete/financial/transactions/files)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `fileId` | string | Sim | Path param "fileId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_icon`

Apaga um ícone (DELETE /api/v3/icons/{iconId}). [write] _(POST /api/cplug/delete/icon)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `iconId` | string | Sim | Path param "iconId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_integration_by_id`

Apaga uma integração (DELETE /api/v3/integrations/{integrationId}). [write] _(POST /api/cplug/delete/integration/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `integrationId` | string | Sim | Path param "integrationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_integrations_tray_products_export`

Apagar exportação de produtos (DELETE /api/v3/integrations/tray/export-products). [write] _(POST /api/cplug/delete/integrations/tray/products/export)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_integrations_tray_products_import`

Apagar importação de produtos (DELETE /api/v3/integrations/tray/import-products). [write] _(POST /api/cplug/delete/integrations/tray/products/import)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_kds`

Apaga um KDS (DELETE /api/v3/kds/{kdsId}). [write] _(POST /api/cplug/delete/kds)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `kdsId` | string | Sim | Path param "kdsId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_labels`

Apaga uma etiqueta (DELETE /api/v3/labels/{labelId}). [write] _(POST /api/cplug/delete/labels)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `labelId` | string | Sim | Path param "labelId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_payments`

Apaga método de pagamento (DELETE /api/v3/payments/{paymentId}). [write] _(POST /api/cplug/delete/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `paymentId` | string | Sim | Path param "paymentId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_peripheral_product`

Desassociar um produto de um periférico (DELETE /api/v3/peripherals/{peripheralId}/products/{productId}). [write] _(POST /api/cplug/delete/peripheral/product)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_peripherals`

Apaga um periférico (DELETE /api/v3/peripherals/{peripheralId}). [write] _(POST /api/cplug/delete/peripherals)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_price_list`

Apaga uma lista de preço (DELETE /api/v3/price-lists/{priceListId}). [write] _(POST /api/cplug/delete/price/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_product_apps_by_id`

Apaga um aplicativo de um produto (DELETE /api/v3/products/{productId}/apps/{appId}). [write] _(POST /api/cplug/delete/product/apps/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_product_apps_shifts`

Apaga todos os horário de um produto no aplicativo (DELETE /api/v3/products/{productId}/apps/{appId}/shifts). [write] _(POST /api/cplug/delete/product/apps/shifts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_product_grid`

Remove uma grade de preços (DELETE /api/v3/products/{productId}/grids/{gridId}). [write] _(POST /api/cplug/delete/product/grid)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `gridId` | string | Sim | Path param "gridId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_products`

Apaga um produto (DELETE /api/v3/products/{productId}). [write] _(POST /api/cplug/delete/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_products_attributes`

Apaga atributo (DELETE /api/v3/products/{productId}/attributes/{attributeId}). [write] _(POST /api/cplug/delete/products/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_products_components`

Apaga uma composição (DELETE /api/v3/products/{productId}/compositions/{componentId}). [write] _(POST /api/cplug/delete/products/components)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `componentId` | string | Sim | Path param "componentId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_products_suppliers`

Apaga fornecedor (DELETE /api/v3/products/{productId}/suppliers/{productSupplierId}). [write] _(POST /api/cplug/delete/products/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `productSupplierId` | string | Sim | Path param "productSupplierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_profile`

Apaga um perfil (DELETE /api/v3/profiles/{profileId}). [write] _(POST /api/cplug/delete/profile)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `profileId` | string | Sim | Path param "profileId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_promotion_id`

Apaga uma promoção (DELETE /api/v3/promotions/{promotionId}). [write] _(POST /api/cplug/delete/promotion/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `promotionId` | string | Sim | Path param "promotionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_purchase`

Apaga uma compra (DELETE /api/v3/purchases/{purchaseId}). [write] _(POST /api/cplug/delete/purchase)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_purchase_file_by_id`

Apaga um anexo (DELETE /api/v3/purchases/{purchaseId}/files/{fileId}). [write] _(POST /api/cplug/delete/purchase/file/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `fileId` | string | Sim | Path param "fileId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_purchase_invoice_a_single_item`

Apaga um item do XML (DELETE /api/v3/purchase-invoices/{purchaseInvoiceId}/items/{purchaseInvoiceItemId}). [write] _(POST /api/cplug/delete/purchase/invoice/a/single/item)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `purchaseInvoiceItemId` | string | Sim | Path param "purchaseInvoiceItemId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_purchase_invoices`

Apaga XML (DELETE /api/v3/purchase-invoices/{purchaseInvoiceId}). [write] _(POST /api/cplug/delete/purchase/invoices)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_reconciliation`

Apaga uma conciliação bancária (DELETE /api/v3/reconciliations/{reconciliationId}). [write] _(POST /api/cplug/delete/reconciliation)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_reconciliation_transaction`

Apaga uma transação de uma conciliação bancária (DELETE /api/v3/reconciliations/{reconciliationId}/transactions/{transactionId}). [write] _(POST /api/cplug/delete/reconciliation/transaction)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_sale_orders_id`

Apaga um pedido de venda (DELETE /api/v3/sale-orders/{saleOrderId}). [write] _(POST /api/cplug/delete/sale/orders/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_sales_id`

Cancela uma venda (DELETE /api/v3/sales/{saleId}). [write] _(POST /api/cplug/delete/sales/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleId` | string | Sim | Path param "saleId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_settings_districts`

Apaga um bairro customizado (DELETE /api/v3/settings/districts/{id}). [write] _(POST /api/cplug/delete/settings/districts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_sources`

Apaga canal de venda (DELETE /api/v3/sources/{sourceId}). [write] _(POST /api/cplug/delete/sources)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `sourceId` | string | Sim | Path param "sourceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_standard_observations_id`

Deleta uma observação padrão (DELETE /api/v3/standard-observations/{standardObservationId}). [write] _(POST /api/cplug/delete/standard/observations/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `standardObservationId` | string | Sim | Path param "standardObservationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_stock_inventory`

Apaga um inventário (DELETE /api/v3/stocks/{stockId}/inventories/{inventoryId}). [write] _(POST /api/cplug/delete/stock/inventory)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_stock_movement_categories`

Apaga uma categoria de movimentação de estoque (DELETE /api/v3/stocks/movements/categories/{stockMovementCategoryId}). [write] _(POST /api/cplug/delete/stock/movement/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockMovementCategoryId` | string | Sim | Path param "stockMovementCategoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_stock_product_movement`

Apaga uma movimentação de um produto (PATCH /api/v3/stocks/{stockId}/products/{productId}/movements/{stockMovementId}). [write] _(POST /api/cplug/delete/stock/product/movement)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `stockMovementId` | string | Sim | Path param "stockMovementId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_stock_transfers`

Apaga uma transferência entre estoques (DELETE /api/v3/stock-transfers/{transferId}). [write] _(POST /api/cplug/delete/stock/transfers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transferId` | string | Sim | Path param "transferId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_stocks`

Apaga um estoque (DELETE /api/v3/stocks/{stockId}). [write] _(POST /api/cplug/delete/stocks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_store_customer_oauth_token`

Revogar Access Token (DELETE /api/v1/store/oauth/token). [write] _(POST /api/cplug/delete/store/customer/oauth/token)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_stores_customers_address_id`

Apaga um endereço do cliente na loja (DELETE /api/v1/store/accounts/addresses/{addressId}). [write] _(POST /api/cplug/delete/stores/customers/address/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `addressId` | string | Sim | Path param "addressId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_suppliers`

Apaga um fornecedor (DELETE /api/v3/suppliers/{supplierId}). [write] _(POST /api/cplug/delete/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `supplierId` | string | Sim | Path param "supplierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_table`

Apaga uma mesa (DELETE /api/v3/tables/{tableId}). [write] _(POST /api/cplug/delete/table)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `tableId` | string | Sim | Path param "tableId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_tax_settings_additional_info_nfe_id`

Apaga uma informação adicional da NF-e (DELETE /api/v3/tax-settings/nfe-additional-infos/{id}). [write] _(POST /api/cplug/delete/tax/settings/additional/info/nfe/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_tax_settings_icms_id`

Apaga um grupo de ICMS (DELETE /api/v3/tax-settings/icms/{id}). [write] _(POST /api/cplug/delete/tax/settings/icms/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_tax_settings_invoice_series_id`

Apaga uma série de nota fiscal (DELETE /api/v3/tax-settings/invoice-series/{id}). [write] _(POST /api/cplug/delete/tax/settings/invoice/series/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_tax_settings_ipi_id`

Apaga um grupo de IPI (DELETE /api/v3/tax-settings/ipi/{id}). [write] _(POST /api/cplug/delete/tax/settings/ipi/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_tax_settings_issqns_id`

Apaga um grupo de ISSQN (DELETE /api/v3/tax-settings/issqns/{id}). [write] _(POST /api/cplug/delete/tax/settings/issqns/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_tax_settings_nature_operations_id`

Apaga uma natureza de operação (DELETE /api/v3/tax-settings/nature-operations/{id}). [write] _(POST /api/cplug/delete/tax/settings/nature/operations/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_tax_settings_pis_cofins_id`

Apaga um grupo de PIS/COFINS (DELETE /api/v3/tax-settings/pis-cofins/{id}). [write] _(POST /api/cplug/delete/tax/settings/pis/cofins/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_delete_units`

Apaga uma unidade de medida (DELETE /api/v3/units/{unitId}). [write] _(POST /api/cplug/delete/units)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `unitId` | string | Sim | Path param "unitId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_delete_user`

Apaga um usuário (DELETE /api/v3/users/{userId}). [write] _(POST /api/cplug/delete/user)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `userId` | string | Sim | Path param "userId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_dre_resumo`

Resumo financeiro do período (DRE já calculado): receita_total, cmv, despesas_total, resultado, margem_pct, lista de grupos e as maiores_despesas. Responde 'qual minha margem de lucro', 'qual o CMV',  _(POST /api/cplug/dre/resumo)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `date_start` | string | Não | Início AAAA-MM-DD. Sem isto, 1º dia do mês atual. |
| `date_end` | string | Não | Fim AAAA-MM-DD. Sem isto, último dia do mês atual. |

#### `cplug_finish_production_order`

Finaliza uma ordem de produção (POST /api/v3/production-orders/{productionOrderId}/finish). [write] _(POST /api/cplug/finish/production/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productionOrderId` | string | Sim | Path param "productionOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_get_app_payment_methods`

Lista métodos de pagamento (GET /api/v3/apps/{appId}/payment-methods). _(POST /api/cplug/get/app/payment/methods)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_app_products`

Lista os produtos (GET /api/v3/apps/{appId}/items). _(POST /api/cplug/get/app/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_app_products_categories`

Lista as categorias de produto (GET /api/v3/apps/{appId}/categories). _(POST /api/cplug/get/app/products/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_apps`

Lista de aplicativos (GET /api/v3/apps). _(POST /api/cplug/get/apps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_apps_credentials`

Obtém credenciais do aplicativo (GET /api/v3/apps/{appId}/credentials). _(POST /api/cplug/get/apps/credentials)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_apps_grouped_by_source`

Lista de aplicativos por canal de venda (GET /api/v3/apps/grouped-by-source). _(POST /api/cplug/get/apps/grouped/by/source)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_apps_id`

Obtém um aplicativo (GET /api/v3/apps/{appId}). _(POST /api/cplug/get/apps/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_apps_item_grids`

Lista as grades de preço de um produto (GET /api/v3/apps/{appId}/items/{productId}/grids). _(POST /api/cplug/get/apps/item/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_apps_item_options`

Lista as opções de um produto (GET /api/v3/apps/{appId}/items/{productId}/options). _(POST /api/cplug/get/apps/item/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_attributes`

Lista de atributos (GET /api/v3/attributes). _(POST /api/cplug/get/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_attributes_id`

Obtém um atributo (GET /api/v3/attributes/{attributeId}). _(POST /api/cplug/get/attributes/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_attributes_options`

Lista opções (GET /api/v3/attributes/{attributeId}/options). _(POST /api/cplug/get/attributes/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bank_account`

Obtém uma conta bancária (GET /api/v3/bank-accounts/{bankAccountId}). _(POST /api/cplug/get/bank/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bankAccountId` | string | Sim | Path param "bankAccountId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bank_account_history`

Obtém o histórico de uma conta bancária (GET /api/v3/bank-accounts/{bankAccountId}/history). _(POST /api/cplug/get/bank/account/history)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bankAccountId` | string | Sim | Path param "bankAccountId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bank_account_transactions`

Obtém as movimentações de uma conta bancária (GET /api/v3/bank-accounts/{bankAccountId}/transactions). _(POST /api/cplug/get/bank/account/transactions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bankAccountId` | string | Sim | Path param "bankAccountId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bank_accounts`

Lista de contas bancárias (GET /api/v3/bank-accounts). _(POST /api/cplug/get/bank/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_banks`

Lista de bancos (GET /api/v3/banks). _(POST /api/cplug/get/banks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_barcodes`

Gera códigos de barras (GET /api/v3/products/barcodes). _(POST /api/cplug/get/barcodes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bulk_by_id`

Obtém os dados de um lote da empresa (GET /api/v3/bulks/{bulkId}). _(POST /api/cplug/get/bulk/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bulkId` | string | Sim | Path param "bulkId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bulk_status`

Obtém o status do lote (GET /api/v3/bulks/{kind}/status). _(POST /api/cplug/get/bulk/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `kind` | string | Sim | Path param "kind" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_bulks`

Lista os lotes da empresa (GET /api/v3/bulks). _(POST /api/cplug/get/bulks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cards_brands`

Lista de bandeiras de cartões (GET /api/v3/cards/brands). _(POST /api/cplug/get/cards/brands)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cards_contracts`

Lista de contratos de cartão (GET /api/v3/cards/contracts). _(POST /api/cplug/get/cards/contracts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cards_providers`

Lista de provedores de cartão (GET /api/v3/cards/providers). _(POST /api/cplug/get/cards/providers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_carrier`

Obtém uma transportadora (GET /api/v3/carriers/{carrierId}). _(POST /api/cplug/get/carrier)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `carrierId` | string | Sim | Path param "carrierId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_carriers`

Lista de transportadoras (GET /api/v3/carriers). _(POST /api/cplug/get/carriers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cash_register`

Obter caixa registradora (GET /api/v3/cash-registers/{cashRegisterId}). _(POST /api/cplug/get/cash/register)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `cashRegisterId` | string | Sim | Path param "cashRegisterId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_categories`

Lista de categorias (GET /api/v3/categories). _(POST /api/cplug/get/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_categories_id`

Obtém uma categoria (GET /api/v3/categories/{categoryId}). _(POST /api/cplug/get/categories/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `categoryId` | string | Sim | Path param "categoryId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cest`

Lista de CEST (GET /api/v3/products/cest). _(POST /api/cplug/get/cest)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cfop`

Lista de CFOP (GET /api/v3/products/cfop). _(POST /api/cplug/get/cfop)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_check_store_customer_legal_terms_accepted`

Verifica quais os termos legais que foram ou não aceitos (GET /api/v1/store/accounts/legal-terms). _(POST /api/cplug/get/check/store/customer/legal/terms/accepted)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cities`

Lista de cidades (GET /api/v3/cities). _(POST /api/cplug/get/cities)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cnaes`

Lista de CNAEs (GET /api/v3/cnaes). _(POST /api/cplug/get/cnaes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_command_series`

Lista de séries de comanda (GET /api/v3/command-series). _(POST /api/cplug/get/command/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_command_series_by_id`

Obtém uma série de comanda (GET /api/v3/command-series/{commandSeriesId}). _(POST /api/cplug/get/command/series/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `commandSeriesId` | string | Sim | Path param "commandSeriesId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_companies`

Lista de empresas (GET /api/v3/companies). _(POST /api/cplug/get/companies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_companies_billing`

Obtém dados de cobrança da empresa (GET /api/v3/companies/{companyId}/billing). _(POST /api/cplug/get/companies/billing)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_companies_id`

Obtém uma empresa (GET /api/v3/companies/{companyId}). _(POST /api/cplug/get/companies/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_companies_use_definitions`

Obtém definições de uso da empresa (GET /api/v3/companies/{companyId}/use-definitions). _(POST /api/cplug/get/companies/use/definitions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cost_centers`

Lista dos centros de custos (GET /api/v3/cost-centers). _(POST /api/cplug/get/cost/centers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_cost_centers_id`

Obtém um centro de custo (GET /api/v3/cost-centers/{costCenterId}). _(POST /api/cplug/get/cost/centers/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `costCenterId` | string | Sim | Path param "costCenterId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customer_categories`

Lista de categorias de clientes (GET /api/v3/customer-categories). _(POST /api/cplug/get/customer/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customer_category_id`

Obtém uma categoria de cliente (GET /api/v3/customer-categories/{customerCategoryId}). _(POST /api/cplug/get/customer/category/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerCategoryId` | string | Sim | Path param "customerCategoryId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customers`

Lista de clientes (GET /api/v3/customers). _(POST /api/cplug/get/customers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customers_id`

Obtém um cliente (GET /api/v3/customers/{customerId}). _(POST /api/cplug/get/customers/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customers_id_addresses`

Lista os endereços do cliente (GET /api/v3/customers/{customerId}/addresses). _(POST /api/cplug/get/customers/id/addresses)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customers_id_documents`

Lista os documentos do cliente (GET /api/v3/customers/{customerId}/documents). _(POST /api/cplug/get/customers/id/documents)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customization`

Obtém uma customização (GET /api/v3/customizations/{customizationId}). _(POST /api/cplug/get/customization)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customizationId` | string | Sim | Path param "customizationId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_customizations`

Lista de customizações (GET /api/v3/customizations). _(POST /api/cplug/get/customizations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_delivery_area_id`

Obtém uma área de entrega (GET /api/v3/delivery-areas/{deliveryAreaId}). _(POST /api/cplug/get/delivery/area/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `deliveryAreaId` | string | Sim | Path param "deliveryAreaId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_delivery_areas`

Lista de áreas de entrega (GET /api/v3/delivery-areas). _(POST /api/cplug/get/delivery/areas)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_download_pdf_stock_transfers`

Download PDF da transferência de estoque (GET /api/v3/stock-transfers/{transferId}/download-pdf). _(POST /api/cplug/get/download/pdf/stock/transfers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transferId` | string | Sim | Path param "transferId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_download_reconciliation_file`

Download do arquivo de uma conciliação bancária (GET /api/v3/reconciliations/{reconciliationId}/download). _(POST /api/cplug/get/download/reconciliation/file)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_drawer_list`

Listar fechamentos de caixa (GET /api/v3/pos/drawer-list). _(POST /api/cplug/get/drawer/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_drawer_list_sales`

Listar vendas de um fechamento de caixa (GET /api/v3/pos/drawer-list/{drawerListId}/sales). _(POST /api/cplug/get/drawer/list/sales)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `drawerListId` | string | Sim | Path param "drawerListId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_dre`

DRE (Demonstrativo de Resultado): receitas e despesas por conta contábil no período. query: {"date_start":"AAAA-MM-DD","date_end":"AAAA-MM-DD"} (máx 60 dias; sem datas = mês atual). Use para margem de _(POST /api/cplug/get/dre)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_dre_excel`

Exportar DRE em Excel (GET /api/v3/dre/excel). _(POST /api/cplug/get/dre/excel)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_dre_pdf`

Exportar DRE em PDF (GET /api/v3/dre/pdf). _(POST /api/cplug/get/dre/pdf)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_emitted_documents_schedules`

Lista os envios automáticos (GET /api/v3/nfes/emitted-documents/schedules). _(POST /api/cplug/get/emitted/documents/schedules)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_export_inventory_products`

Exporta planilha de produtos para inventário (GET /api/v3/products/export-inventory). _(POST /api/cplug/get/export/inventory/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_export_price_list_products`

Obtém uma lista produtos em CSV (GET /api/v3/price-lists/{priceListId}/items/export). _(POST /api/cplug/get/export/price/list/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_files_download`

Download de Arquivo (GET /api/v3/files/{hash}/download). _(POST /api/cplug/get/files/download)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `hash` | string | Sim | Path param "hash" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_filters`

Lista de filtros (GET /api/v3/filters). _(POST /api/cplug/get/filters)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_filters_id`

Obtém um filtro (GET /api/v3/filters/{filterId}). _(POST /api/cplug/get/filters/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `filterId` | string | Sim | Path param "filterId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_financial_account_plans`

Lista de plano de contas (GET /api/v3/financial/account-plans). _(POST /api/cplug/get/financial/account/plans)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_financial_groups`

Lista de grupos financeiros (GET /api/v3/financial/groups). _(POST /api/cplug/get/financial/groups)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_financial_transaction`

Obtém uma transação financeira (GET /api/v3/financial/transactions/{transactionId}). _(POST /api/cplug/get/financial/transaction)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_financial_transactions`

Lista de lançamentos financeiros (entradas/saídas). Útil para detalhar despesas. query aceita filtros do módulo financeiro (ex.: {"type":"expense"}) + paginação {"page":1}. (GET /api/v3/financial/tran _(POST /api/cplug/get/financial/transactions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_financial_transactions_grouping`

Transações financeiras de um agrupamento (GET /api/v3/financial/transactions/{transactionId}/groupings). _(POST /api/cplug/get/financial/transactions/grouping)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_icon_by_id`

Obtém um ícone (GET /api/v3/icons/{iconId}). _(POST /api/cplug/get/icon/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `iconId` | string | Sim | Path param "iconId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_icons`

Lista de ícones (GET /api/v3/icons). _(POST /api/cplug/get/icons)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_integration_by_id`

Obtém uma integração (GET /api/v3/integrations/{integrationId}). _(POST /api/cplug/get/integration/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `integrationId` | string | Sim | Path param "integrationId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_integrations`

Lista de integrações (GET /api/v3/integrations). _(POST /api/cplug/get/integrations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_integrations_tray_products`

Lista produtos da integração Tray (GET /api/v3/integrations/tray/products). _(POST /api/cplug/get/integrations/tray/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_integrations_tray_products_export_status`

Verifica situação da exportação (GET /api/v3/integrations/tray/export-products/status). _(POST /api/cplug/get/integrations/tray/products/export/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_integrations_tray_products_import_status`

Verifica situação da importação (GET /api/v3/integrations/tray/import-products/status). _(POST /api/cplug/get/integrations/tray/products/import/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_kds`

Lista os KDS (GET /api/v3/kds). _(POST /api/cplug/get/kds)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_kds_by_id`

Obtém um KDS (GET /api/v3/kds/{kdsId}). _(POST /api/cplug/get/kds/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `kdsId` | string | Sim | Path param "kdsId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_label_by_id`

Visualiza uma etiqueta (GET /api/v3/labels/{labelId}). _(POST /api/cplug/get/label/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `labelId` | string | Sim | Path param "labelId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_labels`

Lista de etiquetas (GET /api/v3/labels). _(POST /api/cplug/get/labels)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_legal_terms`

Lista de termos legais padrão do sistema (GET /api/v3/legal-terms). _(POST /api/cplug/get/legal/terms)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_legal_terms_by_app`

Lista de termos legais de um aplicativo (GET /api/v3/legal-terms/apps/{appId}). _(POST /api/cplug/get/legal/terms/by/app)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_me_permissions`

Obtém as permissões do usuário autenticado (GET /api/v3/users/me/permissions). _(POST /api/cplug/get/me/permissions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_ncm`

Lista de NCM (GET /api/v3/products/ncm). _(POST /api/cplug/get/ncm)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_nfe`

Obtém estatísticas da importação (GET /api/v3/nfes/received-documents/statistics). _(POST /api/cplug/get/nfe)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_nfe_emitted_documents`

Lista documentos fiscais eletrônicos emitidos (GET /api/v3/nfes/emitted-documents). _(POST /api/cplug/get/nfe/emitted/documents)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_nfe_emitted_documents_sending_history`

Lista histórico de envios de NFe por e-mail (GET /api/v3/nfes/emitted-documents/sending-history). _(POST /api/cplug/get/nfe/emitted/documents/sending/history)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_nfe_received_documents`

Lista os documentos fiscais eletrônicos recebidos (GET /api/v3/nfes/received-documents). _(POST /api/cplug/get/nfe/received/documents)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_nfe_received_documents_events`

Lista os eventos de um documento fiscal eletrônico recebido (GET /api/v3/nfes/received-documents/{nfeInId}/events). _(POST /api/cplug/get/nfe/received/documents/events)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `nfeInId` | string | Sim | Path param "nfeInId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_oauth_scopes`

Lista de escopos (GET /api/v3/oauth/scopes). _(POST /api/cplug/get/oauth/scopes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_opening_hours`

Lista de horários de funcionamento (GET /api/v3/opening-hours). _(POST /api/cplug/get/opening/hours)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_origin`

Lista de ICMS de Origem (GET /api/v3/products/origin). _(POST /api/cplug/get/origin)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_password_panel`

Lista as configurações do painel de senha (GET /api/v3/settings/password-panel). _(POST /api/cplug/get/password/panel)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_payments`

Lista de formas de pagamentos (GET /api/v3/payments). _(POST /api/cplug/get/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_payments_id`

Obtém método de pagamento (GET /api/v3/payments/{paymentId}). _(POST /api/cplug/get/payments/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `paymentId` | string | Sim | Path param "paymentId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_pdv_permissions`

Lista as permissões de PDV (GET /api/v3/pdv-permissions). _(POST /api/cplug/get/pdv/permissions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_peripheral_products`

Lista de produtos relacionados ao periférico (GET /api/v3/peripherals/{peripheralId}/products). _(POST /api/cplug/get/peripheral/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_peripherals`

Lista de periféricos (GET /api/v3/peripherals). _(POST /api/cplug/get/peripherals)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_peripherals_id`

Obtém um periférico (GET /api/v3/peripherals/{peripheralId}). _(POST /api/cplug/get/peripherals/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_peripherals_manufacturers`

Lista de fabricantes de periféricos (GET /api/v3/peripherals/manufacturers). _(POST /api/cplug/get/peripherals/manufacturers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_permissions`

Lista as permissões (GET /api/v3/permissions). _(POST /api/cplug/get/permissions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_list_by_id`

Obtém uma lista de preço (GET /api/v3/price-lists/{priceListId}). _(POST /api/cplug/get/price/list/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_list_logs`

Histórico de modificações de uma lista de preço (GET /api/v3/price-lists/{priceListId}/logs). _(POST /api/cplug/get/price/list/logs)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_list_product_grids`

Lista as grades de preço de um produto (GET /api/v3/price-lists/{priceListId}/items/{productId}/grids). _(POST /api/cplug/get/price/list/product/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_list_product_logs`

Obtém histórico de modificações do preço de um produto (GET /api/v3/price-lists/{priceListId}/items/{productId}/logs). _(POST /api/cplug/get/price/list/product/logs)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_list_product_options`

Obtém as opções de um produto (GET /api/v3/price-lists/{priceListId}/items/{productId}/options). _(POST /api/cplug/get/price/list/product/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_list_products`

Obtém a lista de produtos (GET /api/v3/price-lists/{priceListId}/items). _(POST /api/cplug/get/price/list/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_price_lists`

Lista de Listas de preços (GET /api/v3/price-lists). _(POST /api/cplug/get/price/lists)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_apps`

Lista os aplicativos (GET /api/v3/products/{productId}/apps). _(POST /api/cplug/get/product/apps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_apps_by_id`

Obtém um aplicativo (GET /api/v3/products/{productId}/apps/{appId}). _(POST /api/cplug/get/product/apps/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_batches`

Obtém os lotes de entrada de um produto (GET /api/v3/stocks/{stockId}/products/{productId}/batches). _(POST /api/cplug/get/product/batches)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_composes`

Lista produtos que utilizam este componente (GET /api/v3/products/{productId}/composes). _(POST /api/cplug/get/product/composes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_compositions`

Lista as composições (GET /api/v3/products/{productId}/compositions). _(POST /api/cplug/get/product/compositions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_consumption_coupons`

Lista as configurações de fichas de consumo de produtos (GET /api/v3/products/consumption-coupons). _(POST /api/cplug/get/product/consumption/coupons)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_grids`

Lista as grades de preço (GET /api/v3/products/{productId}/grids). _(POST /api/cplug/get/product/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_product_tax_settings`

Obtém informações tributárias de um produto (GET /api/v3/products/{productId}/tax-settings). _(POST /api/cplug/get/product/tax/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_production_order`

Obtém uma ordem de produção (GET /api/v3/production-orders/{productionOrderId}). _(POST /api/cplug/get/production/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productionOrderId` | string | Sim | Path param "productionOrderId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_production_orders`

Lista de ordens de produção (GET /api/v3/production-orders). _(POST /api/cplug/get/production/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products`

Lista de produtos (GET /api/v3/products). _(POST /api/cplug/get/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_attributes`

Lista os atributos (GET /api/v3/products/{productId}/attributes). _(POST /api/cplug/get/products/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_id`

Obtém um produto (GET /api/v3/products/{productId}). _(POST /api/cplug/get/products/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_id_cost_history`

Obtém custo de um produto (GET /api/v3/products/{productId}/cost-history). _(POST /api/cplug/get/products/id/cost/history)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_id_stocks_balance`

Obtém saldo em estoque (GET /api/v3/products/{productId}/balance). _(POST /api/cplug/get/products/id/stocks/balance)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_integrations`

Lista integrações de um produto (GET /api/v3/products/{productId}/integrations). _(POST /api/cplug/get/products/integrations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_suppliers`

Lista fornecedores (GET /api/v3/products/{productId}/suppliers). _(POST /api/cplug/get/products/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_suppliers_by_id`

Obtém fornecedor (GET /api/v3/products/{productId}/suppliers/{productSupplierId}). _(POST /api/cplug/get/products/suppliers/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `productSupplierId` | string | Sim | Path param "productSupplierId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_products_tax_settings`

Lista informações tributárias dos produtos (GET /api/v3/products/tax-settings). _(POST /api/cplug/get/products/tax/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_profile_id`

Obtém um perfil (GET /api/v3/profiles/{profileId}). _(POST /api/cplug/get/profile/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `profileId` | string | Sim | Path param "profileId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_profile_id_pdv_permissions`

Obtém as permissões de PDV do perfil (GET /api/v3/profiles/{profileId}/pdv-permissions). _(POST /api/cplug/get/profile/id/pdv/permissions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `profileId` | string | Sim | Path param "profileId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_profile_id_permissions`

Obtém as permissões do perfil (GET /api/v3/profiles/{profileId}/permissions). _(POST /api/cplug/get/profile/id/permissions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `profileId` | string | Sim | Path param "profileId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_profiles`

Lista os perfis (GET /api/v3/profiles). _(POST /api/cplug/get/profiles)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_profiles_discount_limits`

Obtém os limites de desconto dos perfis (GET /api/v3/profiles/discount-limits). _(POST /api/cplug/get/profiles/discount/limits)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_promotion_id`

Obtém uma promoção (GET /api/v3/promotions/{promotionId}). _(POST /api/cplug/get/promotion/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `promotionId` | string | Sim | Path param "promotionId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_promotions`

Lista de Promoções (GET /api/v3/promotions). _(POST /api/cplug/get/promotions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_promotions_id_vouchers`

Lista os vouchers de uma promoção (GET /api/v3/promotions/{promotionId}/vouchers). _(POST /api/cplug/get/promotions/id/vouchers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `promotionId` | string | Sim | Path param "promotionId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_promotions_id_vouchers_export`

Exporta os vouchers de uma promoção (GET /api/v3/promotions/{promotionId}/vouchers/export). _(POST /api/cplug/get/promotions/id/vouchers/export)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `promotionId` | string | Sim | Path param "promotionId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_by_id`

Obtém uma compra (GET /api/v3/purchases/{purchaseId}). _(POST /api/cplug/get/purchase/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_invoice_download_file`

Download do XML da NF-e (GET /api/v3/purchase-invoices/{purchaseInvoiceId}/download). _(POST /api/cplug/get/purchase/invoice/download/file)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_invoice_info_by_id`

Obtém informações sobre o XML (GET /api/v3/purchase-invoices/{purchaseInvoiceId}/info). _(POST /api/cplug/get/purchase/invoice/info/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_invoice_items`

Lista os itens do XML (GET /api/v3/purchase-invoices/{purchaseInvoiceId}/items). _(POST /api/cplug/get/purchase/invoice/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_invoices`

Lista os XMLs de entrada (GET /api/v3/purchase-invoices). _(POST /api/cplug/get/purchase/invoices)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_items`

Lista os produtos de uma compra (GET /api/v3/purchases/{purchaseId}/items). _(POST /api/cplug/get/purchase/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchase_print`

Download PDF de uma compra (GET /api/v3/purchases/{purchaseId}/download-pdf). _(POST /api/cplug/get/purchase/print)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_purchases`

Lista de compras (GET /api/v3/purchases). _(POST /api/cplug/get/purchases)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_reconciliation`

Obtém uma conciliação bancária (GET /api/v3/reconciliations/{reconciliationId}). _(POST /api/cplug/get/reconciliation)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_reconciliations`

Lista de conciliações bancárias (GET /api/v3/reconciliations). _(POST /api/cplug/get/reconciliations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_reconciliations_transactions`

Lista de transações de uma conciliação bancária (GET /api/v3/reconciliations/{reconciliationId}/transactions). _(POST /api/cplug/get/reconciliations/transactions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_reconciliations_transactions_suggestions`

Lista de sugestões de transações de uma conciliação bancária (GET /api/v3/reconciliations/{reconciliationId}/transactions/{transactionId}/suggestions). _(POST /api/cplug/get/reconciliations/transactions/suggestions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_report_sale`

Obter relatório de vendas (GET /api/v3/reports/sales). _(POST /api/cplug/get/report/sale)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_download_pdf`

Download PDF de uma venda (GET /api/v3/sales/{saleId}/download-pdf). _(POST /api/cplug/get/sale/download/pdf)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleId` | string | Sim | Path param "saleId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_incomes`

Lista recebimentos de uma venda (GET /api/v3/sales/{saleId}/incomes). _(POST /api/cplug/get/sale/incomes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleId` | string | Sim | Path param "saleId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_order_download_pdf`

Download PDF de um pedido de venda (GET /api/v3/sale-orders/{saleOrderId}/download-pdf). _(POST /api/cplug/get/sale/order/download/pdf)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_order_print`

Imprimir um pedido de venda (GET /api/v3/sale-orders/{saleOrderId}/print). _(POST /api/cplug/get/sale/order/print)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_orders`

Lista de pedidos de venda (GET /api/v3/sale-orders). _(POST /api/cplug/get/sale/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_orders_ids`

Obtém um pedido de venda (GET /api/v3/sale-orders/{saleOrderId}). _(POST /api/cplug/get/sale/orders/ids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sale_print`

Imprimir uma venda (GET /api/v3/sales/{saleId}/print). _(POST /api/cplug/get/sale/print)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleId` | string | Sim | Path param "saleId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sales`

Lista de vendas com os itens (produtos) de cada venda. query: filtros como {"start_date_time":"AAAA-MM-DDThh:mm:ss-03:00","end_date_time":"...","status":"closed","page":1}. Para ranking de produtos ma _(POST /api/cplug/get/sales)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sales_id`

Obtém uma venda (GET /api/v3/sales/{saleId}). _(POST /api/cplug/get/sales/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleId` | string | Sim | Path param "saleId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_settings_districts`

Lista os bairros de uma cidade (GET /api/v3/settings/districts). _(POST /api/cplug/get/settings/districts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_settings_erp`

Lista as configurações do ERP (GET /api/v3/settings/erp). _(POST /api/cplug/get/settings/erp)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_settings_terminal`

Lista as configurações do terminal (GET /api/v3/settings/terminal). _(POST /api/cplug/get/settings/terminal)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_single_cards_contract`

Obtém um contrato de cartão (GET /api/v3/cards/contracts/{cardContractId}). _(POST /api/cplug/get/single/cards/contract)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `cardContractId` | string | Sim | Path param "cardContractId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_single_legal_term`

Obtém um termo legal (GET /api/v3/legal-terms/{legalTermId}). _(POST /api/cplug/get/single/legal/term)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `legalTermId` | string | Sim | Path param "legalTermId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_single_stock_movement_categories`

Obtém uma categoria de movimentação de estoque (GET /api/v3/stocks/movements/categories/{stockMovementCategoryId}). _(POST /api/cplug/get/single/stock/movement/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockMovementCategoryId` | string | Sim | Path param "stockMovementCategoryId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_single_stocks`

Obtém um estoque (GET /api/v3/stocks/{stockId}). _(POST /api/cplug/get/single/stocks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_single_store_legal_term`

Obtém um termo legal da loja (GET /api/v1/store/legal-terms/{legalTermType}). _(POST /api/cplug/get/single/store/legal/term)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `legalTermType` | string | Sim | Path param "legalTermType" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_sourcces`

Lista de canais de vendas (GET /api/v3/sources). _(POST /api/cplug/get/sourcces)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_standard_observation_id`

Obtém uma observação padrão (GET /api/v3/standard-observations/{standardObservationId}). _(POST /api/cplug/get/standard/observation/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `standardObservationId` | string | Sim | Path param "standardObservationId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_standard_observations`

Lista as observações padrão (GET /api/v3/standard-observations). _(POST /api/cplug/get/standard/observations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_states`

Lista de estados (GET /api/v3/states). _(POST /api/cplug/get/states)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_statistics_aggregate`

Valor AGREGADO do período: faturamento total ou ticket médio. query: {"data_source":"sale","metric":"total_amount"|"ticket_avg","begin_date":"AAAA-MM-DD","until_date":"AAAA-MM-DD"}. NÃO agrupa por pro _(POST /api/cplug/get/statistics/aggregate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_statistics_series`

Série TEMPORAL de faturamento ou ticket médio (por dia/mês/ano). query: {"data_source":"sale","metric":"total_amount","begin_date":"...","until_date":"...","group_type":"day"|"month"|"year"}. Só agrup _(POST /api/cplug/get/statistics/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_status`

Lista de status (GET /api/v3/status). _(POST /api/cplug/get/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_status_details`

Lista de detalhes do status (GET /api/v3/status/{statusId}/details). _(POST /api/cplug/get/status/details)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `statusId` | string | Sim | Path param "statusId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stock_inventories`

Lista os inventários (GET /api/v3/stocks/{stockId}/inventories). _(POST /api/cplug/get/stock/inventories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stock_inventory`

Obtém um inventário (GET /api/v3/stocks/{stockId}/inventories/{inventoryId}). _(POST /api/cplug/get/stock/inventory)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stock_inventory_items`

Lista os itens de um inventário (GET /api/v3/stocks/{stockId}/inventories/{inventoryId}/items). _(POST /api/cplug/get/stock/inventory/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stock_movement_categories`

Lista de categorias de movimentação de estoque (GET /api/v3/stocks/movements/categories). _(POST /api/cplug/get/stock/movement/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stock_reset_status`

Obtém situação da remoção de movimentações (GET /api/v3/stocks/{stockId}/reset-status). _(POST /api/cplug/get/stock/reset/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stock_transfers`

Lista transferências entre estoques (GET /api/v3/stock-transfers). _(POST /api/cplug/get/stock/transfers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stocks`

Lista de estoques (GET /api/v3/stocks). _(POST /api/cplug/get/stocks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stocks_products`

Lista os produtos de um estoque (GET /api/v3/stocks/{stockId}/products). _(POST /api/cplug/get/stocks/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stocks_products_balance`

Obtém o balanço do produto no estoque (GET /api/v3/stocks/{stockId}/products/{productId}/balance). _(POST /api/cplug/get/stocks/products/balance)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stocks_products_movements`

Lista as movimentações de um produto (GET /api/v3/stocks/{stockId}/products/{productId}/movements). _(POST /api/cplug/get/stocks/products/movements)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stocks_stock_movement_composition_detail`

Obtém detalhes de uma movimentação (GET /api/v3/stocks/{stockId}/movements/{stockMovementId}/composition). _(POST /api/cplug/get/stocks/stock/movement/composition/detail)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `stockMovementId` | string | Sim | Path param "stockMovementId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_store`

Informações da Loja (GET /api/v1/store). _(POST /api/cplug/get/store)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_store_customer_account`

Obtém informações da conta do cliente logado (GET /api/v1/store/accounts). _(POST /api/cplug/get/store/customer/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_store_customer_oauth_scopes`

Lista de escopos (GET /api/v1/store/oauth/scopes). _(POST /api/cplug/get/store/customer/oauth/scopes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_store_legal_terms`

Lista de termos legais da loja (GET /api/v1/store/legal-terms). _(POST /api/cplug/get/store/legal/terms)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_store_opening_hours`

Horário de funcionamento (GET /api/v1/store/opening-hours). _(POST /api/cplug/get/store/opening/hours)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_store_payments`

Métodos de pagamentos (GET /api/v1/store/payments). _(POST /api/cplug/get/store/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stores_customers_address_ids`

Obter um endereço de do cliente na loja (GET /api/v1/store/accounts/addresses/{addressId}). _(POST /api/cplug/get/stores/customers/address/ids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `addressId` | string | Sim | Path param "addressId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stores_customers_addresses`

Lista de endereços do cliente na loja (GET /api/v1/store/accounts/addresses). _(POST /api/cplug/get/stores/customers/addresses)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stores_customers_orders`

Lista de pedidos de venda do cliente na loja (GET /api/v1/store/orders). _(POST /api/cplug/get/stores/customers/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_stores_customers_orders_ids`

Obter um pedido de venda de um cliente na loja (GET /api/v1/store/orders/{orderUuid}). _(POST /api/cplug/get/stores/customers/orders/ids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `orderUuid` | string | Sim | Path param "orderUuid" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_supplier`

Obtém um fornecedor (GET /api/v3/suppliers/{supplierId}). _(POST /api/cplug/get/supplier)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `supplierId` | string | Sim | Path param "supplierId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_suppliers`

Lista de fornecedores (GET /api/v3/suppliers). _(POST /api/cplug/get/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_table`

Obtém uma mesa (GET /api/v3/tables/{tableId}). _(POST /api/cplug/get/table)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `tableId` | string | Sim | Path param "tableId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tables`

Lista de mesas (GET /api/v3/tables). _(POST /api/cplug/get/tables)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_additional_info_nfe`

Lista informações adicionais da NF-e (GET /api/v3/tax-settings/nfe-additional-infos). _(POST /api/cplug/get/tax/settings/additional/info/nfe)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_additional_info_nfe_id`

Obtém uma informação adicional da NF-e (GET /api/v3/tax-settings/nfe-additional-infos/{id}). _(POST /api/cplug/get/tax/settings/additional/info/nfe/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_defaults`

Obtém as configurações fiscais padrão (GET /api/v3/tax-settings/defaults). _(POST /api/cplug/get/tax/settings/defaults)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_general_settings`

Obtém as configurações gerais da NFe (GET /api/v3/tax-settings/general-settings). _(POST /api/cplug/get/tax/settings/general/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_icms`

Lista os grupos de ICMS (GET /api/v3/tax-settings/icms). _(POST /api/cplug/get/tax/settings/icms)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_icms_exemptions`

Lista motivos de desoneração (GET /api/v3/tax-settings/icms/exemptions). _(POST /api/cplug/get/tax/settings/icms/exemptions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_icms_id`

Obtém um grupo de ICMS (GET /api/v3/tax-settings/icms/{id}). _(POST /api/cplug/get/tax/settings/icms/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_icms_tributary_groups`

Lista os grupos tributários (GET /api/v3/tax-settings/icms/tributary-groups). _(POST /api/cplug/get/tax/settings/icms/tributary/groups)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_invoice_series`

Lista séries de notas fiscais (GET /api/v3/tax-settings/invoice-series). _(POST /api/cplug/get/tax/settings/invoice/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_invoice_series_id`

Obtém uma série de nota fiscal (GET /api/v3/tax-settings/invoice-series/{id}). _(POST /api/cplug/get/tax/settings/invoice/series/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_ipi`

Lista os grupos de IPI (GET /api/v3/tax-settings/ipi). _(POST /api/cplug/get/tax/settings/ipi)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_ipi_id`

Obtém um grupo de IPI (GET /api/v3/tax-settings/ipi/{id}). _(POST /api/cplug/get/tax/settings/ipi/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_ipi_legal_classifications`

Lista as classificações legais de IPI (GET /api/v3/tax-settings/ipi/legal-classifications). _(POST /api/cplug/get/tax/settings/ipi/legal/classifications)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_ipi_tributary_groups`

Lista os grupos tributários de IPI (GET /api/v3/tax-settings/ipi/tributary-groups). _(POST /api/cplug/get/tax/settings/ipi/tributary/groups)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_issqns`

Lista os grupos de ISSQN (GET /api/v3/tax-settings/issqns). _(POST /api/cplug/get/tax/settings/issqns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_issqns_id`

Obtém um grupo de ISSQN (GET /api/v3/tax-settings/issqns/{id}). _(POST /api/cplug/get/tax/settings/issqns/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_nature_operations`

Lista naturezas de operações (GET /api/v3/tax-settings/nature-operations). _(POST /api/cplug/get/tax/settings/nature/operations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_nature_operations_id`

Obtém uma natureza de operação (GET /api/v3/tax-settings/nature-operations/{id}). _(POST /api/cplug/get/tax/settings/nature/operations/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_pis_cofins`

Lista os grupos de PIS/COFINS (GET /api/v3/tax-settings/pis-cofins). _(POST /api/cplug/get/tax/settings/pis/cofins)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_pis_cofins_id`

Obtém um grupo de PIS/COFINS (GET /api/v3/tax-settings/pis-cofins/{id}). _(POST /api/cplug/get/tax/settings/pis/cofins/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_get_tax_settings_pis_cofins_tributary_groups`

Lista os grupos tributários de PIS/COFINS (GET /api/v3/tax-settings/pis-cofins/tributary-groups). _(POST /api/cplug/get/tax/settings/pis/cofins/tributary/groups)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_tax_settings_type_invoice_pdv`

Obtém o tipo de nota emitida pelo PDV (GET /api/v3/tax-settings/type-invoice-pdv). _(POST /api/cplug/get/tax/settings/type/invoice/pdv)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_totem_settings`

Lista as configurações do Totem (GET /api/v3/settings/totem). _(POST /api/cplug/get/totem/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_types_of_business`

Lista os tipos de negócio (GET /api/v3/types-of-business). _(POST /api/cplug/get/types/of/business)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_units`

Lista de unidades de medidas (GET /api/v3/units). _(POST /api/cplug/get/units)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_units_id`

Obtém uma unidade de medida (GET /api/v3/units/{unitId}). _(POST /api/cplug/get/units/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `unitId` | string | Sim | Path param "unitId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_users`

Lista de usuários (GET /api/v3/users). _(POST /api/cplug/get/users)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_users_id`

Obtém um usuário (GET /api/v3/users/{userId}). _(POST /api/cplug/get/users/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `userId` | string | Sim | Path param "userId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_users_me`

Obtém o usuário autenticado (GET /api/v3/users/me). _(POST /api/cplug/get/users/me)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_users_sessions`

Obtém as sessões ativas dos usuários (GET /api/v3/users/sessions). _(POST /api/cplug/get/users/sessions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_whitelabel_settings`

Configurações do whitelabel (GET /api/v3/whitelabel/settings). _(POST /api/cplug/get/whitelabel/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_get_zip_codes_single`

Obter informações de um CEP (GET /api/v3/zip-codes/{zipCode}). _(POST /api/cplug/get/zip/codes/single)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `zipCode` | string | Sim | Path param "zipCode" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_import_nfe_documents`

Importa documentos fiscais eletrônicos (POST /api/v3/nfes/received-documents/import). [write] _(POST /api/cplug/import/nfe/documents)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_list_accounts`

Lista as conexões (logins) CPlug vinculadas a este install — id, label. _(POST /api/cplug/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |

#### `cplug_list_bulk_items`

Lista todos os itens de todos os processos em massa (GET /api/v3/bulks/{bulkId}/items). _(POST /api/cplug/list/bulk/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bulkId` | string | Sim | Path param "bulkId" (obrigatório) |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_list_cash_registers`

Lista caixas registradoras (GET /api/v3/cash-registers). _(POST /api/cplug/list/cash/registers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `query` | string | Não | Query params como JSON string (filtros do recurso + paginação `page`). Ex.: {"page":1}. Campos no manual da API CPlug. |

#### `cplug_open_pos`

Abrir caixa (POST /api/v3/pos/{posId}/drawer-open). [write] _(POST /api/cplug/open/pos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `posId` | string | Sim | Path param "posId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_patch_apps_card_contract`

Vincular contrato de cartão (PATCH /api/v3/apps/{appId}/card-contracts/{cardContractId}). [write] _(POST /api/cplug/patch/apps/card/contract)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `cardContractId` | string | Sim | Path param "cardContractId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_patch_peripheral_products`

Associa produtos a um periférico (PATCH /api/v3/peripherals/{peripheralId}/products). [write] _(POST /api/cplug/patch/peripheral/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_patch_price_list_products`

Cria ou atualiza produtos (PATCH /api/v3/price-lists/{priceListId}/items). [write] _(POST /api/cplug/patch/price/list/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_patch_products_id_weight_scale`

Atualiza tipo de balança e códigos de barras (PATCH /api/v3/products/{productId}/weight-scale). [write] _(POST /api/cplug/patch/products/id/weight/scale)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_patch_settings_erp`

Atualiza as configurações do ERP (PATCH /api/v3/settings/erp). [write] _(POST /api/cplug/patch/settings/erp)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_patch_tax_settings_general_settings`

Atualiza as configurações gerais da NFe (PATCH /api/v3/tax-settings/general-settings). [write] _(POST /api/cplug/patch/tax/settings/general/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_app_payment_methods_sync`

Sincroniza métodos de pagamento (PUT /api/v3/apps/{appId}/payment-methods/sync). [write] _(POST /api/cplug/post/app/payment/methods/sync)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_apps`

Cria novo aplicativo (POST /api/v3/apps). [write] _(POST /api/cplug/post/apps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_apps_id_duplicate`

Duplicar aplicativo (POST /api/v3/apps/{appId}/duplicate). [write] _(POST /api/cplug/post/apps/id/duplicate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_apps_id_revoke_license`

Revogar licença (POST /api/v3/apps/{appId}/revoke-license). [write] _(POST /api/cplug/post/apps/id/revoke/license)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_apps_image`

Atualiza logo do aplicativo (POST /api/v3/apps/{appId}/image). [write] _(POST /api/cplug/post/apps/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_apps_syncs`

Enviar sincronização para aplicativos (POST /api/v3/apps/syncs). [write] _(POST /api/cplug/post/apps/syncs)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_apps_tefs_action`

Gerenciar configurações da VPN (POST /api/v3/apps/{appId}/tefs/{action}). [write] _(POST /api/cplug/post/apps/tefs/action)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `action` | string | Sim | Path param "action" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_attributes`

Cria novo atributo (POST /api/v3/attributes). [write] _(POST /api/cplug/post/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_attributes_duplicate`

Duplica um atributo (POST /api/v3/attributes/{attributeId}/duplicate). [write] _(POST /api/cplug/post/attributes/duplicate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_attributes_options`

Cria uma nova opção (POST /api/v3/attributes/{attributeId}/options). [write] _(POST /api/cplug/post/attributes/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_attributes_options_image`

Atualiza imagem da opção (POST /api/v3/attributes/{attributeId}/options/{optionId}/image). [write] _(POST /api/cplug/post/attributes/options/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `optionId` | string | Sim | Path param "optionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_bank_accounts`

Cria nova conta bancária (POST /api/v3/bank-accounts). [write] _(POST /api/cplug/post/bank/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_bulk_finish`

Finaliza um lote (POST /api/v3/bulks/finish). [write] _(POST /api/cplug/post/bulk/finish)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_bulk_items_add`

Adiciona itens ao lote (POST /api/v3/bulks/items-add). [write] _(POST /api/cplug/post/bulk/items/add)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_bulk_items_add_by_filter`

Adiciona itens ao lote por filtro (POST /api/v3/bulks/items-add-by-filter). [write] _(POST /api/cplug/post/bulk/items/add/by/filter)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_bulk_items_remove`

Remove itens do lote (POST /api/v3/bulks/items-remove). [write] _(POST /api/cplug/post/bulk/items/remove)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_cards_contracts`

Criar um novo contrato de cartão (POST /api/v3/cards/contracts). [write] _(POST /api/cplug/post/cards/contracts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_carriers`

Cria uma nova transportadora (POST /api/v3/carriers). [write] _(POST /api/cplug/post/carriers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_categories`

Cria nova categoria (POST /api/v3/categories). [write] _(POST /api/cplug/post/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_command_series`

Cria nova série de comanda (POST /api/v3/command-series). [write] _(POST /api/cplug/post/command/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_companies`

Cria uma nova empresa (POST /api/v3/companies). [write] _(POST /api/cplug/post/companies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_companies_get_api_token`

Obtém token de API (POST /api/v3/companies/{companyId}/get-api-token). [write] _(POST /api/cplug/post/companies/get/api/token)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_companies_image`

Enviar logotipo da empresa (POST /api/v3/companies/{companyId}/image). [write] _(POST /api/cplug/post/companies/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_companies_revoke_api_token`

Revoga licença (POST /api/v3/companies/{companyId}/revoke-api-token). [write] _(POST /api/cplug/post/companies/revoke/api/token)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_companies_upload_certificate`

Upload de certificado (POST /api/v3/companies/{companyId}/upload-certificate). [write] _(POST /api/cplug/post/companies/upload/certificate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_cost_centers`

Cria um centro de custo (POST /api/v3/cost-centers). [write] _(POST /api/cplug/post/cost/centers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_customer_category`

Cria uma nova categoria de cliente (POST /api/v3/customer-categories). [write] _(POST /api/cplug/post/customer/category)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_customers`

Cria um novo cliente (POST /api/v3/customers). [write] _(POST /api/cplug/post/customers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_customers_id_addresses`

Cria ou atualiza endereços (POST /api/v3/customers/{customerId}/addresses). [write] _(POST /api/cplug/post/customers/id/addresses)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_customers_id_documents`

Salva lista de documentos (POST /api/v3/customers/{customerId}/documents). [write] _(POST /api/cplug/post/customers/id/documents)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_customization_media`

Adiciona uma mídia em uma customização (POST /api/v3/customizations/{customizationId}/media). [write] _(POST /api/cplug/post/customization/media)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customizationId` | string | Sim | Path param "customizationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_customizations`

Cria uma nova customização (POST /api/v3/customizations). [write] _(POST /api/cplug/post/customizations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_delivery_areas`

Cria uma área de entrega (POST /api/v3/delivery-areas). [write] _(POST /api/cplug/post/delivery/areas)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_filters`

Cria um filtro (POST /api/v3/filters). [write] _(POST /api/cplug/post/filters)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_financial_account_plans`

Cria um plano de contas (POST /api/v3/financial/account-plans). [write] _(POST /api/cplug/post/financial/account/plans)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_financial_accounts`

Cria um grupo financeiro (POST /api/v3/financial/groups). [write] _(POST /api/cplug/post/financial/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_financial_transactions`

Cria uma transação financeira (POST /api/v3/financial/transactions). [write] _(POST /api/cplug/post/financial/transactions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_financial_transactions_files`

Adiciona um anexo (POST /api/v3/financial/transactions/{transactionId}/files). [write] _(POST /api/cplug/post/financial/transactions/files)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_integration_restore`

Restaura uma integração (POST /api/v3/integrations/{integrationId}/restore). [write] _(POST /api/cplug/post/integration/restore)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `integrationId` | string | Sim | Path param "integrationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_integrations_tray_products_export`

Exportar produtos da integração Tray (POST /api/v3/integrations/tray/export-products). [write] _(POST /api/cplug/post/integrations/tray/products/export)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_integrations_tray_products_import`

Importar produtos da integração Tray (POST /api/v3/integrations/tray/import-products). [write] _(POST /api/cplug/post/integrations/tray/products/import)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_kds`

Cria um novo KDS (POST /api/v3/kds). [write] _(POST /api/cplug/post/kds)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_labels`

Cria uma nova etiqueta (POST /api/v3/labels). [write] _(POST /api/cplug/post/labels)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_labels_download`

Gera PDF de etiquetas (POST /api/v3/labels/download). [write] _(POST /api/cplug/post/labels/download)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_labels_print`

Prepara etiquetas para impressão (POST /api/v3/labels/print). [write] _(POST /api/cplug/post/labels/print)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_legacy_login`

Login legado (POST /api/v3/legacy/login). [write] _(POST /api/cplug/post/legacy/login)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_nfe_emitted_documents_send_email`

Envia NFe emitidas por e-mail (POST /api/v3/nfes/emitted-documents/send-email). [write] _(POST /api/cplug/post/nfe/emitted/documents/send/email)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_nfe_received_documents_manifest`

Realiza a manifestação de um documento fiscal eletrônico recebido (POST /api/v3/nfes/received-documents/manifest). [write] _(POST /api/cplug/post/nfe/received/documents/manifest)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_payments`

Cria novo método de pagamento (POST /api/v3/payments). [write] _(POST /api/cplug/post/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_peripheral_product`

Associa um produto a um periférico (POST /api/v3/peripherals/{peripheralId}/products/{productId}). [write] _(POST /api/cplug/post/peripheral/product)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_peripherals`

Cria um novo periférico (POST /api/v3/peripherals). [write] _(POST /api/cplug/post/peripherals)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_price_list`

Cria uma nova lista de preço (POST /api/v3/price-lists). [write] _(POST /api/cplug/post/price/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_price_list_duplicate`

Duplica uma lista de preços (POST /api/v3/price-lists/{priceListId}/duplicate). [write] _(POST /api/cplug/post/price/list/duplicate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_price_list_product_grids`

Cria ou atualiza uma grade de preço de um produto (POST /api/v3/price-lists/{priceListId}/items/{productId}/grids). [write] _(POST /api/cplug/post/price/list/product/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_price_list_product_options`

Cria ou atualiza uma opção de um produto (POST /api/v3/price-lists/{priceListId}/items/{productId}/options). [write] _(POST /api/cplug/post/price/list/product/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_price_list_products_delete`

Apaga produtos em massa (POST /api/v3/price-lists/{priceListId}/items). [write] _(POST /api/cplug/post/price/list/products/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_price_list_update_order`

Atualiza a ordem das listas de preços (POST /api/v3/price-lists/update-order). [write] _(POST /api/cplug/post/price/list/update/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_products`

Cria novo produto (POST /api/v3/products). [write] _(POST /api/cplug/post/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_products_grids_image`

Atualiza imagem de uma grade de preço (POST /api/v3/products/{productId}/grids/{gridId}/image). [write] _(POST /api/cplug/post/products/grids/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `gridId` | string | Sim | Path param "gridId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_products_id_duplicate`

Duplica um produto (POST /api/v3/products/{productId}/duplicate). [write] _(POST /api/cplug/post/products/id/duplicate)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_products_id_restore`

Restaura um produto (POST /api/v3/products/{productId}/restore). [write] _(POST /api/cplug/post/products/id/restore)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_products_image`

Atualiza imagem do produto (POST /api/v3/products/{productId}/image). [write] _(POST /api/cplug/post/products/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_products_suppliers`

Adiciona fornecedor (POST /api/v3/products/{productId}/suppliers). [write] _(POST /api/cplug/post/products/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_profiles`

Cria um novo perfil (POST /api/v3/profiles). [write] _(POST /api/cplug/post/profiles)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_promotions`

Cria uma nova promoção (POST /api/v3/promotions). [write] _(POST /api/cplug/post/promotions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_purchase`

Cria uma nova compra (POST /api/v3/purchases). [write] _(POST /api/cplug/post/purchase)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_purchase_files`

Adiciona anexo a uma compra (POST /api/v3/purchases/{purchaseId}/files). [write] _(POST /api/cplug/post/purchase/files)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_purchase_invoices_file`

Upload de XML (POST /api/v3/purchase-invoices). [write] _(POST /api/cplug/post/purchase/invoices/file)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_purchase_mark_all_items_delivered`

Marca todos os itens da compra como entregues (POST /api/v3/purchases/{purchaseId}/mark-all-items-delivered). [write] _(POST /api/cplug/post/purchase/mark/all/items/delivered)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_purchase_send_email`

Envia email de uma compra (POST /api/v3/purchases/{purchaseId}/send-email). [write] _(POST /api/cplug/post/purchase/send/email)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_reconciliations_import`

Upload de um arquivo de conciliação bancária (POST /api/v3/reconciliations/import). [write] _(POST /api/cplug/post/reconciliations/import)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_reconciliations_reconcile`

Concilia uma transação bancária (POST /api/v3/reconciliations/{reconciliationId}/transactions/reconcile). [write] _(POST /api/cplug/post/reconciliations/reconcile)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_reconciliations_restore`

Restaura uma transação bancária (POST /api/v3/reconciliations/{reconciliationId}/transactions/restore). [write] _(POST /api/cplug/post/reconciliations/restore)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_reconciliations_unreconcile`

Desconcilia uma transação bancária (POST /api/v3/reconciliations/{reconciliationId}/transactions/unreconcile). [write] _(POST /api/cplug/post/reconciliations/unreconcile)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `reconciliationId` | string | Sim | Path param "reconciliationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_register_stocks_movements`

Registra uma nova movimentação (POST /api/v3/stocks/{stockId}/movements). [write] _(POST /api/cplug/post/register/stocks/movements)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_restore_carriers`

Restaura uma transportadora (POST /api/v3/carriers/{carrierId}/restore). [write] _(POST /api/cplug/post/restore/carriers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `carrierId` | string | Sim | Path param "carrierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_restore_suppliers`

Restaura um fornecedor (POST /api/v3/suppliers/{supplierId}/restore). [write] _(POST /api/cplug/post/restore/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `supplierId` | string | Sim | Path param "supplierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_sale`

Cria uma nova venda (POST /api/v3/sales). [write] _(POST /api/cplug/post/sale)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_sale_orders`

Cria um novo pedido de venda (POST /api/v3/sale-orders). [write] _(POST /api/cplug/post/sale/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_sale_orders_convert_to_sale`

Converte um pedido de venda em uma venda (POST /api/v3/sale-orders/convert-to-sale). [write] _(POST /api/cplug/post/sale/orders/convert/to/sale)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_sale_orders_send_receipt_by_email`

Envia o recibo de pedido de venda por e-mail (POST /api/v3/sale-orders/{saleOrderId}/send-receipt-by-email). [write] _(POST /api/cplug/post/sale/orders/send/receipt/by/email)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_sales_send_receipt_by_email`

Envia o recibo de venda por e-mail (POST /api/v3/sales/{saleId}/send-receipt-by-email). [write] _(POST /api/cplug/post/sales/send/receipt/by/email)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleId` | string | Sim | Path param "saleId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_settings_districts`

Cria um bairro customizado (POST /api/v3/settings/districts). [write] _(POST /api/cplug/post/settings/districts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_sources`

Cria novo canal de venda (POST /api/v3/sources). [write] _(POST /api/cplug/post/sources)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_standard_observations`

Cria nova observação padrão (POST /api/v3/standard-observations). [write] _(POST /api/cplug/post/standard/observations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stock_movement_categories`

Cria nova categoria de movimentação de estoque (POST /api/v3/stocks/movements/categories). [write] _(POST /api/cplug/post/stock/movement/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stock_transfers`

Cria uma nova transferência entre estoques (POST /api/v3/stock-transfers). [write] _(POST /api/cplug/post/stock/transfers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stocks`

Cria novo estoque (POST /api/v3/stocks). [write] _(POST /api/cplug/post/stocks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stocks_inventories`

Cria novo inventário (POST /api/v3/stocks/{stockId}/inventories). [write] _(POST /api/cplug/post/stocks/inventories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stocks_inventories_finalize`

Finaliza um inventário (POST /api/v3/stocks/{stockId}/inventories/{inventoryId}/finalize). [write] _(POST /api/cplug/post/stocks/inventories/finalize)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stocks_inventories_import`

Importação de uma planilha de inventário (POST /api/v3/stocks/{stockId}/inventories/{inventoryId}/import). [write] _(POST /api/cplug/post/stocks/inventories/import)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stocks_inventories_upload`

Upload de uma planilha de inventário (POST /api/v3/stocks/{stockId}/inventories/{inventoryId}/upload). [write] _(POST /api/cplug/post/stocks/inventories/upload)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_customer_account_delete`

Apaga a conta do cliente na loja (POST /api/v1/store/accounts/delete). [write] _(POST /api/cplug/post/store/customer/account/delete)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_customer_create`

Cria uma nova conta do cliente na loja (POST /api/v1/store/signup). [write] _(POST /api/cplug/post/store/customer/create)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_customer_oauth_token`

Solicita Access Token (POST /api/v1/store/oauth/token). [write] _(POST /api/cplug/post/store/customer/oauth/token)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_customer_request_password_reset`

Solicitação de recuperação de senha (POST /api/v1/store/accounts/password-reset). [write] _(POST /api/cplug/post/store/customer/request/password/reset)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_customer_request_password_reset_reset`

Alteração da senha da conta (POST /api/v1/store/accounts/password-reset/reset). [write] _(POST /api/cplug/post/store/customer/request/password/reset/reset)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_customer_social_login_callback`

Social Signin (POST /api/v1/store/auth/{socialType}/callback). [write] _(POST /api/cplug/post/store/customer/social/login/callback)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `socialType` | string | Sim | Path param "socialType" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_store_legal_term`

Cria novo termo legal (POST /api/v3/legal-terms). [write] _(POST /api/cplug/post/store/legal/term)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stores_customers_addresses`

Cria/Atualiza os endereços de um cliente da Loja (PUT /api/v1/store/accounts/addresses). [write] _(POST /api/cplug/post/stores/customers/addresses)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_stores_customers_orders`

Cria um novo pedido de venda para um cliente de uma loja (POST /api/v1/store/orders). [write] _(POST /api/cplug/post/stores/customers/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_suppliers`

Cria um novo fornecedor (POST /api/v3/suppliers). [write] _(POST /api/cplug/post/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_table_id_restore`

Restaura uma mesa excluída (POST /api/v3/tables/{tableId}/restore). [write] _(POST /api/cplug/post/table/id/restore)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `tableId` | string | Sim | Path param "tableId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tables`

Cria uma nova mesa (POST /api/v3/tables). [write] _(POST /api/cplug/post/tables)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tables_batch`

Cria novas mesas em massa (POST /api/v3/tables/batch). [write] _(POST /api/cplug/post/tables/batch)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_additional_info_nfe`

Cria uma informação adicional da NF-e (POST /api/v3/tax-settings/nfe-additional-infos). [write] _(POST /api/cplug/post/tax/settings/additional/info/nfe)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_icms`

Cria um grupo de ICMS (POST /api/v3/tax-settings/icms). [write] _(POST /api/cplug/post/tax/settings/icms)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_icms_id_set_default`

Define um grupo de ICMS como padrão (PUT /api/v3/tax-settings/icms/{id}/set-default). [write] _(POST /api/cplug/post/tax/settings/icms/id/set/default)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_post_tax_settings_invoice_series`

Cria uma série de nota fiscal (POST /api/v3/tax-settings/invoice-series). [write] _(POST /api/cplug/post/tax/settings/invoice/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_ipi`

Cria um grupo de IPI (POST /api/v3/tax-settings/ipi). [write] _(POST /api/cplug/post/tax/settings/ipi)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_ipi_id_set_default`

Define um grupo de IPI como padrão (PUT /api/v3/tax-settings/ipi/{id}/set-default). [write] _(POST /api/cplug/post/tax/settings/ipi/id/set/default)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_post_tax_settings_issqns`

Cria um grupo de ISSQN (POST /api/v3/tax-settings/issqns). [write] _(POST /api/cplug/post/tax/settings/issqns)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_nature_operations`

Cria uma natureza de operação (POST /api/v3/tax-settings/nature-operations). [write] _(POST /api/cplug/post/tax/settings/nature/operations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_pis_cofins`

Cria um grupo de PIS/COFINS (POST /api/v3/tax-settings/pis-cofins). [write] _(POST /api/cplug/post/tax/settings/pis/cofins)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_tax_settings_pis_cofins_id_set_default`

Define um grupo de PIS/COFINS como padrão (PUT /api/v3/tax-settings/pis-cofins/{id}/set-default). [write] _(POST /api/cplug/post/tax/settings/pis/cofins/id/set/default)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_post_units`

Cria nova unidade de medida (POST /api/v3/units). [write] _(POST /api/cplug/post/units)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_post_users`

Cria um novo usuário (POST /api/v3/users). [write] _(POST /api/cplug/post/users)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_app_products`

Cria ou atualiza produtos (PUT /api/v3/apps/{appId}/items). [write] _(POST /api/cplug/put/app/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_app_products_categories`

Cria ou atualiza categorias de produto (PUT /api/v3/apps/{appId}/categories). [write] _(POST /api/cplug/put/app/products/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_apps`

Atualiza um aplicativo (PUT /api/v3/apps/{appId}). [write] _(POST /api/cplug/put/apps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_apps_id_restore`

Restaurar um aplicativo (PUT /api/v3/apps/{appId}/restore). [write] _(POST /api/cplug/put/apps/id/restore)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_apps_item_grids`

Cria ou atualiza as grades de preço de um produto (PUT /api/v3/apps/{appId}/items/{productId}/grids). [write] _(POST /api/cplug/put/apps/item/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_apps_item_options`

Cria ou atualiza as opções do produto (PUT /api/v3/apps/{appId}/items/{productId}/options). [write] _(POST /api/cplug/put/apps/item/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_apps_syncs_notification_id_confirm`

Confirmar sincronização de aplicativos (PUT /api/v3/apps/syncs/{notificationId}/confirm). [write] _(POST /api/cplug/put/apps/syncs/notification/id/confirm)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `notificationId` | string | Sim | Path param "notificationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_attributes`

Atualiza um atributo (PUT /api/v3/attributes/{attributeId}). [write] _(POST /api/cplug/put/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_attributes_options`

Atualiza uma opção (PUT /api/v3/attributes/{attributeId}/options/{optionId}). [write] _(POST /api/cplug/put/attributes/options)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `attributeId` | string | Sim | Path param "attributeId" (obrigatório) |
| `optionId` | string | Sim | Path param "optionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_bank_account`

Atualiza uma conta bancária (PUT /api/v3/bank-accounts/{bankAccountId}). [write] _(POST /api/cplug/put/bank/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `bankAccountId` | string | Sim | Path param "bankAccountId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_cards_contract`

Atualiza um contrato de cartão (PUT /api/v3/cards/contracts/{cardContractId}). [write] _(POST /api/cplug/put/cards/contract)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `cardContractId` | string | Sim | Path param "cardContractId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_carriers`

Atualiza uma transportadora (PUT /api/v3/carriers/{carrierId}). [write] _(POST /api/cplug/put/carriers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `carrierId` | string | Sim | Path param "carrierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_categories`

Atualiza uma categoria (PUT /api/v3/categories/{categoryId}). [write] _(POST /api/cplug/put/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `categoryId` | string | Sim | Path param "categoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_command_series`

Atualiza uma série de comanda (PUT /api/v3/command-series/{commandSeriesId}). [write] _(POST /api/cplug/put/command/series)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `commandSeriesId` | string | Sim | Path param "commandSeriesId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_companies`

Atualiza uma empresa (PUT /api/v3/companies/{companyId}). [write] _(POST /api/cplug/put/companies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_companies_billing`

Atualiza dados de cobrança da empresa (PUT /api/v3/companies/{companyId}/billing). [write] _(POST /api/cplug/put/companies/billing)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_companies_use_definitions`

Atualiza definições de uso da empresa (PUT /api/v3/companies/{companyId}/use-definitions). [write] _(POST /api/cplug/put/companies/use/definitions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `companyId` | string | Sim | Path param "companyId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_cost_center`

Atualiza um centro de custo (PUT /api/v3/cost-centers/{costCenterId}). [write] _(POST /api/cplug/put/cost/center)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `costCenterId` | string | Sim | Path param "costCenterId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_customer_category`

Atualiza uma categoria de cliente (PUT /api/v3/customer-categories/{customerCategoryId}). [write] _(POST /api/cplug/put/customer/category)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerCategoryId` | string | Sim | Path param "customerCategoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_customers`

Atualiza um cliente (PUT /api/v3/customers/{customerId}). [write] _(POST /api/cplug/put/customers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customerId` | string | Sim | Path param "customerId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_customization`

Atualiza uma customização (PUT /api/v3/customizations/{customizationId}). [write] _(POST /api/cplug/put/customization)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `customizationId` | string | Sim | Path param "customizationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_delivery_area_id`

Atualiza uma área de entrega (PUT /api/v3/delivery-areas/{deliveryAreaId}). [write] _(POST /api/cplug/put/delivery/area/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `deliveryAreaId` | string | Sim | Path param "deliveryAreaId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_filters`

Atualiza um filtro (PUT /api/v3/filters/{filterId}). [write] _(POST /api/cplug/put/filters)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `filterId` | string | Sim | Path param "filterId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_financial_account_plans`

Atualiza um plano de contas (PUT /api/v3/financial/account-plans/{accountPlanId}). [write] _(POST /api/cplug/put/financial/account/plans)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `accountPlanId` | string | Sim | Path param "accountPlanId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_financial_group`

Atualiza um grupo financeiro (PUT /api/v3/financial/groups/{groupId}). [write] _(POST /api/cplug/put/financial/group)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `groupId` | string | Sim | Path param "groupId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_financial_transactions`

Atualiza uma transação financeira (PUT /api/v3/financial/transactions/{transactionId}). [write] _(POST /api/cplug/put/financial/transactions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `transactionId` | string | Sim | Path param "transactionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_integration_by_id`

Atualiza uma integração (PUT /api/v3/integrations/{integrationId}). [write] _(POST /api/cplug/put/integration/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `integrationId` | string | Sim | Path param "integrationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_integrations_tray_products_product_id_conciliation`

Conciliar produtos da integração Tray (PUT /api/v3/integrations/tray/products/{productId}/conciliation). [write] _(POST /api/cplug/put/integrations/tray/products/product/id/conciliation)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_kds`

Atualiza um KDS (PUT /api/v3/kds/{kdsId}). [write] _(POST /api/cplug/put/kds)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `kdsId` | string | Sim | Path param "kdsId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_label`

Atualiza uma etiqueta (PUT /api/v3/labels/{labelId}). [write] _(POST /api/cplug/put/label)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `labelId` | string | Sim | Path param "labelId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_password_panel`

Atualiza as configurações do painel de senha (PUT /api/v3/settings/password-panel). [write] _(POST /api/cplug/put/password/panel)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_payments`

Atualiza método de pagamento (PUT /api/v3/payments/{paymentId}). [write] _(POST /api/cplug/put/payments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `paymentId` | string | Sim | Path param "paymentId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_peripherals`

Atualiza um periférico (PUT /api/v3/peripherals/{peripheralId}). [write] _(POST /api/cplug/put/peripherals)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `peripheralId` | string | Sim | Path param "peripheralId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_price_list`

Atualiza uma lista de preço (PUT /api/v3/price-lists/{priceListId}). [write] _(POST /api/cplug/put/price/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_price_list_products_price_batch`

Atualiza os preços dos produtos em massa (PUT /api/v3/price-lists/{priceListId}/items/update-prices). [write] _(POST /api/cplug/put/price/list/products/price/batch)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `priceListId` | string | Sim | Path param "priceListId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_product_apps`

Cria ou atualiza aplicativos (PUT /api/v3/products/{productId}/apps). [write] _(POST /api/cplug/put/product/apps)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_product_apps_by_id`

Atualiza um aplicativo (PUT /api/v3/products/{productId}/apps/{appId}). [write] _(POST /api/cplug/put/product/apps/by/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `appId` | string | Sim | Path param "appId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_product_consumption_coupons`

Atualiza as configurações de fichas de consumo de produtos (PUT /api/v3/products/consumption-coupons). [write] _(POST /api/cplug/put/product/consumption/coupons)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_product_grids`

Cria ou atualiza as grades de preços (PUT /api/v3/products/{productId}/grids). [write] _(POST /api/cplug/put/product/grids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_product_tax_settings`

Cria ou atualiza informações tributárias (PUT /api/v3/products/{productId}/tax-settings). [write] _(POST /api/cplug/put/product/tax/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_products`

Atualiza um produto (PUT /api/v3/products/{productId}). [write] _(POST /api/cplug/put/products)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_products_attributes`

Atualiza os atributos (PUT /api/v3/products/{productId}/attributes). [write] _(POST /api/cplug/put/products/attributes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_products_suppliers`

Atualiza fornecedor (PUT /api/v3/products/{productId}/suppliers/{productSupplierId}). [write] _(POST /api/cplug/put/products/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `productSupplierId` | string | Sim | Path param "productSupplierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_profile`

Atualiza um perfil (PUT /api/v3/profiles/{profileId}). [write] _(POST /api/cplug/put/profile)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `profileId` | string | Sim | Path param "profileId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_profiles_discount_limits`

Sincroniza os limites de desconto dos perfis (PUT /api/v3/profiles/discount-limits/sync). [write] _(POST /api/cplug/put/profiles/discount/limits)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_promotions_id`

Atualiza uma promoção (PUT /api/v3/promotions/{promotionId}). [write] _(POST /api/cplug/put/promotions/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `promotionId` | string | Sim | Path param "promotionId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase`

Atualiza uma compra (PUT /api/v3/purchases/{purchaseId}). [write] _(POST /api/cplug/put/purchase)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseId` | string | Sim | Path param "purchaseId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_import`

Finalizar importação (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/import). [write] _(POST /api/cplug/put/purchase/invoice/import)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_items_rollback`

Reverte alterações de itens (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/rollback-items). [write] _(POST /api/cplug/put/purchase/invoice/items/rollback)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_items_update_all_unitary_sale_price`

Atualiza o preço de venda em massa (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/update-all-unitary-sale-price). [write] _(POST /api/cplug/put/purchase/invoice/items/update/all/unitary/sale/price)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_items_update_linked_items`

Sincroniza itens com produtos do fornecedor (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/update-linked-items). [write] _(POST /api/cplug/put/purchase/invoice/items/update/linked/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_prepare_items`

Pré-processa os itens da nota (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/prepare-items). [write] _(POST /api/cplug/put/purchase/invoice/prepare/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_revert_single_item`

Reverte uma alteração de um item (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/items/{purchaseInvoiceItemId}/revert). [write] _(POST /api/cplug/put/purchase/invoice/revert/single/item)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `purchaseInvoiceItemId` | string | Sim | Path param "purchaseInvoiceItemId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_save_all_item`

Salva os itens em massa (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/items). [write] _(POST /api/cplug/put/purchase/invoice/save/all/item)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_purchase_invoice_save_single_item`

Salva um item do XML (PUT /api/v3/purchase-invoices/{purchaseInvoiceId}/items/{purchaseInvoiceItemId}). [write] _(POST /api/cplug/put/purchase/invoice/save/single/item)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `purchaseInvoiceId` | string | Sim | Path param "purchaseInvoiceId" (obrigatório) |
| `purchaseInvoiceItemId` | string | Sim | Path param "purchaseInvoiceItemId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_sale_orders`

Atualiza um pedido de venda (PUT /api/v3/sale-orders/{saleOrderId}). [write] _(POST /api/cplug/put/sale/orders)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_sale_orders_status`

Atualiza um status de pedido de venda (PUT /api/v3/sale-orders/{saleOrderId}/status). [write] _(POST /api/cplug/put/sale/orders/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `saleOrderId` | string | Sim | Path param "saleOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_settings_districts`

Atualiza um bairro customizado (PUT /api/v3/settings/districts/{id}). [write] _(POST /api/cplug/put/settings/districts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_settings_terminal`

Atualiza as configurações do terminal (PATCH /api/v3/settings/terminal). [write] _(POST /api/cplug/put/settings/terminal)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_sources`

Atualiza canal de venda (PUT /api/v3/sources/{sourceId}). [write] _(POST /api/cplug/put/sources)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `sourceId` | string | Sim | Path param "sourceId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_standard_observations_id`

Atualiza uma observação padrão (PUT /api/v3/standard-observations/{standardObservationId}). [write] _(POST /api/cplug/put/standard/observations/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `standardObservationId` | string | Sim | Path param "standardObservationId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_status_sync_details`

Sincroniza detalhes dos status (PUT /api/v3/status/sync-details). [write] _(POST /api/cplug/put/status/sync/details)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_stock_movement_categories`

Atualiza uma categoria de movimentação de estoque (PUT /api/v3/stocks/movements/categories/{stockMovementCategoryId}). [write] _(POST /api/cplug/put/stock/movement/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockMovementCategoryId` | string | Sim | Path param "stockMovementCategoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_stocks`

Atualiza um estoque (PUT /api/v3/stocks/{stockId}). [write] _(POST /api/cplug/put/stocks)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_stocks_inventories`

Atualiza um inventário (PUT /api/v3/stocks/{stockId}/inventories/{inventoryId}). [write] _(POST /api/cplug/put/stocks/inventories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_stocks_inventories_items`

Cria, atualiza e remove itens de um inventário (PUT /api/v3/stocks/{stockId}/inventories/{inventoryId}/items). [write] _(POST /api/cplug/put/stocks/inventories/items)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `inventoryId` | string | Sim | Path param "inventoryId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_store_customer_account`

Atualiza os dados da conta do cliente logado (PUT /api/v1/store/accounts). [write] _(POST /api/cplug/put/store/customer/account)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_store_customer_legal_terms_accept`

Aceita os termos legais (PUT /api/v1/store/accounts/legal-terms). [write] _(POST /api/cplug/put/store/customer/legal/terms/accept)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_stores_customers_address_ids`

Atualiza um endereço do cliente na loja (PUT /api/v1/store/accounts/addresses/{addressId}). [write] _(POST /api/cplug/put/stores/customers/address/ids)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `addressId` | string | Sim | Path param "addressId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_suppliers`

Atualiza um fornecedor (PUT /api/v3/suppliers/{supplierId}). [write] _(POST /api/cplug/put/suppliers)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `supplierId` | string | Sim | Path param "supplierId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_table`

Atualiza uma mesa (PUT /api/v3/tables/{tableId}). [write] _(POST /api/cplug/put/table)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `tableId` | string | Sim | Path param "tableId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_tax_settings_additional_info_nfe_id`

Atualiza uma informação adicional da NF-e (PUT /api/v3/tax-settings/nfe-additional-infos/{id}). [write] _(POST /api/cplug/put/tax/settings/additional/info/nfe/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_defaults`

Atualiza as configurações fiscais padrão (PUT /api/v3/tax-settings/defaults). [write] _(POST /api/cplug/put/tax/settings/defaults)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_tax_settings_icms_id`

Atualiza um grupo de ICMS (PUT /api/v3/tax-settings/icms/{id}). [write] _(POST /api/cplug/put/tax/settings/icms/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_invoice_series_id`

Atualiza uma série de nota fiscal (PUT /api/v3/tax-settings/invoice-series/{id}). [write] _(POST /api/cplug/put/tax/settings/invoice/series/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_ipi_id`

Atualiza um grupo de IPI (PUT /api/v3/tax-settings/ipi/{id}). [write] _(POST /api/cplug/put/tax/settings/ipi/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_issqns_id`

Atualiza um grupo de ISSQN (PUT /api/v3/tax-settings/issqns/{id}). [write] _(POST /api/cplug/put/tax/settings/issqns/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_issqns_id_set_default`

Define um grupo de ISSQN como padrão (PUT /api/v3/tax-settings/issqns/{id}/set-default). [write] _(POST /api/cplug/put/tax/settings/issqns/id/set/default)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_nature_operations_id`

Atualiza uma natureza de operação (PUT /api/v3/tax-settings/nature-operations/{id}). [write] _(POST /api/cplug/put/tax/settings/nature/operations/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_pis_cofins_id`

Atualiza um grupo de PIS/COFINS (PUT /api/v3/tax-settings/pis-cofins/{id}). [write] _(POST /api/cplug/put/tax/settings/pis/cofins/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `id` | string | Sim | Path param "id" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |
| `ids` | string[] | Não | Bulk mode: multiple values for id |

#### `cplug_put_tax_settings_type_invoice_pdv`

Atualiza o tipo de nota emitida pelo PDV (PUT /api/v3/tax-settings/type-invoice-pdv). [write] _(POST /api/cplug/put/tax/settings/type/invoice/pdv)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_totem_settings`

Atualiza as configurações do Totem (PUT /api/v3/settings/totem). [write] _(POST /api/cplug/put/totem/settings)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_units`

Atualiza uma unidade de medida (PUT /api/v3/units/{unitId}). [write] _(POST /api/cplug/put/units)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `unitId` | string | Sim | Path param "unitId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_user`

Atualiza um usuário (PUT /api/v3/users/{userId}). [write] _(POST /api/cplug/put/user)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `userId` | string | Sim | Path param "userId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_put_users_me`

Atualiza o usuário autenticado (PUT /api/v3/users/me). [write] _(POST /api/cplug/put/users/me)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_reorder_categories`

Reordena as categorias (PUT /api/v3/categories/reorder). [write] _(POST /api/cplug/reorder/categories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_reset_movements`

Apaga movimentações de um estoque (DELETE /api/v3/stocks/{stockId}/reset). [write] _(POST /api/cplug/reset/movements)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_restore_user`

Restaura um usuário (POST /api/v3/users/{userId}). [write] _(POST /api/cplug/restore/user)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `userId` | string | Sim | Path param "userId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_revoke_users_sessions_access_token`

Revogar uma sessão de acesso (PUT /api/v3/users/sessions/{accessTokenId}). [write] _(POST /api/cplug/revoke/users/sessions/access/token)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `accessTokenId` | string | Sim | Path param "accessTokenId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_stock_product_reset`

Apaga todas as movimentações de um produto (DELETE /api/v3/stocks/{stockId}/products/{productId}/reset). [write] _(POST /api/cplug/stock/product/reset)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `stockId` | string | Sim | Path param "stockId" (obrigatório) |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_sync_opening_hours`

Sincroniza horários de funcionamento (PUT /api/v3/opening-hours). [write] _(POST /api/cplug/sync/opening/hours)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_top_produtos`

Ranking dos produtos e categorias mais vendidos no período: top_produtos, top_categorias e top_por_categoria (mais vendido dentro de cada categoria). Responde 'prato mais vendido da casa', 'categoria  _(POST /api/cplug/top/produtos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `begin_date` | string | Não | Início AAAA-MM-DD. Sem isto, 1º dia do mês atual. |
| `until_date` | string | Não | Fim AAAA-MM-DD. Sem isto, último dia do mês atual. |
| `status` | string | Não | Status das vendas a contar (default 'closed' = fechadas). Use '' para todas. |
| `limit` | integer | Não | Tamanho do ranking de produtos (default 10). |

#### `cplug_update_cash_register`

Atualizar caixa registradora (PUT /api/v3/cash-registers/{cashRegisterId}). [write] _(POST /api/cplug/update/cash/register)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `cashRegisterId` | string | Sim | Path param "cashRegisterId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_update_icons_id`

Atualiza um ícone (PUT /api/v3/icons/{iconId}). [write] _(POST /api/cplug/update/icons/id)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `iconId` | string | Sim | Path param "iconId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_update_production_order`

Atualiza uma ordem de produção (PUT /api/v3/production-orders/{productionOrderId}). [write] _(POST /api/cplug/update/production/order)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productionOrderId` | string | Sim | Path param "productionOrderId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

#### `cplug_update_products_compositions`

Cria ou atualiza composições (PUT /api/v3/products/{productId}/compositions). [write] _(POST /api/cplug/update/products/compositions)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há múltiplas contas CPlug conectadas: id ou label da conexão (e-mail). Veja cplug_list_accounts. |
| `company` | string | Não | Loja/empresa (header CPlug-Company-Id): id ou nome. Opcional quando o login tem só uma empresa; sem isto usa a primeira. |
| `productId` | string | Sim | Path param "productId" (obrigatório) |
| `body` | string | Não | Corpo da requisição como JSON string (campos do recurso). Campos no manual da API CPlug. Idempotência é tratada pelo adapter. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_cplug` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).

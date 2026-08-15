---
name: mandados_prisao-mcp
description: Skill da REST API do Mandados de Prisão (CNJ) na MCP.AI: 1 endpoint em /api/mandados_prisao. Verifica se há mandados de prisão em aberto no Banco Nacional do CNJ para uma pessoa, a partir do CPF e do nome. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Mandados de Prisão (CNJ) — REST API skill

Você tem acesso à **Mandados de Prisão (CNJ)** REST API na MCP.AI.

> Verifica se há mandados de prisão em aberto no Banco Nacional do CNJ para uma pessoa, a partir do CPF e do nome. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/mandados_prisao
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
curl -X POST https://api.mcp.ai/api/mandados_prisao/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Cpf":"...","Nome":"...","NomeMae":"...","NomePai":"...","Alcunha":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/mandados_prisao/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `mandados_prisao_consultar`

Verifica se há mandados de prisão em aberto no Banco Nacional do CNJ para uma pessoa, a partir do CPF e do nome. _(POST /api/mandados_prisao/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Cpf` | string | Sim | Parâmetro de consulta "Cpf". |
| `Nome` | string | Sim | Parâmetro de consulta "Nome". |
| `NomeMae` | string | Sim | Parâmetro de consulta "NomeMae". |
| `NomePai` | string | Sim | Parâmetro de consulta "NomePai". |
| `Alcunha` | string | Sim | Parâmetro de consulta "Alcunha". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_mandados_prisao` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).

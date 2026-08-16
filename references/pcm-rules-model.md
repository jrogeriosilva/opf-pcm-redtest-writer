# Modelo das regras da PCM

Como as regras vivem no MCP `opf-br`, como identificá-las sem colapsar contradições, e as armadilhas já mapeadas.

## Domínios

| Domínio | O que traz | Como consultar |
|---|---|---|
| `pcm-openapi` | schema dos reportes: tipos, `enum`, `pattern`, `maxLength`, `required` por papel | `search(filters:{schema:"..."})` → `get_item` |
| `pcm-additional-info` | 138 regras de preenchimento do `additionalInfo`, em 12 páginas | `search(filters:{page:"..."})` → `get_item` em cada regra |
| `pcm-business-rules` | semântica: reporte, processamento, fechamento, divergências, campos especiais | `search(filters:{page:..., heading:...})` |
| `portal` | lista canônica de endpoints aceitos (id `1069350926`) — **busca ao vivo, sem cache** | `search(domain:"portal", query:"Endpoints aceitos pela PCM")` |

`search` em `pcm-additional-info` devolve **apenas resumo**. `regraDePreenchimento`, `dominio`, `httpCode`, `tamanhoMaximo`, `padrao` e `exemplo` só vêm no `get_item`. Nunca gere um caso a partir do resumo.

## Identidade de uma regra

```
(campo, versão, role, endpoint, método, httpCode)
```

**Nunca só o nome do campo.** O domínio tem `consentId`, `consentId-2`, `consentId-3`, `consentid-4`, `consentid-5` que diferem apenas por versão ou endpoint. Um modelo indexado por nome de campo colapsa regras contraditórias e gera testes que se anulam.

Cuidado com dois desses componentes, que **não são valores atômicos**:

- `httpCode` pode vir como prosa composta — `localInstrument` traz `"Todos (POST)\nTodos menos 4xx e 5xx (GET/PATCH)"`. Não compare por igualdade; leia.
- `metodos` pode vir como `["Todos"]`, que significa *todos os verbos*, não um verbo chamado "Todos". Isso tem consequência direta na busca — veja [mcp-query-traps.md](mcp-query-traps.md).

Exemplo real — o mesmo `consentId` aparece em:
- `1621622796:consentid` (Iniciação de Pagamentos, v4 **e** v5)
- `1621622796:consentid-2` (só v4)
- `1621622796:consentid-3` (só v5)
- `1622474756:consentid` (DC - Consentimento, v3)
- `1623130114:consentid` a `-5` (DC - Investimentos, v1, cinco endpoints diferentes)

## Inventário das páginas de `additionalInfo`

138 regras em 12 páginas. Cada página é um lote naturalmente cappável; as três maiores subdividem-se por endpoint quando estouram o teto de ~40 casos.

| Página | Regras | Papéis | Versões |
|---|---|---|---|
| Pagamentos Automáticos | 42 | 41 CLIENT · 1 SERVER | — |
| Iniciação de Pagamentos | 33 | 32 CLIENT · 1 SERVER | v4, v5 |
| Iniciação de Pagamentos Sem Redirecionamento | 22 | 21 CLIENT · 1 SERVER | — |
| DC - Consentimento | 9 | 8 CLIENT · 1 SERVER | v3 |
| DC - Recursos | 7 | CLIENT | v3 |
| DC - Investimentos | 6 | CLIENT | v1 |
| Regras de Obrigatoriedade additionalInfo - SG | 6 | CLIENT | — |
| DC - Operações de Crédito | 5 | CLIENT | v2 |
| DC - Câmbio | 2 | CLIENT | v1 |
| DC - Cartão de Crédito | 2 | CLIENT | v2 |
| DC - Contas | 2 | CLIENT | v2 |
| DC - Dados Cadastrais | 2 | CLIENT | v2 |

Note a assimetria: quase tudo é CLIENT. O papel SERVER tem pouquíssimas regras de `additionalInfo` (essencialmente `dropReason`) — para SERVER, o peso dos testes recai sobre os campos de topo do reporte.

## Assimetria entre papéis no schema

`ClientReportRequest.required` inclui `additionalInfo`, `clientSSId` e `endpointUriPrefix`.
`ServerReportRequest.required` **não** inclui nenhum dos três.

Gerar caso de `additionalInfo` obrigatório contra um reporte SERVER é falso positivo.

## Hybrid flow **não** espelha o reporte private

Verificado em `HybridFlowClientRedirectToServerReportRequest`: é um **array** (`minItems:0`, `maxItems:1000` — contra 5.000 do private) de objetos com `required: [consentId, platform, osVersion, os, timestamp, clientOrgId]`.

**Não existe `additionalInfo`, nem `role`, nem `endpoint`, nem `statusCode`, nem `processTimespan`.**

Armadilhas específicas, todas viram caso de teste:

- `platform` aqui é `BROWSER | APP`. No `additionalInfo` do private é `ANDROID | BROWSER | CROSS_PLATFORM | IOS`. Reusar um pelo outro é bug garantido — e é um erro fácil de cometer numa implementação que compartilha o mesmo enum interno.
- `clientOrgId` tem semântica **invertida**: vai **vazio** quando o reporte é da própria instituição, preenchido só quando a instituição mãe reporta por uma filha. No private, é obrigatório e identifica quem disparou a chamada.
- `uriAuthorizationEndpoint` deve vir do `.well-known/openid-configuration` da detentora, **sem** parâmetros introduzidos pela receptora, truncado em 200 caracteres.
- `timestamp` tem `pattern` explícito aqui, além do `format: date-time`.

São 6 endpoints de hybrid flow (3 CLIENT, 3 SERVER). Faça `get_item` no schema de cada um antes de gerar — não presuma que os seis compartilham forma.

## Precedência entre fontes

**O Confluence (`pcm-additional-info`) vence o swagger (`pcm-openapi`)** — e a contradição é sempre reportada ao usuário.

Limite da regra: ela só vale onde **ambas** as fontes descrevem o mesmo campo. Os campos de topo do reporte não existem na tabela do Confluence — para `endpoint`, `statusCode`, `httpMethod`, `timestamp`, `processTimespan`, `clientSSId`, `clientOrgId`, `serverOrgId`, `endpointUriPrefix`, `role`, `correlationId` e `fapiInteractionId`, o swagger é a única fonte.

## Divergências de spec já mapeadas

Reporte estas de saída quando a família correspondente entrar em escopo — elas existem independentemente da qualidade do backend:

| Divergência | Onde |
|---|---|
| `companyProfileInfo.naturezaJurídica` (com acento) no swagger vs `naturezaJuridica` (sem acento) na tabela | Iniciação de Pagamentos, DC - Consentimento |
| Enum `authorisationFlow` com espaço espúrio: `" FIDO_FLOW"` | `additionalInfo` private |
| Enum `authorisationFlowIntent` com espaço espúrio: `"CIBA_FLOW "` | `additionalInfo` private |
| Enum `dropReason` com espaço espúrio: `" NONE"` | `additionalInfo` private |
| Descrições de `os` e `osVersion` **trocadas** (`os` diz "Versão do Sistema Operacional", `osVersion` diz "Sistema Operacional") | schemas de hybrid flow |
| `statusSummary` no swagger usa `temporarilyUnavailable` e `pendingAuthorisation`; a tabela DC - Recursos usa `temporary_unavailable` e `pending_authorisation` | DC - Recursos |
| `errorCodes` declarado `type: string` no swagger, mas a regra de preenchimento (na própria descrição e na tabela) fala em **lista** de `.errors[].code`, com lista vazia quando não houver | `additionalInfo` private |
| Enum `personType` traz `"PESSOA_JURÍDICA"` (com acento) no swagger contra `PESSOA_JURIDICA` (sem acento) no domínio da tabela | Iniciação de Pagamentos |
| Enum `localInstrument` do swagger tem 6 valores (`MANU`, `DICT`, `INIC`, `AUTO`, `QRDN`, `QRES`); o domínio da tabela tem 8 — inclui `APDN` e `APES` | Iniciação de Pagamentos |

Ao gerar caso sobre um campo com espaço espúrio no enum: a regra do Confluence manda o valor **sem** espaço. Gere o teste esperando o valor limpo e registre a divergência.

## Snapshot e proveniência

Grave na memória o `extractedAt`/`specVersion` de cada domínio consultado, e repita a proveniência no cabeçalho de cada teste gerado. Sem isso, uma falha daqui a três meses é ambígua entre "o backend regrediu" e "a regulação mudou".

`refresh` só se `extractedAt` passar de 30 dias ou sob pedido explícito. A lista canônica de endpoints (`portal`) é sempre ao vivo — se o portal estiver indisponível, pule os casos de `endpoint` canônico com aviso, em vez de gerar falso negativo.

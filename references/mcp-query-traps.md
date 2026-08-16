# Armadilhas de consulta no MCP `opf-br`

**Leia isto antes de fechar qualquer catálogo de casos.**

Todas as armadilhas abaixo têm a mesma consequência: a busca devolve menos regras do que existem, **sem emitir sinal algum**. Você conclui o lote achando que cobriu tudo. Para uma ferramenta de auditoria, reportar cobertura completa sobre um lote incompleto é o pior desfecho possível — pior do que não rodar.

Todas foram confirmadas empiricamente contra o domínio `pcm-additional-info`.

---

## 1. `method` não casa com `metodos: ["Todos"]`

O filtro faz teste de pertinência **literal** no array. Muitas regras têm `metodos: ["Todos"]` — e `"POST"` não pertence a `["Todos"]`.

```
search(endpoint: "/consents")                      →  inclui 1621622796:tokenid
search(endpoint: "/consents", method: "POST")      →  PERDE 1621622796:tokenid
```

`tokenId` é regra central da Iniciação de Pagamentos. Some da busca mais natural que existe para o lote.

O mesmo vale para o campo `httpCode`, que também assume o literal `"Todos"` — ele não é filtro, mas se você o usar para decidir aplicabilidade, aplique a mesma leitura: `"Todos"` significa *todos*, não é um valor a comparar.

## 2. `endpoint` guarda `vx`, não a versão concreta

Os endpoints são gravados com o placeholder `vx` no lugar do número da versão. Filtrar pelo caminho versionado real devolve zero.

```
search(endpoint: "/open-banking/payments/v4/consents")   →  0 resultados
search(endpoint: "/consents")                            →  4 resultados
```

Esta é a mais perigosa das cinco, porque o usuário costuma invocar a skill com o endpoint concreto (`/open-banking/payments/v4/consents`) e o zero devolvido parece uma resposta legítima — "não há regras para este endpoint".

**Sempre filtre por fragmento curto e sem versão** (`/consents`, `/pix/payments`), e confira a versão pelo campo `versoes` de cada registro.

## 3. `page` é substring, não igualdade

O filtro casa por substring no título. Como uma página é prefixo da outra, o lote se contamina:

```
search(page: "Iniciação de Pagamentos")                    →  55 matches
search(page: "Iniciação de Pagamentos Sem Redirecionamento")  →  22 matches
```

Os 55 são as 33 regras de *Iniciação de Pagamentos* **mais** as 22 de *Sem Redirecionamento* — duas páginas que a skill trata como lotes distintos, fundidas em silêncio.

Para isolar a página menor, filtre pelo título completo. Para isolar a maior, filtre pelo título e **descarte** os registros cujo `page.pageId` não seja o esperado. Os ids: `1621622796` (Iniciação de Pagamentos) e `1623162886` (Sem Redirecionamento).

## 4. O retorno é truncado em 20 por padrão

`search` tem `limit` default de 20. O campo `matches` diz o total real; `returned` diz quanto veio.

```
search(page: "Iniciação de Pagamentos")   →  { matches: 55, returned: 20 }
```

Ler os 20 e seguir perde 35 regras — 64% do lote.

**Sempre compare `matches` com `returned`.** Se forem diferentes, pagine com `offset` até esgotar. `limit` máximo é 100, então uma página grande cabe em uma chamada com `limit: 100`.

## 5. `field` é igualdade exata contra nomes com caractere invisível

Vários registros têm um zero-width space (U+200B) grudado no fim do nome do campo. A igualdade exata do filtro não os alcança:

```
search(field: "consentId")   →  20 matches, e NENHUM é 1623162886:consentid
```

...embora `1623162886:consentid` exista, com `campo` gravado como `"consentId​"`. Na página *Sem Redirecionamento* isso atinge também `authenticatorAttachment` e outros.

Quando `field` devolver menos do que você espera, refaça com `contains`, que é substring e atravessa o problema.

---

## Protocolo obrigatório de fechamento do catálogo

Antes de declarar um lote completo, execute **as duas conferências**:

1. **Varredura sem filtros restritivos.** Refaça a busca só com `page` (título completo) e `limit: 100`. Compare o conjunto de ids com o que seu catálogo tem. Toda regra presente na varredura e ausente no catálogo precisa de justificativa explícita — versão fora de escopo, papel diferente, endpoint não implementado. "Não apareceu na minha busca" não é justificativa.

2. **Conferência de `matches` vs `returned`** em toda busca que você usou. Qualquer diferença significa que você leu um recorte.

No resumo final, informe quantas regras a varredura encontrou e quantas entraram no lote. Se os números diferirem, diga por quê, regra a regra. **Nunca afirme cobertura completa sem ter feito a varredura** — a skill não tem como sustentar essa afirmação de outro jeito.

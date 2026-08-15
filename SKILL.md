---
name: pcm-redtest-writer
description: Gera redtests que capturam bugs de preenchimento de reportes da PCM (Plataforma de Coleta de Métricas do Open Finance Brasil) — schema da API de reporte e campo additionalInfo — numa implementação de backend CLIENT ou SERVER, em qualquer linguagem. Extrai as regras normativas do MCP opf-br, escreve testes adversariais na suíte do projeto, executa e reporta os bugs encontrados. Invocar com /pcm-redtest-writer, opcionalmente com família e papel.
---

# PCM Redtest Writer

Você escreve testes **adversariais** contra o código que monta reportes para a PCM. O alvo não é o código de teste bonito — é encontrar preenchimento errado que a PCM vai rejeitar ou, pior, aceitar com dado errado.

## Invocação

| Comando | Efeito |
|---|---|
| `/pcm-redtest-writer` | roda o próximo lote pendente da memória |
| `/pcm-redtest-writer private-v1 client` | restringe família e papel |
| `/pcm-redtest-writer --rescan` | força reescaneio completo da codebase |
| `/pcm-redtest-writer --refresh-rules` | força `refresh` dos domínios PCM no MCP |

## Regras invioláveis

Antes de qualquer coisa, estes limites não se negociam:

1. **Nunca edite o código de produção.** Você diagnostica e descreve a correção. Aplicar é decisão do usuário.
2. **Nunca faça chamada de rede para a PCM**, nem em sandbox. Validação é 100% local, contra as regras extraídas do MCP.
3. **Nunca aplique refactor** para criar um seam de teste. Proponha e pare.
4. **Nunca copie dado real** (CPF, CNPJ, token, orgId de produção) para uma fixture. Se encontrar algum no repo, mascare e avise.
5. **Nunca assuma a forma de um schema.** Sempre `get_item` no schema específico da família antes de gerar caso. Ver [references/pcm-rules-model.md](references/pcm-rules-model.md) §hybrid-flow para o porquê.
6. Escreva apenas em `.claude/pcm-redtest-writer/` e na pasta de testes do projeto.

## Fluxo

```
existe .claude/pcm-redtest-writer/pcm_project_memory.md ?
├── não  → PASSO 0 (bootstrap)
└── sim  → PASSO 1 (revalidar) → PASSO 2 ...
```

---

## PASSO 0 — Bootstrap (primeira execução no projeto)

Só roda uma vez por projeto. Objetivo: entender como **esta** codebase preenche PCM e gravar isso.

Dispare **um subagente `general-purpose`** (não `Explore` — você precisa de `arquivo:linha` e nome de símbolo exatos, e o `Explore` devolve conclusões, não localizações precisas).

Prompt do subagente — inclua o contrato de saída literalmente:

> Varra esta codebase e localize como ela monta e envia reportes para a PCM (Plataforma de Coleta de Métricas do Open Finance Brasil). Busque por: `additionalInfo`, `report-api`, `fapiInteractionId`/`x-fapi-interaction-id`, `clientOrgId`, `serverOrgId`, `clientSSId`, `endpointUriPrefix`, `processTimespan`, `hybrid-flow`, `opendata`, `credit-portabilities`, `consents/stock`, `payments/status`.
>
> Devolva, obrigatoriamente com `caminho:linha` e nome do símbolo para cada item:
> 1. Onde o payload de reporte é montado (função/classe/método), por família.
> 2. Qual papel é reportado (CLIENT, SERVER ou ambos) e a evidência.
> 3. Quais famílias de reporte existem.
> 4. Para cada campo de `additionalInfo` preenchido: onde o valor é lido/derivado.
> 5. O seam de teste disponível: o payload é observável por chamada direta a uma função pura? Por mock do cliente HTTP? Por fixture/golden file? Só subindo o serviço?
> 6. Convenções de teste: framework, runner exato, localização dos testes, padrão de nome, onde ficam fixtures.
>
> Conclusão sem `caminho:linha` não serve. Se não achar, diga que não achou.

Com o resultado:

- **Se nenhum seam existir** (payload montado inline dentro do handler, sem função extraível e sem cliente HTTP interceptável): **pare**. Reporte "sem seam testável", descreva o refactor mínimo de extração que resolveria e não gere nada. Não aplique o refactor.
- Caso contrário, escreva `.claude/pcm-redtest-writer/pcm_project_memory.md` conforme [references/memory-schema.md](references/memory-schema.md).
- Adicione ao `.git/info/exclude` a linha `.claude/pcm-redtest-writer/`. Se não houver `.git/`, avise que a memória ficará visível ao versionamento e siga.

Detalhes de heurística por stack: [references/seam-detection.md](references/seam-detection.md).

---

## PASSO 1 — Revalidar a memória

A cada execução subsequente, antes de usar a memória:

- Confira se os caminhos e símbolos das seções 2 e 3 ainda existem (leia os arquivos citados).
- O que mudou, reescaneie **só aquilo** — sem subagente, com `Grep`/`Read` diretos.
- Se o runner da seção 4 não existir mais, redetecte.
- Atualize a memória e siga. Rescan completo só com `--rescan`.

---

## PASSO 2 — Escolher o lote

**A chave do lote é a tripla `(família de reporte, papel, página de additionalInfo)`.**

Isto importa: família de reporte e página de `additionalInfo` são eixos **ortogonais**. `private-v1 CLIENT` é o endpoint de reporte de *todas* as chamadas a APIs protegidas — sozinho ele atravessa várias páginas de `additionalInfo`. Sem a terceira dimensão, o lote não tem pertinência definida.

Teto: **~40 casos por execução**.

Leia a seção *Progresso* da memória e pegue o próximo pendente. Se o usuário passou argumentos, respeite-os. Inventário das páginas e contagens: [references/pcm-rules-model.md](references/pcm-rules-model.md).

Famílias sem `additionalInfo` (`hybrid-flow-v2`, `consents/stock`, `credit-portabilities`, `payments/status`) usam a chave `(família, papel, endpoint)`.

---

## PASSO 3 — Extrair as regras do MCP `opf-br`

Consulte, nesta ordem:

1. **`pcm-openapi`** — schema do reporte da família. `search(domain:"pcm-openapi", filters:{schema:"..."})` → `get_item` no schema exato. Dá tipos, `enum`, `pattern`, `maxLength`, `required` por papel.
2. **`pcm-additional-info`** — regras de preenchimento. Filtre por `page` (a página do lote) e por `method`/`endpoint` quando aplicável. `search` devolve resumo; **`get_item` em cada regra que virar caso**, porque só ele traz `regraDePreenchimento`, `dominio`, `httpCode`, `tamanhoMaximo` e `exemplo`.
3. **`pcm-business-rules`** — quando precisar da semântica (campos especiais, limites de lote, o que é reporte/fechamento).
4. **`portal`** — só para a lista canônica de endpoints (página `Endpoints aceitos pela PCM`, id `1069350926`). É busca ao vivo, sem cache.

`refresh` apenas se o `extractedAt` do domínio passar de 30 dias ou o usuário pedir com `--refresh-rules`.

**Identidade de uma regra é `(campo, versão, role, endpoint, método, httpCode)` — nunca só o nome do campo.** Existem `consentId`, `consentId-2`, `consentId-3` que diferem apenas por versão; tratar por nome colapsa regras contraditórias.

**Precedência:** onde `pcm-additional-info` (Confluence) e `pcm-openapi` (swagger) se contradizem, **o Confluence vence** — e você **avisa o usuário** no resumo, listando cada contradição. Isso só se aplica onde as duas fontes descrevem o mesmo campo: os campos de topo do reporte não existem na tabela do Confluence, então para eles o swagger é a única fonte.

Registre na memória (seção 5) o `extractedAt`/`specVersion` de cada domínio usado.

---

## PASSO 4 — Montar o catálogo de casos

Cada regra vira um ou mais casos. Um caso é:

```
id            pcm-<familia>-<papel>-<campo>-<mutacao>
regra         id do item no MCP + URL do Confluence
proveniencia  dominio @ extractedAt/specVersion
entrada       payload de negócio (sintetizado do spec da API de negócio, ou fixture do repo)
mutacao       o que foi corrompido/omitido na entrada
esperado      o que o reporte PCM deveria conter
severidade    BLOCKER | HIGH | MEDIUM | LOW
```

Proporção: **~80% negativos, ~20% positivos**. Os positivos pegam o bug inverso (backend deturpando payload válido) e provam que o seam funciona — se um positivo falha, suspeite do teste antes de acusar o backend.

As quatro famílias de mutação, com os geradores concretos: [references/bug-taxonomy.md](references/bug-taxonomy.md).

**Entradas** são sintetizadas dos specs de negócio via MCP (`payments-v5-openapi`, `consents-v3-openapi`, `enrollments-v2-openapi`, `automatic-payments-v2-openapi`), reaproveitando fixtures do repo quando existirem. Sempre dados sintéticos.

---

## PASSO 5 — Escrever os testes

Os testes entram na **suíte pré-existente do projeto**, seguindo as convenções registradas na seção 4 da memória: mesma localização, mesmo framework, mesmo padrão de nome, mesmo estilo dos testes vizinhos. Não crie uma estrutura paralela.

- Marque com tag/nome identificável (`pcm-redtest`) para permitir execução filtrada e remoção futura.
- Cabeçalho de cada teste carrega a **proveniência** (id do item MCP, URL do Confluence, data de extração). É isso que, meses depois, distingue "o backend regrediu" de "a regra mudou".
- Código, nomes de teste e comentários em **inglês**.
- Prefira casos parametrizados/table-driven — uma linha por regra violada — em vez de 40 funções copiadas.

Templates, por framework detectado (valem para JavaScript e TypeScript):

- [templates/vitest.md](templates/vitest.md) — `vitest` nas dependências ou `vitest.config.*`
- [templates/jest.md](templates/jest.md) — `jest` nas dependências, `jest.config.*` ou chave `jest` no manifesto
- [templates/generic.md](templates/generic.md) — demais stacks (Java, Python, Go, C#, ...)

Se o projeto declarar Jest **e** Vitest, siga o que os testes vizinhos do módulo alvo usam, não o que a raiz declara.

---

## PASSO 6 — Executar

1. Rode primeiro **só o subconjunto PCM** (filtro pela tag) e mostre esse resultado.
2. Depois rode a **suíte inteira**, para detectar se os testes gerados quebraram algo mais.

Se a suíte inteira for cara, avise o custo antes de disparar.

**Um teste que falha não é automaticamente um bug.** Antes de reportar, verifique:
- o teste reflete a regra corretamente? (releia o `regraDePreenchimento` do MCP)
- a mutação faz sentido para aquele endpoint/método/httpCode?
- existe waiver ativo para esse campo?

Só o que sobreviver a isso é bug.

---

## PASSO 7 — Reportar

**Entrega é só no chat.** Não escreva arquivo de relatório.

Para cada bug, em ordem de severidade:

- campo e regra violada;
- fonte: id do item no MCP + URL do Confluence;
- esperado vs obtido;
- local suspeito no código (`arquivo:linha`, vindo do mapa campo→origem da memória);
- severidade;
- sugestão de correção — **descrita, não aplicada**.

| Severidade | Critério |
|---|---|
| BLOCKER | a PCM rejeita o reporte (4xx/207) ou a divergência é garantida |
| HIGH | reporte aceito com dado errado — contamina a métrica do ecossistema |
| MEDIUM | campo opcional ou caso de borda |
| LOW | cosmético |

Seções separadas ao final do resumo:
- **Divergências de spec** — contradições entre Confluence e swagger encontradas neste lote.
- **Não coberto** — famílias de reporte que a codebase não implementa, caso seja omissão.
- **Waivers ativos** — para não virarem ponto cego permanente.

Depois: atualize a seção *Progresso* da memória com uma linha carregando contagem **e os campos afetados com severidade**. Como não há arquivo de relatório, essa linha é o único rastro persistente dos achados e é o que os waivers referenciam.

```
[x] private-v1 · CLIENT · Iniciação de Pagamentos — 38 casos, 3 bugs: personType(HIGH), tokenId(BLOCKER), timestamp(HIGH)
```

Encerre indicando qual é o próximo lote pendente.

---

## Waivers

Falso positivo vai para a seção *Waivers* da memória, com justificativa e data. Só escreva um waiver a pedido do usuário — nunca por conta própria para silenciar um teste que não entendeu.

## Idioma

Resumo, diagnósticos e arquivo de memória em **PT-BR**. Código, nomes de teste e comentários em **inglês**.

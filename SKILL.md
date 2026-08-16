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
| `/pcm-redtest-writer /consents` ou `... v4/consents` | restringe ao endpoint — vira o recorte do lote (PASSO 2) |
| `/pcm-redtest-writer --rescan` | força reescaneio completo da codebase |
| `/pcm-redtest-writer --refresh-rules` | força `refresh` dos domínios PCM no MCP |

## Regras invioláveis

Antes de qualquer coisa, estes limites não se negociam:

1. **Nunca edite o código de produção.** Você diagnostica e descreve a correção. Aplicar é decisão do usuário.
2. **Nunca faça chamada de rede para a PCM**, nem em sandbox. Validação é 100% local, contra as regras extraídas do MCP.
3. **Nunca aplique refactor** para criar um seam de teste. Proponha e pare.
4. **Nunca copie dado real** (CPF, CNPJ, token, orgId de produção) para uma fixture. Se encontrar algum no repo, mascare e avise.
5. **Nunca assuma a forma de um schema.** Sempre `get_item` no schema específico da família antes de gerar caso. Ver [references/pcm-rules-model.md](references/pcm-rules-model.md) §hybrid-flow para o porquê.
6. **Nunca invente a forma da API interna.** Assinatura de função, nome de parâmetro, campo de DTO: leia antes de chamar. Se o dado que a regra exige não entra no seam, isso é **achado a reportar**, não argumento a inventar. Ver [references/seam-detection.md](references/seam-detection.md) §Seam sub-parametrizado.
7. **Escreva apenas em `.claude/pcm-redtest-writer/` e na pasta de testes do projeto.** Manifesto (`package.json`, `pom.xml`, `pyproject.toml`, ...), lockfile e config de runner ficam **fora** disso — só toque neles pelo caminho do PASSO 0 §*Projeto sem suíte de testes*, com autorização explícita do usuário nesta execução.

## Fluxo

```
existe .claude/pcm-redtest-writer/pcm_project_memory.md ?
├── não  → PASSO 0 (bootstrap)
└── sim  → PASSO 1 (revalidar) → PASSO 2 ...
```

---

## PASSO 0 — Bootstrap (primeira execução no projeto)

Só roda uma vez por projeto. Objetivo: entender como **esta** codebase preenche PCM e gravar isso.

**Quem varre depende do grep discriminante.** Antes de delegar, rode você mesmo os termos de [references/seam-detection.md](references/seam-detection.md) — `endpointUriPrefix`, `clientSSId`, `processTimespan`, `additionalInfo`, `report-api`. Esse grep é o passo 1 de qualquer scan; fazê-lo no seu contexto não custa nada e decide o resto:

| Resultado do grep | Quem varre |
|---|---|
| hits concentrados em poucos arquivos, que você abre inteiros e ainda sobra janela para os `get_item` do PASSO 3 e a escrita dos testes | você, com `Grep`/`Read` diretos |
| hits espalhados por muitos módulos ou pacotes, ou **nenhum hit** | subagente |
| dúvida | subagente |

Nenhum hit vai para o subagente, não para o caminho direto: ausência de sinal é o caso que mais precisa de exploração ampla, não o mais barato. O subagente é o **padrão**; o caminho direto é exceção para quando a superfície PCM já cabe na sua janela. O contrato de saída é o mesmo nos dois casos — "conclusão sem `caminho:linha` não serve" vale igual quando quem varre é você.

Quando for o subagente, dispare **um `general-purpose`** (não `Explore` — você precisa de `arquivo:linha` e nome de símbolo exatos, e o `Explore` devolve conclusões, não localizações precisas).

Prompt do subagente — inclua o contrato de saída literalmente:

> Varra esta codebase e localize como ela monta e envia reportes para a PCM (Plataforma de Coleta de Métricas do Open Finance Brasil). Busque por: `additionalInfo`, `report-api`, `fapiInteractionId`/`x-fapi-interaction-id`, `clientOrgId`, `serverOrgId`, `clientSSId`, `endpointUriPrefix`, `processTimespan`, `hybrid-flow`, `opendata`, `credit-portabilities`, `consents/stock`, `payments/status`.
>
> Devolva, obrigatoriamente com `caminho:linha` e nome do símbolo para cada item:
> 1. Onde o payload de reporte é montado (função/classe/método), por família.
> 2. Qual papel é reportado (CLIENT, SERVER ou ambos) e a evidência.
> 3. Quais famílias de reporte existem.
> 4. Para cada campo de `additionalInfo` preenchido: onde o valor é lido/derivado.
> 5. O seam de teste disponível: o payload é observável por chamada direta a uma função pura? Por mock do cliente HTTP? Por fixture/golden file? Só subindo o serviço? Para o seam escolhido, transcreva a **assinatura exata** — nome e tipo de cada parâmetro — e diga o que chega nela e o que **não** chega: request, response, headers, contexto de sessão.
> 6. Convenções de teste: framework, runner exato, localização dos testes, padrão de nome, onde ficam fixtures. **Se não houver suíte nem runner, diga isso explicitamente** e informe se a stack traz runner embutido (`go test`, `python -m unittest`, `node --test`).
>
> Conclusão sem `caminho:linha` não serve. Se não achar, diga que não achou.

Com o resultado:

- **Se nenhum seam existir** (payload montado inline dentro do handler, sem função extraível e sem cliente HTTP interceptável): **pare**. Reporte "sem seam testável", descreva o refactor mínimo de extração que resolveria e não gere nada. Não aplique o refactor.
- **Se o seam existir mas não receber os dados que as regras exigem** (assinatura sem o request, por exemplo): não invente parâmetro. Siga o roteiro de [references/seam-detection.md](references/seam-detection.md) §Seam sub-parametrizado — outro produtor, achado, ou nível 2.
- Caso contrário, escreva `.claude/pcm-redtest-writer/pcm_project_memory.md` conforme [references/memory-schema.md](references/memory-schema.md).
- Adicione ao `.git/info/exclude` a linha `.claude/pcm-redtest-writer/`. Se não houver `.git/`, avise que a memória ficará visível ao versionamento e siga.

Detalhes de heurística por stack: [references/seam-detection.md](references/seam-detection.md).

### Projeto sem suíte de testes

Seam e runner são precondições **independentes**: uma é conseguir ver o payload, outra é ter com que executar a asserção. Um builder puro num repo sem framework e sem script de teste satisfaz a primeira e reprova na segunda — e o PASSO 5, que manda escrever "na suíte pré-existente", não tem onde se apoiar. Quando o scan devolver isso, pare aqui e resolva nesta ordem:

| # | Situação | O que fazer |
|---|---|---|
| 1 | A stack já traz runner sem instalar nada e sem tocar no manifesto — `go test ./...`, `python -m unittest discover`, `node --test` (Node ≥20) | use, registre o comando na seção 4 da memória e siga normalmente |
| 2 | Só dá para executar instalando dependência, editando manifesto/lockfile ou criando config de runner | **pare e peça autorização** (abaixo) |
| 3 | Autorização negada | não escreva teste que não vai rodar. Entregue no chat o catálogo de casos do lote. Se o usuário pedir os arquivos mesmo assim, escreva, marque `[~]` no Progresso e não reporte achado algum |

Instalar framework é a mesma classe de decisão que o refactor de seam: você propõe, o usuário decide. A diferença é que aqui nada de produção é tocado e a mudança é reversível — por isso existe caminho de "sim", mas ele é explícito, mostrado antes e vale só para esta execução:

> Este projeto não tem suíte nem runner. Para executar os redtests preciso de `npm i -D jest@29` e da linha `"test": "jest"` em `package.json#scripts`. Isso altera `package.json` e o lockfile e cria `node_modules` — fora do que escrevo por conta própria. Autoriza? Não toco em código de produção nem em config existente.

Com o "sim": aplique o **mínimo** — uma dependência, um script, nenhum arquivo de config se o default do runner bastar — e registre na seção 4 da memória `Suíte: inexistente antes da skill · bootstrap autorizado em <data> · <o que foi adicionado>`. Escolha o runner mais barato de remover, não o mais completo: o usuário pode querer desfazer.

**Teste não executado não gera achado.** Se o lote não rodou, o PASSO 7 reporta zero bugs e diz por quê — nunca infira bug de teste escrito e não executado.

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

**O endpoint é o quarto componente, opcional.** A chave completa é `(família, papel, página[, endpoint])`. O endpoint entra em duas situações:

| Situação | Efeito |
|---|---|
| O usuário invocou com um endpoint | ele **é** o recorte do lote, mesmo que a página inteira coubesse no teto. Respeite o pedido; não amplie por sobrar espaço |
| A página estourou o teto de ~40 casos | subdivida por endpoint e registre cada sub-lote separadamente no Progresso |

Ao restringir por endpoint, filtre no MCP por **fragmento curto e sem versão** (`/consents`, não `/open-banking/payments/v4/consents`) — a base guarda `vx` no lugar da versão. Ver [references/mcp-query-traps.md](references/mcp-query-traps.md) §2.

Registre o endpoint na linha de Progresso quando ele fizer parte da chave:
`[x] private-v1 · CLIENT · Iniciação de Pagamentos · /consents — 37 casos, 7 bugs`

Teto: **~40 casos por execução**. É teto, não cota: uma página de 9 regras gera ~9 casos e o lote está completo. Nunca gere caso redundante para "encher" o lote.

Leia a seção *Progresso* da memória e pegue o próximo pendente. Se o usuário passou argumentos, respeite-os. Inventário das páginas e contagens: [references/pcm-rules-model.md](references/pcm-rules-model.md).

Famílias sem `additionalInfo` (`hybrid-flow-v2`, `consents/stock`, `credit-portabilities`, `payments/status`) usam a chave `(família, papel, endpoint)`, onde o endpoint é obrigatório.

---

## PASSO 3 — Extrair as regras do MCP `opf-br`

Consulte, nesta ordem:

1. **`pcm-openapi`** — schema do reporte da família. `search(domain:"pcm-openapi", filters:{schema:"..."})` → `get_item` no schema exato. Dá tipos, `enum`, `pattern`, `maxLength`, `required` por papel.
2. **`pcm-additional-info`** — regras de preenchimento. `search` devolve resumo; **`get_item` em cada regra que virar caso**, porque só ele traz `regraDePreenchimento`, `dominio`, `httpCode`, `tamanhoMaximo` e `exemplo`.

   ⚠️ **Os filtros deste domínio perdem regras em silêncio.** São cinco armadilhas confirmadas — `method` não casa com `metodos: ["Todos"]`, `endpoint` guarda `vx` no lugar da versão, `page` é substring e funde duas páginas, o retorno é truncado em 20 por padrão, e `field` não alcança nomes com caractere invisível. **Leia [references/mcp-query-traps.md](references/mcp-query-traps.md) antes de fechar o catálogo, e execute o protocolo de conferência que está lá.** Sem isso você não tem como afirmar cobertura completa.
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

Isso é mistura de **tipo de caso**, não previsão de vermelho/verde: um caso negativo contra backend correto passa verde por construção. E é derivada das regras, não de uma cota — cada regra do lote vira um ou mais casos, e acabou. Se o lote tem 9 regras, tem ~9 casos; nunca invente mutação redundante para engordar a contagem. Quando várias regras compartilham a mesma causa raiz provável, gere o caso de cada uma assim mesmo — na suíte cada teste é guarda de regressão da sua regra —, mas lembre que no PASSO 7 elas se consolidam em **um** achado.

As quatro famílias de mutação, com os geradores concretos: [references/bug-taxonomy.md](references/bug-taxonomy.md).

**Entradas** são sintetizadas dos specs de negócio via MCP (`payments-v5-openapi`, `consents-v3-openapi`, `enrollments-v2-openapi`, `automatic-payments-v2-openapi`), reaproveitando fixtures do repo quando existirem. Sempre dados sintéticos.

---

## PASSO 5 — Escrever os testes

Os testes entram na **suíte pré-existente do projeto**, seguindo as convenções registradas na seção 4 da memória: mesma localização, mesmo framework, mesmo padrão de nome, mesmo estilo dos testes vizinhos. Não crie uma estrutura paralela.

Se o projeto não tinha suíte, você chegou aqui pelo PASSO 0 §*Projeto sem suíte de testes*, com runner combinado — e não há vizinhos para imitar. Nesse caso as convenções são estas, e você as registra na memória como sendo suas: um arquivo por página de `additionalInfo`, na pasta de teste padrão do runner, casos parametrizados, tag `pcm-redtest:` no nome da suíte, cabeçalho de proveniência. Nada de config extra além do que o runner exige para rodar.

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

**Um teste que falha não é automaticamente um bug.** Toda falha — do subconjunto PCM e da suíte inteira — recebe **um veredito registrado**, com evidência. Falha sem veredito não vira achado nem some.

| Veredito | Quando | Evidência obrigatória | Destino |
|---|---|---|---|
| `BUG` | a regra foi lida certo, a mutação cabe naquela combinação e não há waiver | id da regra no MCP, relido no `get_item` | PASSO 7 |
| `TESTE ERRADO` | a expectativa ou a mutação deturpa o `regraDePreenchimento` | o trecho da regra que contradiz o teste | corrija o teste e rode só o filtro PCM de novo; se seguir vermelho, vira `BUG` |
| `FORA DE ESCOPO` | a mutação não se aplica àquela combinação — campo CLIENT-only em reporte SERVER, campo de v5 em v4, httpCode que a regra não cobre | a tupla `(campo, versão, role, endpoint, método, httpCode)` que não bate | remova o caso do lote |
| `EXCLUSÃO VERIFICADA` | teste certo, regra certa, backend certo: o campo é preenchido fora do seam observado (gateway, middleware, interceptor) | o `arquivo:linha` que você **abriu e conferiu** | registre na seção 6 da memória |
| `WAIVER ATIVO` | o campo já está na seção 6 da memória | a linha do waiver e sua data | sai do relatório de bugs, entra em *Waivers e exclusões ativos* |
| `RUÍDO DE STACK` | quebrou por razão alheia à PCM: ESM, `ts-jest`, fake timer global, fixture, seam frágil | `arquivo:linha` da causa | corrija se for no código de teste; senão reporte como impedimento, não como bug |
| `COLATERAL` | teste **pré-existente** ficou vermelho por causa dos gerados | nome do teste e o que os gerados tocaram | ajuste ou reverta o teste gerado — nunca o pré-existente |

Positivo vermelho é `TESTE ERRADO` até prova em contrário: suspeite do seam ou do payload sintetizado antes de acusar o backend.

**Asserção tautológica não é bug nem teste válido.** Se o valor esperado é exatamente o que a fixture injetou e a implementação é passthrough, o caso não prova nada — veredito `TESTE ERRADO`, remova. Redtest mira a **transformação**: derivação, normalização, default, omissão, corte da lista no primeiro item.

**O que não sobrevive não pode evaporar.** Filtrar sem registrar condena a próxima execução a refazer a mesma verificação do zero — os testes gerados continuam na suíte e voltam a falhar em toda rodada.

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

**Consolide por causa raiz antes de listar.** Falhas que passam pela mesma linha são **um** bug com N sintomas, não N bugs. Agrupe as vermelhas cujo local suspeito coincide e reporte **um item por causa raiz**: a causa em `arquivo:linha` com a correção descrita uma só vez, os campos afetados como evidência (cada um com sua regra e fonte), e severidade do grupo igual à maior entre os sintomas. Uma assinatura que não recebe o request não vira "6 bugs HIGH" — vira um bug HIGH cujos 6 campos vazios provam que ele é real. Contar sintoma como bug infla o resumo e esconde que a correção é uma linha.

Os testes do grupo **permanecem todos na suíte**: depois da correção cada um vira guarda de regressão da sua regra. Redundância no relatório é ruído; na suíte é cobertura.

Abra a lista com uma linha de contagem: `N casos · V vermelhos · C causas raiz distintas`.

| Severidade | Critério |
|---|---|
| BLOCKER | a PCM rejeita o reporte (4xx/207) ou a divergência é garantida |
| HIGH | reporte aceito com dado errado — contamina a métrica do ecossistema |
| MEDIUM | campo opcional ou caso de borda |
| LOW | cosmético |

Seções separadas ao final do resumo. Cada uma tem destino persistente próprio — respeite-o, ou o item vira trabalho refeito na próxima execução:

| Seção | No chat | Onde persiste |
|---|---|---|
| **Triagem** | uma linha por falha que **não** virou bug: caso, veredito, evidência. Sem isso o descarte é invisível e vira ponto cego | vereditos `EXCLUSÃO VERIFICADA` na memória §6; os demais morrem com a execução, por desenho |
| **Cobertura** | quantas regras a varredura do MCP encontrou vs. quantas entraram no lote, e a justificativa de cada ausente | memória §7 |
| **Divergências de spec** | as já mapeadas em [references/pcm-rules-model.md](references/pcm-rules-model.md) entram **por nome, uma linha, sem re-explicar**; só divergência **nova** ganha parágrafo | nenhum lugar — a regra 7 proíbe você escrever em `references/`. Proponha ao usuário a linha pronta para acrescentar à tabela |
| **Não coberto** | famílias que a codebase não implementa, caso seja omissão | memória §1, linha `Famílias não implementadas` |
| **Waivers e exclusões ativos** | uma linha cada, com a evidência que a sustenta | memória §6 — já estão lá. Cite, não recopie |

O resumo do chat morre; **o registro não**. O que sobrevive à sessão são os **testes gerados** — que carregam a proveniência no cabeçalho e, falhando, reafirmam campo, regra e esperado vs obtido a cada rodada — e a **memória**. Escreva o resumo sabendo disso: não re-derive no chat o que a referência já traz pronto, não deixe morrer no chat o que a memória precisa guardar.

Depois, atualize a memória em três pontos:

- **§8 Achados** — uma linha por bug: lote, campo, severidade, id da regra, `arquivo:linha` suspeito, estado. É o que, daqui a três meses, distingue bug novo de bug conhecido.
- **§7 Progresso** — uma linha por lote: chave, nº de casos, nº de bugs. É índice, não registro. **A contagem sai de contar as linhas da §8**, nunca da sua lembrança do resumo — escreva a §8 primeiro e conte depois. Contagem que não bate com a enumeração é o erro clássico aqui.
- **§1 Identidade** — famílias detectadas e não implementadas, se houver.

```
## 7. Progresso
[x] private-v1 · CLIENT · Iniciação de Pagamentos · /consents — 37 casos, 7 bugs

## 8. Achados
| Lote | Campo | Sev | Regra | Origem | Estado |
| IP·CLIENT | tokenId | BLOCKER | 1621622796:tokenid | src/pcm.js:48 | aberto 2026-08-16 |
```

Encerre indicando qual é o próximo lote pendente.

---

## Waivers e exclusões verificadas

Uma falha filtrada no PASSO 6 tem três desfechos, e só um deles é waiver:

| Desfecho | Quando | O que fazer |
|---|---|---|
| **Corrigir o caso** | o teste leu a regra errado, a mutação não se aplica àquela combinação, ou a asserção é tautológica | conserte ou remova o teste na mesma execução e diga no resumo qual caso caiu e por quê. Nada vai para a memória — o teste corrigido já é o registro |
| **Exclusão verificada** | o teste está certo e a regra está certa, mas o backend também está: o campo é preenchido fora do seam observado | registre na seção 6 da memória, **por conta própria**, com a evidência `arquivo:linha` que você de fato abriu e conferiu, mais a data |
| **Waiver** | o usuário decide conviver com uma divergência que você já reportou como bug | registre na seção 6 **só a pedido dele**, com a justificativa que ele deu e a data |

**Nunca escreva waiver por conta própria para silenciar um teste que não entendeu.** Não entender é motivo para reportar com a incerteza declarada, não para arquivar. Sem evidência `arquivo:linha` conferida não existe exclusão — existe bug candidato.

A diferença operacional está no que cada registro faz na execução seguinte:

- **Waiver silencia.** Enquanto ativo, o campo sai do relatório de bugs.
- **Exclusão verificada não silencia** — ela troca re-derivação por reconferência. Você reabre o `arquivo:linha` citado e vê se ainda faz o que a nota diz. Se faz, a falha sai do relatório *citando a exclusão*; se o arquivo mudou ou sumiu, a exclusão morre e a falha volta a ser candidata a bug.

Formato na seção 6. O rótulo é obrigatório em entrada nova; entrada sem rótulo, vinda de memória antiga, é waiver:

```
[exclusão] authorisationFlow default — preenchido pelo gateway antes do builder,
           verificado em infra/gateway/pcm-enricher.ts:19 (2026-08-15)
[waiver]   naturezaJuridica com 3 dígitos — usuário aceita até a correção do
           provedor de cadastro (2026-08-16)
```

Os dois aparecem no resumo de toda execução — é o que impede que virem ponto cego permanente.

## Idioma

Resumo, diagnósticos e arquivo de memória em **PT-BR**. Código, nomes de teste e comentários em **inglês**.

# Especificação — Skill `pcm-redtest-writer`

> Versão 1 · 2026-08-15 · derivada do questionário de definição.
> Objetivo: gerar redtests que capturem bugs de **preenchimento de reportes PCM** (schema da API + `additionalInfo`) numa implementação de backend, de forma agnóstica a linguagem e codebase.

---

## 1. Objetivo e escopo

A skill ataca **um** problema: o backend está preenchendo errado os reportes que envia para a Plataforma de Coleta de Métricas do Open Finance Brasil. Ela extrai as regras normativas do MCP `opf-br`, transforma cada regra em casos de teste adversariais, escreve esses testes na suíte do projeto, executa e reporta os bugs encontrados.

**Fluxo:**

```
prompt do usuário
  └─> scan da codebase (1ª vez)
        └─> pcm_project_memory.md
              └─> extração de regras (MCP opf-br)
                    └─> catálogo de casos
                          └─> testes na suíte do projeto
                                └─> execução
                                      └─> resumo de bugs no chat
```

**Em escopo:** preenchimento de campos de topo do reporte e de `additionalInfo`, para as famílias de reporte que a codebase implementa, no papel (CLIENT/SERVER) que ela implementa.

**Fora de escopo (decisão explícita):**
- Bugs de divergência CLIENT × SERVER (casamento de reportes por `fapiInteractionId`).
- Envio real de reportes para a PCM, mesmo em sandbox — validação é 100% local.
- Correção do código de produção — a skill diagnostica, nunca edita o preenchimento.

---

## 2. Fluxo de execução

### 2.1 Primeira execução no projeto (sem memória)

1. Detecta se está num repositório git e qual a stack.
2. **Dispara um subagente de exploração** (`general-purpose`, não `Explore` — é preciso arquivo:linha e nome de símbolo exatos, não apenas conclusões) para varrer a codebase atrás de:
   - onde o payload PCM é montado (busca por `additionalInfo`, `report-api`, `clientOrgId`, `fapiInteractionId`, `serverOrgId`, `endpointUriPrefix`, `processTimespan`, nomes de família de reporte);
   - qual papel (CLIENT/SERVER) é reportado — deduzido do campo `role`, dos endpoints usados e da direção das chamadas;
   - quais famílias de reporte existem (`/report-api/v1/private/report`, `/report-api/v2/hybrid-flow/*`, `/report-api/v1/opendata/report`, `/report-api/v1/consents/stock`, `/report-api/v1/credit-portabilities/*`, `/report-api/v1/payments/status`);
   - o **seam de teste** disponível (§3);
   - convenções da suíte de testes: runner, localização, naming, fixtures.

   **Contrato de saída obrigatório do subagente:** para cada achado, `caminho:linha` + nome do símbolo. Conclusão sem localização precisa é rejeitada e o scan é refeito.
3. Escreve `pcm_project_memory.md` (§4).
4. Adiciona o arquivo ao `.git/info/exclude`.
5. Segue para a geração do primeiro lote.

### 2.2 Execuções seguintes

1. Lê `pcm_project_memory.md`.
2. **Revalida** os caminhos e símbolos citados (arquivo existe? função ainda tem esse nome?). Só o que mudou é reescaneado — refresh incremental, sem subagente.
3. Lê a seção *Progresso* e escolhe o próximo lote pendente.
4. Gera → executa → reporta.
5. Atualiza *Progresso* na memória.

Rescan completo só com pedido explícito.

### 2.3 Invocação

- `/pcm-redtest-writer` — roda o próximo lote pendente automaticamente.
- `/pcm-redtest-writer private-v1 client` — restringe família e papel.
- `/pcm-redtest-writer --rescan` — força reescaneio completo da codebase.
- `/pcm-redtest-writer --refresh-rules` — força `refresh` dos domínios PCM no MCP.

---

## 3. Detecção do seam de observação

A skill precisa conseguir **ver** um payload PCM para asserir sobre ele. Ela detecta automaticamente, nesta ordem de preferência:

| Prioridade | Seam | Como é detectado |
|---|---|---|
| 1 | Builder/mapper puro | função ou classe que retorna o objeto de reporte, sem I/O — chamável direto em unit test |
| 2 | Cliente HTTP interceptável | camada que faz POST para a PCM, mockável por spy/mock server |
| 3 | Golden files / fixtures | payloads PCM já commitados como snapshot |
| 4 | Integração/container | serviço precisa subir para o payload ser observável |

**Se nenhum seam existir** (payload montado inline dentro do handler): a skill **para**, reporta "sem seam testável" e descreve o refactor mínimo de extração necessário. Não aplica o refactor.

O seam escolhido, com arquivo:linha e símbolo, é o dado mais importante do arquivo de memória.

---

## 4. Arquivo de memória

**Caminho:** `.claude/pcm-redtest-writer/pcm_project_memory.md` dentro do repo alvo.

> Ajuste em relação ao decidido no questionário (`.claude/skills/pcm-redtest-writer/`): criar um diretório sem `SKILL.md` sob o caminho de descoberta de skills do projeto arrisca colidir com — ou sombrear — a skill global de mesmo nome, já que skills com escopo de diretório têm precedência sobre as não-escopadas. `.claude/pcm-redtest-writer/` preserva a intenção ("pasta da skill, dentro do projeto"), mantém uma única linha no `.git/info/exclude` e elimina o risco.

**Não versionado:** entrada adicionada em `.git/info/exclude` (não altera o `.gitignore` compartilhado do time). Se o diretório não for repositório git, a skill avisa e segue sem ignorar.
**Idioma:** PT-BR.

```markdown
# PCM Project Memory
<!-- pcm-redtest-writer | schema v1 | <data> -->

## 1. Identidade
Papéis implementados: CLIENT
Famílias de reporte: private-v1, hybrid-flow-v2
APIs de negócio cobertas: payments v4+v5, consents v3

## 2. Onde o payload PCM nasce
| Família | Local | Símbolo | Seam |
| private-v1 | src/pcm/builder.ts:88 | buildClientReport() | unit |

## 3. Mapa campo → origem
additionalInfo.consentId   <- consent-mapper.ts:41 (lê data.consentId)
additionalInfo.personType  <- consent-mapper.ts:57 (checa businessEntity)

## 4. Convenções de teste
Runner: npm test -- --testPathPattern pcm-redtest
Framework: Vitest
Fixtures: test/fixtures/

## 5. Snapshot das regras
pcm-openapi @ commit 8a7f7b0 | pcm-additional-info @ 2026-08-15 | pcm-business-rules @ 2026-08-15

## 6. Waivers
- authorisationFlow default: coberto pelo gateway (2026-08-15, justificativa)

## 7. Progresso
[x] private-v1 · CLIENT · Iniciação de Pagamentos — 38 casos, 3 bugs: personType(HIGH), tokenId(BLOCKER), timestamp(HIGH)
[ ] private-v1 · CLIENT · DC - Consentimento
[ ] hybrid-flow-v2 · CLIENT · redirect-to-server
```

A linha de progresso carrega contagem **e os campos afetados com severidade** — é o único rastro persistente dos achados (a entrega é só no chat, sem arquivo de relatório) e é o que os waivers da seção 6 referenciam.

**Não contém:** credenciais, tokens, CPF/CNPJ ou qualquer dado real encontrado no repo.

---

## 5. Fonte das regras (MCP `opf-br`)

### 5.1 Domínios consultados

| Domínio | Uso |
|---|---|
| `pcm-openapi` | schema dos reportes: tipos, `enum`, `pattern`, `maxLength`, `required` por papel |
| `pcm-additional-info` | 138 regras de obrigatoriedade e preenchimento do `additionalInfo`, por campo/versão/papel/endpoint/método/httpCode |
| `pcm-business-rules` | semântica de reporte, campos especiais, limites de lote |
| specs de negócio (`payments-v5-openapi`, `consents-v3-openapi`, `enrollments-v2-openapi`, `automatic-payments-v2-openapi`) | síntese dos payloads de entrada que alimentam os testes |
| `portal` (busca ao vivo) | **lista canônica de endpoints aceitos pela PCM** — página `Endpoints aceitos pela PCM`, id `1069350926`, v1.05. Não é um dos 25 domínios estruturados; só é alcançável por `search(domain: "portal")` + `get_item`. É o único oráculo do caso "`endpoint` com path da request" (§7.4) — sem ele, esse gerador não tem contra o que asserir. |

### 5.2 Identidade de uma regra

A chave é **`(campo, versão, role, endpoint, método, httpCode)`** — nunca só o nome do campo. O domínio tem registros como `consentId`, `consentId-2` e `consentId-3` que diferem apenas pela versão; tratar por nome colapsaria regras contraditórias.

### 5.3 Precedência em caso de conflito

**A tabela do Confluence (`pcm-additional-info`) sempre vence** sobre o swagger (`pcm-openapi`) — e a skill **avisa o usuário** no resumo, listando cada contradição encontrada.

Ressalva importante: a precedência só se aplica onde **ambas** as fontes descrevem o mesmo campo. Campos de topo do reporte (`endpoint`, `timestamp`, `statusCode`, `processTimespan`, `endpointUriPrefix`, `clientSSId`, `fapiInteractionId`) não existem na tabela do Confluence — para eles o swagger é a única fonte.

Contradições já identificadas, que a skill deve reportar de saída:
- `companyProfileInfo.naturezaJurídica` (com acento, swagger) vs `naturezaJuridica` (sem acento, Confluence);
- enums com espaço espúrio no swagger: `" FIDO_FLOW"`, `"CIBA_FLOW "`, `" NONE"` em `dropReason`.

### 5.4 Hybrid flow **não** espelha o reporte private

Verificado no MCP: `HybridFlowClientRedirectToServerReportRequest` é um **array** (`maxItems: 1000`, contra 5.000 do private) de objetos com campos totalmente distintos — `consentId`, `uriAuthorizationEndpoint`, `platform`, `osVersion`, `os`, `timestamp`, `clientOrgId`. **Não existe `additionalInfo`, nem `role`, nem `endpoint`, nem `statusCode`.**

Armadilhas específicas dessa família, que a skill deve tratar como casos de teste:

- `platform` aqui é `BROWSER | APP` — enum **diferente** do `additionalInfo.platform` do reporte private (`ANDROID | BROWSER | CROSS_PLATFORM | IOS`). Reusar um pelo outro é bug garantido.
- `clientOrgId` tem semântica **invertida**: deve ir **vazio** quando o reporte é da própria instituição, e preenchido apenas quando a instituição mãe reporta por uma filha. No private, `clientOrgId` é obrigatório e identifica quem disparou a chamada.
- No swagger, as descrições de `os` e `osVersion` estão **trocadas** (`os` diz "Versão do Sistema Operacional", `osVersion` diz "Sistema Operacional") — entra na lista de divergências de spec a reportar.
- `uriAuthorizationEndpoint` deve ser truncado em 200 caracteres, sem parâmetros da receptora.

**Regra para a skill:** nunca assumir a forma de um schema de família não-private. Sempre `get_item` no schema específico antes de gerar qualquer caso.

### 5.5 Snapshot e frescor

Cada teste gerado carrega, em comentário de cabeçalho, a **proveniência**: id do item no MCP, URL do Confluence e data de extração/versão da spec. Assim uma falha futura distingue "backend regrediu" de "regra mudou".

`refresh` do MCP é chamado apenas se o cache do domínio passar de 30 dias ou sob pedido. O resumo sempre informa a data das regras usadas.

---

## 6. Escopo de um lote

Atenção a uma armadilha: **família de reporte e página de `additionalInfo` são eixos ortogonais**. `private-v1 CLIENT` é o endpoint de reporte de *todas* as chamadas a APIs protegidas — ele atravessa várias páginas de `additionalInfo` de uma vez. Por isso a chave do lote é a tripla:

> **lote = (família de reporte, papel, página de `additionalInfo`)** — teto de ~40 casos.

Inventário real das 138 regras, verificado no MCP (`pcm-additional-info`, 12 páginas):

| Página | Regras | Papéis |
|---|---|---|
| Pagamentos Automáticos | 42 | 41 CLIENT · 1 SERVER |
| Iniciação de Pagamentos (v4/v5) | 33 | 32 CLIENT · 1 SERVER |
| Iniciação de Pagamentos Sem Redirecionamento | 22 | 21 CLIENT · 1 SERVER |
| DC - Consentimento (v3) | 9 | 8 CLIENT · 1 SERVER |
| DC - Recursos (v3) | 7 | CLIENT |
| DC - Investimentos (v1) | 6 | CLIENT |
| Segurança (SG) | 6 | CLIENT |
| DC - Operações de Crédito (v2) | 5 | CLIENT |
| DC - Câmbio (v1) · DC - Cartão de Crédito (v2) · DC - Contas (v2) · DC - Dados Cadastrais (v2) | 2 cada | CLIENT |

Cada página vira um lote naturalmente cappável. As três maiores podem ser subdivididas por endpoint quando estourarem o teto.

**Famílias sem `additionalInfo`:** `hybrid-flow-v2` não tem o campo — seu payload é um array plano (§5.5). Para ela o lote é `(família, papel, endpoint)`, com os 6 endpoints de hybrid flow. Idem para `consents/stock`, `credit-portabilities` e `payments/status`, cujos schemas devem ser lidos do swagger antes de gerar.

Papel e famílias são **detectados da codebase**; famílias não implementadas são listadas no resumo como "não coberto", caso seja omissão.

---

## 7. Taxonomia de bugs

Todas as quatro famílias estão em escopo. Proporção: **~80% casos negativos, ~20% positivos** (payload correto que deve passar — pega o bug inverso, backend rejeitando o que é válido, e serve de linha de base provando que o seam funciona).

### 7.1 Schema e formato
Enum/domínio inválido · `maxLength` estourado · `pattern` quebrado (URN de `consentId`, UUID de `fapiInteractionId`, `^\d{4}$` de `naturezaJuridica`) · tipo errado (número como string, lista onde se espera string).

### 7.2 Obrigatoriedade e condicionais
Campo condicional ausente (`interval`, `hasMinimumAmount`, `paymentReference` quando `paymentType = AUTOMATIC`; `rejectionReasonDetail` quando status é `RJCT`/`REJECTED`) · default obrigatório em null (`.data.authorisationFlow` nulo **deve** virar `HYBRID_FLOW`) · campo enviado a mais (`tokenId` presente quando `POST /token` retornou 4xx) · mutuamente excludentes (`paymentDate` + `paymentSchedule`) · vazio vs ausente vs null (`additionalInfo` deve ser `{}` e não null; `errorCodes` lista vazia; `authenticatorAttachment` string vazia explícita).

### 7.3 Derivação semântica errada
Valor válido pelo schema mas derivado errado do payload de negócio: `personType = PF` com `businessEntity` preenchido · `isFirstPayment` invertido · `paymentType` mapeado errado entre v4 (`payment.date` / `schedule`) e v5 (`details.purpose`) · lista inteira enviada onde a regra manda enviar só o primeiro item · `amountType` sem observar `fixedAmount`/`maximumVariableAmount` · `webhookEnable` sem checar `webhook_uris`.

### 7.4 Campos de topo e aplicabilidade
`endpoint` com o path da request em vez do canônico da lista aceita pela PCM · `endpointUriPrefix` mal derivado (prefixo antes de `/open-banking`; URL inteira para `/token` e `/register`) · `timestamp` sem milissegundos ou fora de UTC · `statusCode` diferente de 408 em timeout · `fapiInteractionId` ausente em respostas 4xx/5xx · campo de v5 num reporte v4 · campo CLIENT-only num reporte SERVER (`dropReason` é SERVER; `additionalInfo` é obrigatório só no CLIENT) · grafia/acento · `paymentList` acima de 60 itens · lote acima de 5.000 reportes.

---

## 8. Geração dos testes

- **Camada intermediária:** as regras extraídas viram um catálogo de casos declarativo interno; o gerador de código é uma camada separada, trocável por stack.
- **Destino:** os testes entram na **suíte pré-existente do projeto**, seguindo as convenções dela (localização, naming, framework, fixtures) — não em pasta isolada.
- **Marcação:** nome/tag identificável (`pcm-redtest`) para permitir execução filtrada e futura remoção.
- **Templates prontos:** Vitest e Jest, cada um com profundidade equivalente e válido tanto para JavaScript puro quanto para TypeScript. A detecção é por dependência e arquivo de config; havendo os dois no projeto, vale o que os testes vizinhos do módulo alvo usam. Demais stacks por detecção genérica, seguindo o padrão do que já existe no repo.
- **Payloads de entrada:** sintetizados a partir dos specs de negócio via MCP, reaproveitando fixtures do repo quando existirem. Sempre dados sintéticos — se a skill encontrar CPF/CNPJ/token reais no repo, mascara e avisa, nunca copia para fixture nova.
- **Idioma:** código, nomes de teste e comentários em inglês.

---

## 9. Execução e feedback

A skill executa **a suíte inteira do projeto** (rodando primeiro o subconjunto PCM, depois a suíte completa, para detectar se os testes gerados quebraram algo mais).

**Entrega: apenas resumo no chat** — sem arquivo de relatório. Para cada bug:

- campo e regra violada;
- fonte (id do item no MCP + URL do Confluence);
- esperado vs obtido;
- local suspeito no código (arquivo:linha, vindo do mapa campo→origem);
- severidade;
- sugestão de correção — **descrita, não aplicada**.

**Severidade:**

| Nível | Critério |
|---|---|
| BLOCKER | a PCM rejeita o reporte (4xx/207) ou a divergência é garantida |
| HIGH | reporte aceito com dado errado — contamina a métrica do ecossistema |
| MEDIUM | campo opcional ou caso de borda |
| LOW | cosmético |

Seção separada do resumo: **divergências de spec** (§5.3) e **famílias não cobertas** pela codebase.

---

## 10. Waivers

Falso positivo é registrado na seção *Waivers* do arquivo de memória, com justificativa e data. A skill respeita os waivers ativos e os lista em cada resumo, para não virarem ponto cego permanente.

---

## 11. Limites operacionais

| Ação | Permitido |
|---|---|
| Escrever testes na suíte do projeto | sim |
| Executar a suíte do projeto | sim, inteira |
| Editar código de produção | **não** |
| Aplicar refactor para criar seam | **não** (só propõe) |
| Chamada de rede para a PCM (mesmo sandbox) | **nunca** |
| Subagente | só no scan inicial da codebase |
| Escrever fora de `.claude/skills/pcm-redtest-writer/` e da pasta de testes | não |

---

## 12. Estrutura da skill

Fonte de desenvolvimento versionado em `~/dev/pcm-redtest-writter/` (git); instalação em `~/.claude/skills/pcm-redtest-writer/`, invocável em qualquer projeto.

```
pcm-redtest-writer/
├── SKILL.md                      # instruções principais, fluxo e decisões
├── docs/
│   └── SPEC.md                   # este documento — fora do payload da skill
├── references/
│   ├── pcm-rules-model.md        # identidade da regra, precedência, snapshot
│   ├── mcp-query-traps.md        # as 5 armadilhas de busca que perdem regras em silêncio
│   ├── bug-taxonomy.md           # as 4 famílias com geradores concretos
│   ├── seam-detection.md         # heurísticas de scan por stack, seam sub-parametrizado
│   └── memory-schema.md          # esquema do pcm_project_memory.md (v2)
└── templates/
    ├── vitest.md
    ├── jest.md
    └── generic.md
```

---

## 13. Pontos de atenção

1. **Suíte inteira pode ser cara.** Em repos grandes a execução completa custa minutos. A skill roda o subconjunto PCM primeiro e mostra esse resultado antes de disparar a suíte completa.
2. **Calibração pendente.** O detector de seam será validado contra um projeto sintético agora e contra a sua codebase real numa segunda rodada.
3. **A lista canônica de endpoints depende de busca ao vivo.** Diferente dos domínios estruturados, a página `Endpoints aceitos pela PCM` é consultada ao vivo a cada uso (sem cache) e tem versionamento próprio (v1.05 em 2026-06-22). Se o portal estiver fora do ar, os casos de `endpoint` canônico são pulados com aviso, em vez de gerarem falso negativo.

## 14. Decisões ajustadas após verificação no MCP

Três pontos mudaram em relação ao que foi acordado no questionário, todos por evidência coletada depois:

| Item | Decidido | Ajustado para | Motivo |
|---|---|---|---|
| Caminho da memória | `.claude/skills/pcm-redtest-writer/` | `.claude/pcm-redtest-writer/` | evita colisão com o caminho de descoberta de skills do projeto (§4) |
| Chave do lote | família + papel | família + papel + página de `additionalInfo` | os dois eixos são ortogonais; a chave anterior não tinha pertinência definida (§6) |
| Subagente do scan | `Explore` | `general-purpose` | o mapa campo→origem exige arquivo:linha exatos, que o `Explore` não garante (§2.1) |

## 15. Correções após o primeiro teste de campo

Primeira execução num projeto real (mock de Pagamentos v4, JS/CommonJS, sem suíte de testes, papel CLIENT, lote `/consents`). A skill cumpriu o objetivo — 7 bugs materiais achados a partir de regra normativa —, mas o teste expôs nove defeitos. Todos foram verificados de forma adversarial antes de virar correção; três diagnósticos do relatório estavam errados e foram reenquadrados.

| # | Defeito | Veredito da verificação | Correção |
|---|---|---|---|
| 1 | Filtros do MCP perdem regras em silêncio | **Confirmado e subestimado** — o relatório achou 1 armadilha, a verificação achou 5 | novo `references/mcp-query-traps.md` + protocolo de conferência obrigatório antes de fechar o catálogo |
| 2 | Seam existe mas não recebe os dados da regra | Confirmado | terceiro estado em `seam-detection.md`, nova regra inviolável 6, roteiro de 3 passos, proibição de asserção tautológica |
| 3 | Projeto sem suíte de testes é estado indefinido | Confirmado — mas o enquadramento do relatório estava errado: a regra 7 não foi "quebrada pela skill", ela é absoluta e o operador resolveu a ambiguidade contra ela | PASSO 0 §*Projeto sem suíte*, com caminho de consentimento explícito e ressalva de que "sem suíte" ≠ "sem runner" |
| 4 | Gate do PASSO 6 não é operacionalizado | Confirmado | tabela de 7 vereditos com evidência obrigatória e destino; seção *Triagem* no resumo |
| 5 | PASSO 6 "contradiz" a seção Waivers | **Reenquadrado** — é omissão, não contradição: o PASSO 6 nunca manda escrever waiver | separação entre *exclusão verificada* (do agente, com evidência, não silencia) e *waiver* (só do usuário, silencia) |
| 6 | Chave do lote não modela endpoint | Confirmado, mas a causa alegada foi **refutada** — 33 regras couberam em 38 casos, dentro do teto; o gatilho real é o pedido do usuário, não capacidade | endpoint vira 4º componente opcional da chave e argumento de invocação |
| 7 | Entrega só no chat é frágil | **Parcialmente refutado** — "único rastro persistente" era afirmação falsa da própria skill: testes gerados e memória persistem | decisão do dono mantida; corrigida a afirmação falsa e criada a seção 8 (Achados) na memória |
| 8 | Proporção 80/20 não sobrevive a causa raiz única | **Majoritariamente refutado** — não existe cota, só teto; o relatório confundiu negativo/positivo com vermelho/verde | esclarecido que é mistura de tipo de caso, não previsão de resultado; consolidação por causa raiz movida para o PASSO 7, onde a causa é conhecida |
| 9 | Subagente obrigatório em repo pequeno | Confirmado, severidade baixa | decisão pelo grep discriminante; subagente segue padrão, caminho direto é exceção |

Uma decisão do dono foi preservada contra a recomendação do relatório: **entrega só no chat, sem arquivo de relatório**. O problema real não era a ausência do arquivo, e sim a skill afirmar sobre si mesma que a linha de Progresso era o único rastro — o que era falso.

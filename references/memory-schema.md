# Esquema do `pcm_project_memory.md`

**Caminho:** `.claude/pcm-redtest-writer/pcm_project_memory.md`, dentro do repo alvo.
**Não versionado:** adicione `.claude/pcm-redtest-writer/` ao `.git/info/exclude` — ignora só na cópia local, sem alterar o `.gitignore` que o time compartilha. Sem `.git/`, avise e siga.
**Idioma:** PT-BR.

> Por que não `.claude/skills/pcm-redtest-writer/`: um diretório sem `SKILL.md` sob o caminho de descoberta de skills do projeto pode colidir com — ou sombrear — a skill global de mesmo nome.

## Formato

```markdown
# PCM Project Memory
<!-- pcm-redtest-writer | schema v1 | 2026-08-15 -->

## 1. Identidade
Papéis implementados: CLIENT
Famílias de reporte: private-v1, hybrid-flow-v2
APIs de negócio cobertas: payments v4+v5, consents v3
Stack: TypeScript / Node 20

## 2. Onde o payload PCM nasce
| Família | Local | Símbolo | Seam |
|---|---|---|---|
| private-v1 | src/pcm/report-builder.ts:88 | buildClientReport() | unit (função pura) |
| hybrid-flow-v2 | src/pcm/hybrid-flow.ts:34 | buildRedirectReport() | unit (função pura) |

## 3. Mapa campo → origem
additionalInfo.consentId    <- src/pcm/consent-mapper.ts:41  (lê data.consentId)
additionalInfo.personType   <- src/pcm/consent-mapper.ts:57  (checa businessEntity)
additionalInfo.paymentType  <- src/pcm/payment-mapper.ts:22  (mapeia details.purpose)
endpointUriPrefix           <- src/pcm/report-builder.ts:104 (deriva da URL alvo)

## 4. Convenções de teste
Framework: Vitest 2.x
Runner completo: npm test
Runner filtrado: npm test -- -t "pcm-redtest"
Localização: colocado junto do código, *.spec.ts
Fixtures: test/fixtures/*.json
Estilo: describe.each parametrizado

## 5. Snapshot das regras
pcm-openapi          @ commit 8a7f7b0   (extraído 2026-08-15)
pcm-additional-info  @ 2026-08-15
pcm-business-rules   @ 2026-08-15
endpoints canônicos  @ portal 1069350926 v1.05 (busca ao vivo)

## 6. Waivers
- authorisationFlow default: preenchido pelo gateway antes do builder — verificado em
  infra/gateway/pcm-enricher.ts:19 (2026-08-15)

## 7. Progresso
[x] private-v1 · CLIENT · Iniciação de Pagamentos — 38 casos, 3 bugs: personType(HIGH), tokenId(BLOCKER), timestamp(HIGH)
[x] private-v1 · CLIENT · DC - Consentimento — 22 casos, 0 bugs
[ ] private-v1 · CLIENT · Pagamentos Automáticos
[ ] hybrid-flow-v2 · CLIENT · redirect-to-server
[ ] hybrid-flow-v2 · CLIENT · redirect-target-with-errors
```

## Seção a seção

**1. Identidade** — o que a codebase implementa. Determina o escopo de todo lote futuro. Famílias detectadas mas *não* implementadas não entram aqui; entram no resumo como "não coberto".

**2. Onde o payload nasce** — o coração do arquivo. Sem isto, toda execução recomeça do zero. `arquivo:linha` + símbolo + qual seam foi escolhido.

**3. Mapa campo → origem** — o que transforma "campo X está errado" em "corrija `arquivo:linha`". Registre só os campos cuja derivação é não-trivial; `consentId` que é passthrough direto não precisa de linha.

**4. Convenções de teste** — precisa ser detalhado o bastante para gerar teste que pareça escrito pelo time, e para rodar o filtro sem tentativa e erro. **Registre o comando de filtro exato.**

**5. Snapshot das regras** — `extractedAt`/`specVersion` de cada domínio usado. É o que desambigua "backend regrediu" de "regra mudou" quando um teste falhar meses depois.

**6. Waivers** — falso positivo aceito, com justificativa e data. Só escreva a pedido do usuário. Nunca silencie por conta própria um teste que não entendeu.

**7. Progresso** — lotes concluídos e pendentes. A linha de um lote concluído carrega contagem **e os campos afetados com severidade**: como a entrega dos achados é só no chat, sem arquivo de relatório, esta linha é o único rastro persistente — e é o que os waivers referenciam.

## O que nunca entra

Credenciais, tokens, `organisationId` de produção, CPF, CNPJ, ou qualquer dado real encontrado no repo. Se precisar registrar que um valor existe, registre o caminho onde ele é lido, não o valor.

## Revalidação

A cada execução: confira se os caminhos e símbolos das seções 2 e 3 ainda existem. O que mudou, reescaneie só aquilo, sem subagente. Se o runner da seção 4 sumiu, redetecte. Rescan completo só com `--rescan`.

Ao mudar o formato deste esquema, incremente `schema vN` no comentário do cabeçalho e migre o arquivo em vez de sobrescrevê-lo — o Progresso e os Waivers são informação que o usuário não quer perder.

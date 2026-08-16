# Esquema do `pcm_project_memory.md`

**Caminho:** `.claude/pcm-redtest-writer/pcm_project_memory.md`, dentro do repo alvo.
**Não versionado:** adicione `.claude/pcm-redtest-writer/` ao `.git/info/exclude` — ignora só na cópia local, sem alterar o `.gitignore` que o time compartilha. Sem `.git/`, avise e siga.
**Idioma:** PT-BR.

> Por que não `.claude/skills/pcm-redtest-writer/`: um diretório sem `SKILL.md` sob o caminho de descoberta de skills do projeto pode colidir com — ou sombrear — a skill global de mesmo nome.

## Formato

```markdown
# PCM Project Memory
<!-- pcm-redtest-writer | schema v2 | 2026-08-16 -->

## 1. Identidade
Papéis implementados: CLIENT
Famílias de reporte: private-v1, hybrid-flow-v2
APIs de negócio cobertas: payments v4+v5, consents v3
Stack: TypeScript / Node 20
Famílias não implementadas: opendata, consents/stock (reportadas como "não coberto" em 2026-08-16)

## 2. Onde o payload PCM nasce
| Família | Local | Símbolo | Entradas | Seam |
|---|---|---|---|---|
| private-v1 | src/pcm/report-builder.ts:88 | buildClientReport() | consent + response + headers | unit (função pura) |
| hybrid-flow-v2 | src/pcm/hybrid-flow.ts:34 | buildRedirectReport() | response apenas — **request não entra** | unit, sub-parametrizado |

## 3. Mapa campo → origem
additionalInfo.consentId    <- src/pcm/consent-mapper.ts:41  (lê data.consentId)
additionalInfo.personType   <- src/pcm/consent-mapper.ts:57  (checa businessEntity)
additionalInfo.paymentType  <- src/pcm/payment-mapper.ts:22  (mapeia details.purpose)
endpointUriPrefix           <- src/pcm/report-builder.ts:104 (deriva da URL alvo)

## 4. Convenções de teste
Suíte: pré-existente
Framework: Vitest 2.x
Runner completo: npm test
Runner filtrado: npm test -- -t "pcm-redtest"
Localização: colocado junto do código, *.spec.ts
Fixtures: test/fixtures/*.json
Estilo: describe.each parametrizado

## 5. Snapshot das regras
pcm-openapi          @ commit 8a7f7b0   (extraído 2026-08-15)
pcm-additional-info  @ 2026-08-15
endpoints canônicos  @ portal 1069350926 v1.05 (busca ao vivo)

## 6. Waivers e exclusões
[exclusão] authorisationFlow default — preenchido pelo gateway antes do builder,
           verificado em infra/gateway/pcm-enricher.ts:19 (2026-08-15)
[waiver]   naturezaJuridica com 3 dígitos — usuário aceita até a correção do
           provedor de cadastro (2026-08-16)

## 7. Progresso
[x] private-v1 · CLIENT · Iniciação de Pagamentos · /consents — 37 casos, 7 bugs
[x] private-v1 · CLIENT · DC - Consentimento — 22 casos, 0 bugs
[~] private-v1 · CLIENT · Segurança (SG) — 18 casos gerados, não executados (sem runner)
[ ] private-v1 · CLIENT · Pagamentos Automáticos

## 8. Achados
| Lote | Campo | Sev | Regra | Origem | Estado |
|---|---|---|---|---|---|
| IP·CLIENT | tokenId | BLOCKER | 1621622796:tokenid | src/pcm/token-mapper.ts:31 | aberto 2026-08-16 |
| IP·CLIENT | personType | HIGH | 1621622796:persontype | src/pcm/consent-mapper.ts:57 | corrigido 2026-08-16 |
```

**Não contém:** credenciais, tokens, CPF/CNPJ ou qualquer dado real encontrado no repo. Se precisar registrar que um valor existe, registre o caminho onde ele é lido, não o valor.

## Seção a seção

**1. Identidade** — o que a codebase implementa. Determina o escopo de todo lote futuro. Famílias detectadas mas *não* implementadas vão na linha `Famílias não implementadas`, com a data: sem ela, cada execução redescobre a mesma lacuna e o usuário relê a mesma lista.

**2. Onde o payload nasce** — o coração do arquivo. Sem isto, toda execução recomeça do zero. `arquivo:linha` + símbolo + qual seam foi escolhido.

**Entradas** é o que a assinatura **aceita**, não o que a função devolve. Seam que retorna o reporte mas não recebe o request é sub-parametrizado: as regras que derivam do request não têm caso possível ali — e isso é achado, não obstáculo. Ver [seam-detection.md](seam-detection.md) §Seam sub-parametrizado.

**3. Mapa campo → origem** — o que transforma "campo X está errado" em "corrija `arquivo:linha`". Registre só os campos cuja derivação é não-trivial; passthrough direto não precisa de linha.

**4. Convenções de teste** — precisa ser detalhado o bastante para gerar teste que pareça escrito pelo time, e para rodar o filtro sem tentativa e erro. **Registre o comando de filtro exato.** Se o projeto não tinha suíte, registre isso explicitamente — `Suíte: inexistente antes da skill · bootstrap autorizado em <data> · <o que foi adicionado>`. É o que impede a próxima execução de repetir a pergunta, e o que dá ao usuário a lista exata do que remover se quiser desfazer.

**5. Snapshot das regras** — `extractedAt`/`specVersion` de cada domínio usado. É o que desambigua "backend regrediu" de "regra mudou" quando um teste falhar meses depois.

**6. Waivers e exclusões** — duas coisas distintas, separadas por rótulo. `[waiver]`: divergência que o usuário decidiu aceitar — escreva **só a pedido dele**, e ela silencia o campo no relatório. `[exclusão]`: falha que você verificou não ser bug do backend, tipicamente porque o campo é preenchido fora do seam observado — escreva por conta própria, sempre com a evidência `arquivo:linha` conferida, e ela **não** silencia: na execução seguinte você reabre a evidência e, se ela caiu, a exclusão cai junto e o campo volta a ser candidato a bug. Entrada sem rótulo, de memória antiga, é waiver. Nunca silencie por conta própria um teste que não entendeu.

**7. Progresso** — lotes concluídos e pendentes; é **índice**, não registro. A contagem de bugs sai de contar as linhas da seção 8, nunca da lembrança do resumo — escreva a 8 primeiro e conte depois. Marcador `[~]` para lote gerado e **não** executado (sem runner autorizado); lote `[~]` nunca carrega achado, porque teste não executado não prova nada.

**8. Achados** — uma linha por bug confirmado. É o que, meses depois, distingue bug novo de bug conhecido, e o que sustenta a correção descrita no resumo depois que o chat morreu. Estado: `aberto`, `corrigido` ou `reincidente`, com data.

## O que persiste, afinal

A entrega dos achados é só no chat, sem arquivo de relatório — decisão do dono da skill. Mas o resumo não é o único registro: os **testes gerados** persistem no repo com o cabeçalho de proveniência e, falhando, reafirmam campo, regra e esperado vs obtido a cada rodada da suíte; e este arquivo guarda identidade, exclusões, progresso e achados. Resumo é narrativa; teste e memória são o registro.

## Revalidação

A cada execução: confira se os caminhos e símbolos das seções 2 e 3 ainda existem. O que mudou, reescaneie só aquilo, sem subagente. Se o runner da seção 4 sumiu, redetecte. Rescan completo só com `--rescan`.

Ao mudar o formato deste esquema, incremente `schema vN` no comentário do cabeçalho e migre o arquivo em vez de sobrescrevê-lo — Progresso, Achados e Waivers são informação que o usuário não quer perder.

**v1 → v2:** a seção 2 ganhou a coluna `Entradas`; a seção 4 ganhou a linha `Suíte:`; a seção 6 ganhou os rótulos `[exclusão]`/`[waiver]`; a seção 7 ganhou o marcador `[~]` e perdeu a lista de campos na linha; a seção 8 (Achados) é nova. Memória em v1 é lida sem conversão; ao escrever, migre para v2.

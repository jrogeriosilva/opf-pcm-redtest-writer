# pcm-redtest-writer

Skill do Claude Code que escreve testes adversariais para caçar **bugs de preenchimento de reportes da PCM** — a Plataforma de Coleta de Métricas do Open Finance Brasil.

Agnóstica a linguagem e a codebase. Funciona tanto no papel CLIENT quanto no SERVER.

## O problema

A PCM recebe, de cada participante, um reporte por chamada feita no ecossistema. Os dois lados de uma interação reportam, e a plataforma cruza os registros.

Preencher esses reportes é mais traiçoeiro do que parece. As regras estão espalhadas entre a spec OpenAPI e várias páginas de Confluence, somam 138 regras só para o campo `additionalInfo`, e muitas não são passthrough — são derivações. Alguns exemplos reais:

- `.data.authorisationFlow` nulo **deve** virar `HYBRID_FLOW` no reporte. A API de negócio permite nulo; a PCM não.
- No v5, `purpose = SINGLE_SCHEDULED` vira `paymentType = SCHEDULED`. O mapeamento não é identidade, e o passthrough direto reporta valor fora do enum.
- `personType` é `PJ` quando `.data.businessEntity` está preenchido — não quando o CPF do `loggedUser` sugere outra coisa.
- `additionalInfo` sem conteúdo vai como `{}`. Nulo ou ausente é rejeitado, e um `@JsonInclude(NON_NULL)` ou um `omitempty` apaga o campo sem ninguém perceber.

O pior desses bugs não quebra nada: o reporte é aceito, com dado errado, e contamina a métrica do ecossistema em silêncio.

## Como funciona

```
prompt do usuário
  └─> scan da codebase (só na 1ª vez)
        └─> pcm_project_memory.md
              └─> extração das regras (MCP opf-br)
                    └─> catálogo de casos
                          └─> testes na suíte do projeto
                                └─> execução
                                      └─> bugs capturados
```

Na primeira execução a skill varre a codebase para descobrir onde o payload da PCM é montado, qual papel é reportado, quais famílias existem e qual é o **seam de teste** disponível — e grava tudo num arquivo de memória dentro do próprio projeto, não versionado. Nas execuções seguintes ela lê esse arquivo, revalida os caminhos e vai direto ao trabalho.

Os testes gerados entram na **suíte que o projeto já tem**, seguindo as convenções dela.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- O MCP **`opf-br`** configurado — é dele que saem as regras normativas (domínios `pcm-openapi`, `pcm-additional-info`, `pcm-business-rules` e as specs das APIs de negócio). Sem ele a skill não tem contra o que asserir.

## Instalação

```bash
git clone https://github.com/jrogeriosilva/opf-pcm-redtest-writer.git ~/dev/opf-pcm-redtest-writer
ln -s ~/dev/opf-pcm-redtest-writer ~/.claude/skills/pcm-redtest-writer
```

O symlink deixa a skill invocável em qualquer projeto, e editar o clone atualiza a instalação. Para instalar sem link, copie o diretório para `~/.claude/skills/pcm-redtest-writer/`.

## Uso

De dentro do repositório que você quer testar:

| Comando | Efeito |
|---|---|
| `/pcm-redtest-writer` | roda o próximo lote pendente |
| `/pcm-redtest-writer private-v1 client` | restringe família e papel |
| `/pcm-redtest-writer /consents` | restringe ao endpoint |
| `/pcm-redtest-writer --rescan` | força reescaneio completo da codebase |
| `/pcm-redtest-writer --refresh-rules` | re-extrai as regras da fonte |

Um lote é `(família de reporte, papel, página de additionalInfo[, endpoint])`, com teto de ~40 casos — teto, não cota: um lote de 9 regras gera ~9 casos e está completo. O progresso fica registrado na memória, então cada execução continua de onde a anterior parou.

## O que ela faz e o que não faz

**Faz:** escreve testes na suíte do projeto, executa, e reporta cada bug com a regra violada, a fonte no Confluence, esperado vs obtido, o local suspeito no código e a severidade. Antes de acusar, cada falha passa por um gate de triagem com veredito registrado — teste que falha não é automaticamente bug, e o descarte fica visível em vez de sumir.

**Não faz:**

- não edita o código de produção — diagnostica e descreve a correção, a decisão é sua;
- não aplica refactor para criar um seam de teste; se não houver nenhum, ela para e propõe a extração mínima;
- não inventa a forma da API interna: se o seam existe mas não recebe o dado que a regra exige, isso vira achado, não parâmetro imaginado;
- não faz chamada de rede para a PCM, nem em sandbox — a validação é 100% local;
- não copia dado real para fixtures; se encontrar CPF, CNPJ ou token no repo, mascara e avisa;
- não toca no manifesto do projeto. Se não houver suíte nem runner, ela mostra exatamente o que precisaria instalar e espera sua autorização.

## Arquivo de memória

Vive em `.claude/pcm-redtest-writer/pcm_project_memory.md` dentro do repositório alvo, e é adicionado ao `.git/info/exclude` — ignorado só na sua cópia local, sem alterar o `.gitignore` que o time compartilha.

Guarda o que a skill descobriu sobre o projeto: onde o payload nasce e o que a assinatura do builder aceita, o mapa de cada campo até sua origem no código, as convenções de teste, o snapshot das regras usadas, o progresso dos lotes e os achados. É isso que faz a segunda execução ser rápida.

Duas coisas diferentes convivem ali, e a distinção importa. Um **waiver** é você decidindo conviver com uma divergência já reportada: só a skill escreve a seu pedido, e ele silencia o campo. Uma **exclusão verificada** é a skill tendo conferido que a falha não é bug do backend — tipicamente porque o campo é preenchido fora do seam observado. Ela é escrita por conta própria, exige a evidência `arquivo:linha` que foi de fato aberta, e **não silencia**: na execução seguinte a evidência é reaberta e, se caiu, a exclusão cai junto e o campo volta a ser candidato a bug.

## Estrutura

```
SKILL.md                      instruções operacionais — o fluxo de 7 passos
docs/SPEC.md                  especificação e decisões de projeto
references/
  pcm-rules-model.md          identidade das regras, precedência entre fontes, divergências
  mcp-query-traps.md          as 5 buscas que perdem regras em silêncio, e o protocolo contra elas
  bug-taxonomy.md             as 4 famílias de bug, com geradores concretos
  seam-detection.md           heurísticas de scan por stack, seam sub-parametrizado
  memory-schema.md            esquema do arquivo de memória (v2)
templates/
  vitest.md · jest.md         JavaScript e TypeScript
  generic.md                  demais stacks (Java, Python, Go, C#, ...)
```

## Estado atual

O fluxo foi validado ponta a ponta contra projetos sintéticos, sob Vitest e sob Jest — 18 casos, 12 falhas, 6 passes, idêntico nos dois runners — e depois **numa execução real**, contra um mock da API de Pagamentos v4 no papel CLIENT, lote `/consents`.

A execução real encontrou 7 bugs de preenchimento materiais a partir de regra normativa, e o gate de verificação descartou 5 de 15 falhas brutas antes de reportar — 33% de falso positivo que não chegou ao relatório.

Ela também expôs nove defeitos da própria skill, todos corrigidos. O mais grave era de extração: **os filtros do MCP perdiam regras sem emitir sinal**. Filtrar por método descarta regras cujo campo é `["Todos"]`; filtrar pelo endpoint versionado concreto devolve zero, porque a base guarda o placeholder `vx`; a busca trunca em 20 por padrão sobre um total de 55. Uma execução podia auditar um terço de um lote e reportar cobertura completa — o pior desfecho possível para uma ferramenta de auditoria. As cinco armadilhas estão documentadas com reprodução em `references/mcp-query-traps.md`, junto do protocolo de varredura que agora é obrigatório antes de fechar qualquer catálogo.

Ressalvas que continuam de pé:

- **O caminho do subagente de scan nunca rodou.** No teste real o repositório tinha 5 arquivos e o operador varreu direto — comportamento que a skill hoje autoriza explicitamente. Em codebase grande, quem varre é o subagente, e esse caminho segue sem exercício.
- **Um só papel, uma só stack.** O teste real foi CLIENT em JavaScript. SERVER, e stacks onde o peso recai sobre o `generic.md`, ainda não foram exercitados.

Templates dedicados existem só para Vitest e Jest. Outras stacks caem no `generic.md`, que orienta a imitar os testes vizinhos — funciona, mas um template de JUnit 5 é o próximo candidato natural, por ser a stack mais provável num backend de instituição financeira.

## Licença

MIT.

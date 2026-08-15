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
| `/pcm-redtest-writer --rescan` | força reescaneio completo da codebase |
| `/pcm-redtest-writer --refresh-rules` | re-extrai as regras da fonte |

Um lote é `(família de reporte, papel, página de additionalInfo)`, com teto de ~40 casos. O progresso fica registrado na memória, então cada execução continua de onde a anterior parou.

## O que ela faz e o que não faz

**Faz:** escreve testes na suíte do projeto, executa, e reporta cada bug com a regra violada, a fonte no Confluence, esperado vs obtido, o local suspeito no código e a severidade.

**Não faz:**

- não edita o código de produção — diagnostica e descreve a correção, a decisão é sua;
- não aplica refactor para criar um seam de teste; se não houver nenhum, ela para e propõe a extração mínima;
- não faz chamada de rede para a PCM, nem em sandbox — a validação é 100% local;
- não copia dado real para fixtures; se encontrar CPF, CNPJ ou token no repo, mascara e avisa.

## Arquivo de memória

Vive em `.claude/pcm-redtest-writer/pcm_project_memory.md` dentro do repositório alvo, e é adicionado ao `.git/info/exclude` — ignorado só na sua cópia local, sem alterar o `.gitignore` que o time compartilha.

Guarda o que a skill descobriu sobre o projeto: onde o payload nasce, o mapa de cada campo até sua origem no código, as convenções de teste, o snapshot das regras usadas, os waivers de falso positivo e o progresso dos lotes. É isso que faz a segunda execução ser rápida.

## Estrutura

```
SKILL.md                      instruções operacionais — o fluxo de 7 passos
docs/SPEC.md                  especificação e decisões de projeto
references/
  pcm-rules-model.md          identidade das regras, precedência entre fontes, armadilhas
  bug-taxonomy.md             as 4 famílias de bug, com geradores concretos
  seam-detection.md           heurísticas de scan por stack
  memory-schema.md            esquema do arquivo de memória
templates/
  vitest.md · jest.md         JavaScript e TypeScript
  generic.md                  demais stacks (Java, Python, Go, C#, ...)
```

## Estado atual

O fluxo foi validado ponta a ponta contra projetos sintéticos, sob Vitest e sob Jest: 18 casos, 12 falhas, 6 passes, idêntico nos dois runners.

Duas ressalvas honestas:

- **A validação é circular.** Os bugs do projeto sintético foram plantados de propósito. Isso prova o encanamento — template gera teste executável, o teste falha, o achado vira linha de memória —, não a qualidade do diagnóstico numa codebase de verdade.
- **O detector de seam não foi validado.** É a parte que mais decide a utilidade da skill, e até agora só rodou sobre um arquivo de 60 linhas escrito para a ocasião. A primeira execução num projeto real é o teste de verdade.

Templates dedicados existem só para Vitest e Jest. Outras stacks caem no `generic.md`, que orienta a imitar os testes vizinhos — funciona, mas um template de JUnit 5 é o próximo candidato natural.

## Licença

MIT.

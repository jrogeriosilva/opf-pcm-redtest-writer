# Detecção do seam de observação

Para asserir sobre um payload PCM é preciso **vê-lo**. Este é o dado mais importante da memória do projeto — e o que torna a skill utilizável em qualquer codebase.

## Ordem de preferência

| # | Seam | Custo | Assinatura no código |
|---|---|---|---|
| 1 | Builder/mapper puro | baixo | função/método que **retorna** o objeto de reporte sem fazer I/O |
| 2 | Cliente HTTP interceptável | médio | camada isolada que faz POST para a PCM, com client injetável |
| 3 | Golden file / fixture | médio | payloads PCM já commitados como snapshot |
| 4 | Integração/container | alto | payload só observável com o serviço de pé |

Pare no primeiro que encontrar. Um seam nível 1 vale mais que três nível 3.

## Termos de busca

Independentes de linguagem, ordenados por poder discriminante:

```
endpointUriPrefix      clientSSId          processTimespan
fapiInteractionId      x-fapi-interaction-id
additionalInfo         report-api          hybrid-flow
clientOrgId            serverOrgId
/report-api/v1/private/report
/report-api/v2/hybrid-flow
/report-api/v1/opendata/report
/report-api/v1/consents/stock
/report-api/v1/credit-portabilities
/report-api/v1/payments/status
```

`endpointUriPrefix`, `clientSSId` e `processTimespan` são praticamente exclusivos da PCM — se aparecerem, você achou o lugar. `additionalInfo` sozinho tem falso positivo alto (existe em outras APIs do Open Finance).

## Heurística por stack

**Java / Kotlin** — procure classes `*Report*`, `*Pcm*`, `*Metric*`, `*Telemetry*`; DTOs com `@JsonProperty("additionalInfo")`; mappers MapStruct. Atenção especial a `@JsonInclude(NON_NULL)` na classe do reporte: isso **apaga campos que deveriam ir explicitamente vazios** e é bug invisível na leitura do mapeador. Cliente HTTP: Feign, RestTemplate, WebClient.

**JavaScript / TypeScript (Node)** — funções `buildReport`, `toPcm*`, `mapToReport`; tipos/interfaces com `additionalInfo`; validação com zod/io-ts (o schema declarado é ótimo ponto de asserção). Cliente: axios, fetch, got. Verifique `JSON.stringify` com replacer que remove `undefined`.

Framework de teste: **Vitest** por `vitest` nas dependências ou `vitest.config.*` / bloco `test` no `vite.config.*`; **Jest** por `jest` nas dependências, `jest.config.*` ou chave `jest` no `package.json`. Se os dois aparecerem, **não decida pela raiz** — abra um teste vizinho do módulo alvo e veja qual é usado ali (monorepos costumam migrar pacote a pacote). Registre na memória qual foi e o comando de filtro que de fato funcionou: `-t` casa nome de teste, `--testPathPattern` casa caminho de arquivo, e os dois existem nos dois frameworks.

**Python** — funções/classes `*report*`, `*pcm*`; modelos Pydantic (cuidado com `exclude_none=True` no `.dict()`/`.model_dump()`, mesmo problema do `NON_NULL`); `dataclasses.asdict`. Cliente: requests, httpx.

**Go** — structs com tags `json:"additionalInfo"`; **`omitempty` em campo que deve ir vazio é bug garantido** — Go é a stack onde esse erro mais aparece. Funções `BuildReport`, `NewReport`.

**C# / .NET** — `record`/`class` com `[JsonPropertyName("additionalInfo")]`; `JsonIgnoreCondition.WhenWritingNull` com o mesmo efeito.

## Convenções de teste a registrar

Além do seam, o scan precisa devolver, com precisão suficiente para reproduzir:

- framework e versão (Vitest? Jest? JUnit 5? pytest? `go test`?);
- **o comando exato do runner**, incluindo como filtrar por nome/tag;
- onde os testes vivem (colocados junto do código? `test/` separado?);
- padrão de nome dos arquivos (`*.spec.ts`? `*_test.go`? `Test*.java`?);
- onde ficam as fixtures e em que formato;
- estilo dominante: parametrizado/table-driven ou uma função por caso.

Os testes gerados devem parecer escritos por quem escreveu os vizinhos.

## Quando não há seam

Sintomas: o payload é montado inline dentro do handler HTTP, com valores lidos direto do request/response, e enviado na mesma função. Nenhum ponto de observação sem subir o serviço.

**Pare.** Não aplique refactor. Reporte:

1. onde o payload é montado (`arquivo:linha`);
2. qual extração mínima resolveria — tipicamente: mover a montagem para uma função pura que recebe os dados de entrada e retorna o objeto do reporte, sem I/O;
3. que isso não muda comportamento e destrava toda a suíte de redtests.

A decisão de refatorar é do usuário.

## Seam sub-parametrizado

Terceiro estado, entre "tem seam" e "não tem seam": a função existe, é pura e exportada, **mas a assinatura não recebe os dados de que a regra precisa**. Caso real encontrado em campo:

```js
buildConsentReportAdditionalInfo({ response, token, httpStatus, errorCodes })
//                                 ↑ o payload de request nunca chega aqui
```

`personType`, `paymentType`, `localInstrument`, `paymentSchedule` e `companyProfileInfo` derivam todos do **request**. São estruturalmente impossíveis de cumprir nessa forma.

**Seam observável não é o mesmo que seam alimentável.** Registre os dois na memória: o que a função devolve e o que ela aceita.

**Nunca invente parâmetro, nome de campo ou forma de argumento que a assinatura não declara** — é a regra inviolável 6. Assim como você não presume a forma do schema da PCM, não presume a forma da API do projeto. Passar um `request` que o builder ignora não testa o backend: testa a fixture.

Quando uma regra do lote depende de dado que não entra no seam, nesta ordem:

| # | Passo | Resultado |
|---|---|---|
| 1 | Procure outro produtor do campo — enricher, middleware, interceptor, decorator, o chamador do builder — buscando pelo nome do campo | achou → o seam **daquele campo** é outro; registre na seção 2 da memória e gere o caso lá |
| 2 | Nenhum produtor em lugar nenhum | é **achado**, não obstáculo: gere o caso asserindo a consequência observável (campo ausente ou vazio no reporte) e reporte com a severidade da regra |
| 3 | O dado existe só no chamador e o nível 1 não alcança | suba para o nível 2 (mock do cliente HTTP) só nesses campos, e anote a mudança de nível na memória |

Não há quarta opção. Se nenhum passo serve, o campo vai para **Não coberto** no resumo, com a assinatura atual e o parâmetro que faltaria — isso é proposta de refactor, e proposta é onde você para (regra inviolável 3).

### A asserção tautológica que nasce daqui

Cuidado com o caso que sobra: se o valor esperado é exatamente o que a fixture injetou e a implementação é passthrough, o teste **não prova nada** — passa com qualquer backend que devolva o que recebeu.

```js
// fixture injeta naturezaJuridica: '2135'
expect(info.naturezaJuridica).toMatch(/^\d{4}$/);   // tautologia
```

Redtest mira a **transformação**: derivação, normalização, default obrigatório, omissão, corte da lista no primeiro item. Se a forma que a API de negócio entrega e a forma que a PCM pede coincidem, e o campo é passthrough puro, **não há caso** — registre isso e siga.

## Quando não há suíte

Seam ausente e runner ausente são coisas diferentes, e o scan tem que devolver as duas separadas. Sintomas do segundo: nenhum framework nas dependências, nenhum arquivo casando com padrão de teste, nenhum script ou alvo de teste no manifesto.

Isso **não** é motivo para parar como no caso do seam — é motivo para escolher entre os três caminhos de SKILL.md, PASSO 0 §*Projeto sem suíte de testes*. Antes de propor instalação, verifique se a stack já resolve de graça: Go (`go test`), Python (`unittest` na stdlib) e Node ≥20 (`node --test`) executam teste sem instalar nada e sem tocar no manifesto. O problema de instalação é, na prática, de JS com Jest/Vitest, Java e .NET.

O que o scan devolve neste caso, na seção 4 da memória: `Suíte: inexistente`, mais o runner embutido candidato e o que faltaria para o runner de mercado. Sem isso, a próxima execução repete a pergunta ao usuário.

## Falsos seams

Cuidado com dois casos que parecem seam e não são:

- **Função que monta *e* envia.** Se ela faz o POST antes de retornar, testá-la dispara rede. Ou existe injeção do client, ou não é seam nível 1.
- **Teste existente que só verifica que "não deu erro".** Não serve de golden file — não prova nada sobre o conteúdo.

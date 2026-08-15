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

## Falsos seams

Cuidado com dois casos que parecem seam e não são:

- **Função que monta *e* envia.** Se ela faz o POST antes de retornar, testá-la dispara rede. Ou existe injeção do client, ou não é seam nível 1.
- **Teste existente que só verifica que "não deu erro".** Não serve de golden file — não prova nada sobre o conteúdo.

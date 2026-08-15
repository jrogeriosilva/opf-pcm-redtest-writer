# Taxonomia de bugs e geradores de caso

Quatro famílias. Cada uma lista geradores concretos com o exemplo real que os motiva.

Regra geral de severidade: se a PCM **rejeita** o reporte → BLOCKER. Se ela **aceita com dado errado** → HIGH (é o pior caso silencioso: a métrica do ecossistema fica contaminada e ninguém percebe). Campo opcional ou borda → MEDIUM. Cosmético → LOW.

---

## 1. Schema e formato

O valor viola o contrato declarado. Fácil de gerar, fácil de asserir.

| Gerador | Mutação | Exemplo |
|---|---|---|
| Enum fora do domínio | substitui por valor plausível mas inválido | `authorisationFlow = "HYBRID"` em vez de `HYBRID_FLOW` |
| Enum com caixa errada | inverte capitalização | `personType = "pj"` |
| `maxLength` estourado | gera string com `max+1` | `correlationId` com 101 chars; `endpointUriPrefix` com 201 |
| `pattern` quebrado | quebra o formato mantendo o tipo | `consentId = "bancoex:C1DD33123"` (sem `urn:`); `fapiInteractionId` sem hífens |
| Tipo trocado | número como string, string como número | `processTimespan = "120"` |
| Lista vs escalar | envia array onde a regra pede escalar | `status = ["AUTHORISED"]` |

Padrões que valem a pena atacar especificamente, porque são fáceis de implementar quase-certo:

- `consentId` / `enrollmentId` / `recurringConsentId` / `journeyLinkId`: `^urn:[a-zA-Z0-9][a-zA-Z0-9-]{0,31}:[...]+$`
- `fapiInteractionId` / `clientSSId` / `clientOrgId` / `serverOrgId`: UUID RFC4122
- `naturezaJuridica`: `^\d{4}$` — um código de 3 dígitos passa numa validação frouxa
- `porteEmpresa`: `^\d{2}$` — `"5"` em vez de `"05"` é o erro clássico
- `recurringPaymentId` / `originalRecurringPaymentId`: `^[a-zA-Z0-9][a-zA-Z0-9-]{0,99}$`

---

## 2. Obrigatoriedade e condicionais

O campo está certo em forma, mas presente ou ausente na hora errada. **É aqui que mora a maior parte dos bugs reais.**

### 2.1 Condicional ausente

Remova a condição que dispara a obrigatoriedade e verifique se o backend ainda assim preenche — ou o contrário, ative a condição e verifique se ele preenche.

| Campo | Condição |
|---|---|
| `interval`, `hasMinimumAmount`, `isRetryAccepted`, `amountType`, `referenceStartDate`, `paymentReference`, `originalRecurringPaymentId` | obrigatórios quando `paymentType = AUTOMATIC` |
| `rejectionReasonDetail` | obrigatório somente quando status é `RJCT` ou `REJECTED` |
| `cancellationReason` | quando GET/POST `/payment` com status `CANC`, ou PATCH `/payment` |
| `journeyLinkId` | obrigatório quando `journeyIsLinked = TRUE` |
| `paymentList` | obrigatório para `paymentType` ∈ {IMMEDIATE, SCHEDULED, RECURRENT}, mesmo com um item só |
| `consentId` no `/token` | só quando `grant_type` é `authorization_code` ou `refresh_token` |

### 2.2 Default obrigatório em null

O caso mais instrutivo da PCM: a spec da API de negócio **permite** null, mas a PCM **proíbe**.

- `.data.authorisationFlow` nulo → o reporte **deve** conter `HYBRID_FLOW`, nunca null. Um backend que faz passthrough direto do campo de negócio erra aqui, e erra em silêncio.
- `authenticatorAttachment` sem string → deve ir string **vazia explícita**, não ausente.
- `errorCodes` sem `.errors[].code` → deve ir **lista vazia**, não ausente.
- `journeyIsLinked` sem informação → deve ir `FALSE`, não ausente.

### 2.3 Campo enviado a mais

- `tokenId` presente quando `POST /token` retornou 4xx/5xx — a regra manda **omitir**, porque não houve token.
- Campo exclusivo de uma versão aparecendo na outra.
- `additionalInfo` populado num reporte SERVER onde nem é obrigatório.

### 2.4 Mutuamente excludentes

- `paymentDate` **e** `paymentSchedule` juntos — a regra diz explicitamente que são mutuamente excludentes.

### 2.5 Vazio vs ausente vs null

Três estados que backends confundem o tempo todo:

- `additionalInfo` sem conteúdo → deve ser `{}`. Não `null`, não ausente, não `"{}"` como string.
- Serialização que remove chaves nulas (`omitempty`, `@JsonInclude(NON_NULL)`) apaga campos que deveriam ir explicitamente vazios. **Teste isso diretamente** — é bug de configuração de serializador, invisível na leitura do código de mapeamento.

---

## 3. Derivação semântica errada

O valor é válido pelo schema, mas foi **derivado errado** do payload de negócio. Nenhuma validação de contrato pega isso. São os bugs de maior valor e os mais difíceis de gerar: exigem construir o payload de entrada com a condição certa e conferir a saída.

| Campo | Regra | Mutação que expõe o bug |
|---|---|---|
| `personType` | `PJ` se `.data.businessEntity` preenchido, senão `PF` | payload **com** `businessEntity` → esperar `PJ`. Backends que olham só o CPF do `loggedUser` erram |
| `paymentType` v4 | `payment.date` → imediato; `payment.schedule.single` → agendamento único; `payment.schedule` ≠ single → recorrente | envie cada uma das três formas |
| `paymentType` v5 | mapeia de `/data/payment/details/purpose`: IMMEDIATE, SINGLE_SCHEDULED→`SCHEDULED`, RECURRENT_SCHEDULED→`RECURRENT`, WITHDRAW, CHANGE | **o mapeamento não é identidade** — `SINGLE_SCHEDULED` vira `SCHEDULED`. Passthrough direto erra |
| `amountType` | `fixedAmount` → `FIXO`; `maximumVariableAmount` → `VARIAVEL`; nenhum dos dois → `VARIAVEL` | o caso "nenhum dos dois" é o esquecido |
| `isFirstPayment` | `TRUE` se `.data.recurringConfiguration.automatic.firstPayment` preenchido | envie ausente → esperar `FALSE`, não ausente |
| `hasMinimumAmount` | `TRUE` se `minimumVariableAmount` preenchido | idem |
| `webhookEnable` | `TRUE` se houver ao menos um item em `.webhook_uris` | lista vazia → `FALSE`, não ausente |
| `dropReason` | `NO_CREDENTIAL` quando HTTP ≠ 201 ou falha técnica; `NO_AUTHORITY` quando autentica mas sem alçada; `NO_AUTHORITY_PERSON_MISMATCH` quando o CPF não tem relação com a credencial; `NONE` quando tem credencial e poderes | gere os quatro cenários — o mapeamento de falha técnica para `NO_CREDENTIAL` é o mais esquecido |
| `tokenId` | SHA256(token + pepper), Base64URL-safe, **72 bits iniciais** | comprimento errado ou hash do token sem pepper |
| "primeiro item da lista" | `status`, `authorisationFlow`, `rejectionReasonDetail`, `revocationReasonCode`, `rejectedBy` — se vier lista, enviar **só o primeiro** | envie lista de 3 → esperar só o primeiro elemento como string |

---

## 4. Campos de topo e aplicabilidade

Valem para todos os reportes, independentemente de `additionalInfo`. **Para o papel SERVER, é praticamente todo o escopo de teste.**

| Gerador | Regra | Bug típico |
|---|---|---|
| `endpoint` canônico | deve estar na lista aceita pela PCM, **não** o path da request | enviar `/open-banking/accounts/v2/accounts/abc-123` em vez de `/open-banking/accounts/v2/accounts/{accountId}`. Requer a lista do `portal` como oráculo |
| `endpointUriPrefix` | `https://{host}/{prefixo}`, onde prefixo é tudo antes de `/open-banking` | incluir o `/open-banking` no prefixo; ou não usar a **URL inteira** nos casos de `/token` e `/register`, que são exceção |
| `timestamp` | ISO8601 UTC **com milissegundos**, no momento imediatamente antes do primeiro byte enviado | perder os ms (`2021-11-11T18:08:08Z`); usar offset local em vez de `Z` |
| `statusCode` 408 | timeout ≥15s deve virar 408, tanto no CLIENT que encerra a conexão quanto no SERVER que não recebeu a request completa | reportar 0, 499, 504 ou o status da exceção interna |
| `fapiInteractionId` | obrigatório sempre que o header foi gerado — **inclusive em 4xx, 5xx e 408** | omitir em caminho de erro, onde a captura do header costuma não acontecer |
| `processTimespan` | ms desde o `timestamp` até o primeiro byte da resposta | medir só o tempo de processamento interno; medir em segundos |
| `role` | `CLIENT` no `ClientReportRequest`, `SERVER` no `ServerReportRequest` | valor cruzado |
| Aplicabilidade de versão | campo de v5 num reporte v4 e vice-versa | passthrough sem filtrar por versão |
| Aplicabilidade de papel | `dropReason` é SERVER; a maioria do `additionalInfo` é CLIENT | enviar campo CLIENT-only em reporte SERVER |
| Grafia/encoding | `naturezaJuridica` vs `naturezaJurídica` | serializador que normaliza ou não normaliza acento |
| `paymentList` | `maxItems: 60`; para o mesmo `consentId` não pode exceder 60 `paymentId` | 61 itens |
| Tamanho do lote | private/opendata: 5.000 reportes; hybrid flow: 1.000 | usar 5.000 em hybrid flow |

---

## Casos positivos (~20%)

Payload correto que **deve** passar. Cobrem:

- o caminho feliz de cada campo condicional (condição ativa → campo presente e correto);
- os valores de fronteira que são válidos: `maxLength` exato, `paymentList` com exatamente 60, lote com exatamente 5.000;
- `additionalInfo = {}` quando de fato não há nada a reportar.

Se um caso positivo falha, **suspeite do teste antes de acusar o backend** — provavelmente o seam ou o payload sintetizado está errado.

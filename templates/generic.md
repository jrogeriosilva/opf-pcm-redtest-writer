# Template — stacks sem template dedicado

Não existe template pronto para Java, Python, Go, C# e demais. A regra é: **imite os testes vizinhos**. Leia dois ou três testes do módulo alvo antes de escrever o primeiro caso, e siga o estilo deles.

## Invariantes, independentes de linguagem

1. **Cabeçalho de proveniência em cada arquivo** — id da regra no MCP, URL do Confluence, versão do schema, data de extração. É isso que, meses depois, distingue "backend regrediu" de "regra mudou".
2. **Parametrizado / table-driven** — uma linha por regra violada, não 40 funções copiadas.
3. **Tag identificável** (`pcm-redtest`) no nome do teste ou da suíte, para permitir execução filtrada.
4. **Comentário explicando por que a mutação expõe bug**, não o que o código faz.
5. **Inglês** em nomes, comentários e mensagens de asserção.
6. **Distinguir vazio, ausente e null explicitamente** — é o erro que mais escapa. Quando o projeto serializa antes de enviar, asserte sobre o **JSON serializado**, não sobre o objeto em memória: é na serialização que campos vazios desaparecem.

## Por stack

**Java / Kotlin — JUnit 5**
`@ParameterizedTest` com `@CsvSource` ou `@MethodSource`. Tag via `@Tag("pcm-redtest")`, filtrável com `-Dgroups=pcm-redtest` (Maven) ou `--tests` (Gradle). Para vazio vs ausente, serialize com o **mesmo `ObjectMapper` da produção** e asserte sobre a árvore JSON — `@JsonInclude(NON_NULL)` na classe do reporte apaga campos que deveriam ir explicitamente vazios, e isso é invisível testando só o POJO.

**Python — pytest**
`@pytest.mark.parametrize`, um parâmetro por regra. Marcador `@pytest.mark.pcm_redtest` registrado no `pytest.ini`, filtrável com `-m pcm_redtest`. Com Pydantic, teste o resultado de `model_dump(mode="json")` da produção — `exclude_none=True` tem o mesmo efeito destrutivo do `NON_NULL`.

**Go — testing**
Table-driven puro: slice de structs com `name`, `input`, `want`, e `t.Run(tc.name, ...)`. Nome do subteste prefixado com `PcmRedtest`, filtrável com `go test -run 'PcmRedtest'`. **Asserte sobre `json.Marshal` do reporte** — `omitempty` numa tag de campo que deve ir vazio é bug garantido, e é o erro mais comum desta stack.

**C# / .NET — xUnit**
`[Theory]` com `[InlineData]` ou `[MemberData]`. `[Trait("Category", "PcmRedtest")]`, filtrável com `--filter Category=PcmRedtest`. Serialize com as mesmas `JsonSerializerOptions` da produção — `JsonIgnoreCondition.WhenWritingNull` tem o mesmo efeito.

**Outras** — encontre o mecanismo equivalente de teste parametrizado e de filtro por tag. Se a linguagem não tiver nenhum dos dois, escreva casos individuais mas mantenha o prefixo no nome para permitir filtro textual.

## Fixtures

**Builders parametrizados, não JSONs fixos.** Cada caso precisa variar uma condição do payload de negócio; um arquivo estático por caso multiplica arquivos e esconde o que mudou entre eles.

Payloads sintetizados dos specs de negócio via MCP. Dados sempre sintéticos — nunca copie `organisationId`, CPF, CNPJ ou token real do repo para uma fixture.

## Se o seam for nível 2 (mock do cliente HTTP)

Injete um duplo de teste no cliente HTTP, capture o corpo do POST e asserte sobre ele. O teste fica mais caro e mais frágil que no seam nível 1, então concentre nesse modo só os casos que realmente não dão para exercitar por chamada direta — e registre na memória que o seam é nível 2, para calibrar a expectativa de custo nas próximas execuções.

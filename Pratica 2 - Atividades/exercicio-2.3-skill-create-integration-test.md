# Exercício 2.3 — Definição de skill de geração de testes

## Entregáveis
1. SKILL.md para `create-integration-test` (nível Artifact)
2. Checklist de revisão rápida de testes gerados por IA

---

## Entregável 1 — SKILL.md para `create-integration-test`

```markdown
---
skill: create-integration-test
level: Artifact
version: 1.0
owner: QA
dependencies:
  - foundation/typescript-patterns
  - foundation/vitest-setup
  - domain/azure-functions
  - domain/novatech-logistics
---

# Skill: create-integration-test

## Quando usar esta skill

Use esta skill quando precisar criar um **teste de integração para um endpoint Azure Function**
neste repositório. A frase que ativa esta skill é:

> "Crie um teste de integração para [nome do endpoint/função]"

Não use esta skill para:
- Testes unitários de funções puras (use `create-unit-test`)
- Testes E2E via interface Teams ou painel web (use `create-e2e-test`)

**Leia antes de usar:** `foundation/vitest-setup` (configuração do servidor msw) e
`domain/azure-functions` (assinatura dos handlers).

---

## Template base

Copie este template e substitua todos os placeholders `[UPPERCASE]`.

```typescript
import { describe, it, expect, beforeAll, afterEach, afterAll } from 'vitest'
import { setupServer } from 'msw/node'
import { http, HttpResponse } from 'msw'
import { [HANDLER_IMPORT] } from '../src/functions/[FUNCTION_FILE]'
import { fixtures } from './fixtures'
import { handlers } from './mocks/handlers'

const server = setupServer()

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('[MODULE_NAME]', () => {
  it('should [EXPECTED_BEHAVIOR] when [CONDITION]', async () => {
    // Arrange
    const [INPUT_VAR] = [FIXTURE_OR_FACTORY_VALUE]
    server.use(handlers.[EXTERNAL_SERVICE].[HANDLER_METHOD]([MOCK_DATA]))

    // Act
    const response = await [HANDLER_IMPORT]({ body: JSON.stringify({ [INPUT_FIELD]: [INPUT_VAR] }) })
    const body = JSON.parse(response.body)

    // Assert
    expect(response.statusCode).toBe([EXPECTED_STATUS_CODE])
    expect(body.[FIELD_1]).toBe([EXPECTED_VALUE_1])
    expect(body.[FIELD_2]).toContain([EXPECTED_VALUE_2])
  })
})
```

**Placeholders obrigatórios:**

| Placeholder | O que colocar |
|-------------|---------------|
| `[MODULE_NAME]` | Nome da função sendo testada (ex: `queryEndpoint`) |
| `[BEHAVIOR]` | O que o sistema deve fazer (ex: `return answer with source_document`) |
| `[CONDITION]` | Sob qual condição (ex: `when question matches a known chunk`) |
| `[FIXTURE_OR_FACTORY_VALUE]` | Valor de `fixtures.*` ou `makeChunk({...})` do domínio NovaTech |
| `[HANDLER_METHOD]` | Handler do msw (ex: `returnsChunks`, `returnsEmpty`, `returnsError`) |

---

## Exemplo DO — teste correto

```typescript
// tests/functions/queryEndpoint.test.ts

import { describe, it, expect, beforeAll, afterEach, afterAll } from 'vitest'
import { setupServer } from 'msw/node'
import { handler } from '../src/functions/queryEndpoint'
import { fixtures } from './fixtures'
import { handlers } from './mocks/handlers'

const server = setupServer()

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('queryEndpoint', () => {
  it('should return answer with source_document when question matches chunk POL-001-A', async () => {
    // Arrange
    const question = 'Qual o prazo de devolução de mercadoria?'
    const chunk = fixtures.chunks.pol001PrazoGeral   // chunk real do domínio NovaTech
    server.use(handlers.azureSearch.returnsChunks([chunk]))
    server.use(handlers.azureOpenAI.returnsAnswer(
      'O prazo de devolução é de 7 dias úteis após a data de recebimento confirmada no tracking.'
    ))

    // Act
    const response = await handler({ body: JSON.stringify({ question }) })
    const body = JSON.parse(response.body)

    // Assert
    expect(response.statusCode).toBe(200)
    expect(body.answer).toContain('7 dias úteis')
    expect(body.source_document).toBe('POL-001-A')
    expect(body.confidence).toBeGreaterThan(0.7)
  })

  it('should return explicit refusal when question asks about returning dangerous cargo', async () => {
    // Arrange
    const question = 'Posso devolver uma carga de líquidos inflamáveis avariada?'
    server.use(handlers.azureSearch.returnsChunks([fixtures.chunks.pol001CarregaPerigosa]))
    server.use(handlers.azureOpenAI.returnsAnswer(
      'Cargas perigosas não são elegíveis para devolução pelo processo padrão. Entre em contato com Gestão de Riscos pelo ramal 4500.'
    ))

    // Act
    const response = await handler({ body: JSON.stringify({ question }) })
    const body = JSON.parse(response.body)

    // Assert
    expect(response.statusCode).toBe(200)
    expect(body.answer).toMatch(/não (são|é) elegív/i)
    expect(body.answer).toContain('4500')
    expect(body.answer).not.toMatch(/Portal do Cliente|abra um chamado/i)
    expect(body.source_document).toBe('POL-001-B')
  })
})
```

**Por que este teste está correto:**
- Nome do `it` descreve comportamento + condição sem precisar ler o corpo
- Dados de entrada são perguntas reais do domínio de logística NovaTech
- Toda dependência HTTP está interceptada pelo `msw` antes do `Act`
- Assertions verificam campos e valores concretos, não apenas `toBeDefined()`
- `onUnhandledRequest: 'error'` garante que chamadas não mockadas causam falha imediata
- `afterEach(() => server.resetHandlers())` evita que handlers vazem entre testes

---

## Exemplo DON'T — teste com problemas comuns de IA

```typescript
// ❌ NÃO FAÇA ISSO

import { handler } from '../src/functions/queryEndpoint'

// ❌ describe genérico — não diz o que está sendo testado
describe('handler', () => {
  // ❌ nome vago — "works" não descreve comportamento nem condição
  test('query endpoint works', async () => {
    // ❌ dado genérico — "test" não pertence ao domínio de logística
    const result = await handler({ body: '{"question": "test"}' })

    // ❌ assertion vaga — qualquer retorno, inclusive um erro 500, passaria
    expect(result).toBeDefined()
  })

  // ❌ sem mocks — chama Azure AI Search e Azure OpenAI reais
  test('returns answer for dangerous cargo', async () => {
    const result = await handler({ body: '{"question": "can I return dangerous cargo?"}' })

    // ❌ verifica estrutura superficial sem valores concretos
    expect(result.body).toBeTruthy()
    expect(JSON.parse(result.body).answer).toBeDefined()
  })
})
```

**Por que cada parte está errada:**

| Problema | Impacto |
|---------|---------|
| `describe('handler')` | Não identifica o módulo; dificulta localizar falhas no CI |
| `test('works')` | Quebra histórica: se o comportamento mudar, o nome do teste não ajuda a entender o que parou de funcionar |
| `question: "test"` | Dado sem semântica; não exercita o pipeline de RAG com perguntas reais |
| Sem `server.use(...)` | Chama serviço real; teste flaky, caro, e não-determinístico |
| `toBeDefined()` e `toBeTruthy()` | Não detectam falhas de negócio: um `{ answer: "" }` passa em ambos |
| Pergunta em inglês | O system prompt espera português; pode produzir comportamento inesperado |

---

## Anti-padrões específicos de testes gerados por IA

Os itens abaixo são erros que LLMs cometem frequentemente ao gerar testes de integração. Revise
o código gerado antes de aceitar.

### AP-01 — Mock inline com `vi.fn()` em vez de `msw`

```typescript
// ❌ ERRADO — mock inline não intercepta a camada HTTP real
const mockFetch = vi.fn().mockResolvedValue({ ok: true, json: () => ({ answer: 'ok' }) })
global.fetch = mockFetch

// ✅ CORRETO — msw intercepta no nível de rede
server.use(handlers.azureOpenAI.returnsAnswer('O prazo é de 7 dias úteis.'))
```

**Por quê é problemático:** `vi.fn()` substitui `fetch` globalmente mas não intercepta chamadas
feitas por SDKs do Azure que usam `node-fetch` ou `axios` internamente. O `msw` funciona na
camada de rede e cobre todos os clientes HTTP.

---

### AP-02 — `expect(result).toBeDefined()` como única assertion

```typescript
// ❌ ERRADO — qualquer retorno passa, inclusive { statusCode: 500, body: '{"error":"..."}' }
expect(result).toBeDefined()

// ✅ CORRETO — verifica comportamento concreto
expect(result.statusCode).toBe(200)
expect(JSON.parse(result.body).answer).toContain('7 dias úteis')
```

---

### AP-03 — Nomear o teste com comportamento genérico

```typescript
// ❌ ERRADO — não descreve o que o endpoint deve fazer
test('should work')
test('query test')
it('handles request')

// ✅ CORRETO — comportamento + condição
it('should return not-found message when no chunks match the query')
it('should return 400 when body is missing the question field')
```

---

### AP-04 — Hardcodar dados que deveriam vir de fixtures

```typescript
// ❌ ERRADO — dado hardcoded, difícil de manter e sem rastreabilidade
server.use(
  http.post('*/docs/search', () =>
    HttpResponse.json({ value: [{ id: 'abc', content: 'some content', score: 0.9 }] })
  )
)

// ✅ CORRETO — fixture reutilizável com dados realistas do domínio
server.use(handlers.azureSearch.returnsChunks([fixtures.chunks.pol001PrazoGeral]))
```

---

### AP-05 — Esquecer de resetar handlers entre testes

```typescript
// ❌ ERRADO — handler do primeiro teste vaza para o segundo
beforeAll(() => server.listen())
// sem afterEach reset

// ✅ CORRETO
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

---

### AP-06 — Chamar serviço real por omissão do mock

```typescript
// ❌ ERRADO — LLM gera o teste sem perceber que o handler faz chamada HTTP
it('should return answer', async () => {
  // Arrange — nenhum mock configurado
  const response = await handler({ body: JSON.stringify({ question: 'prazo de devolução?' }) })
  // Act + Assert — chama Azure AI Search e Azure OpenAI reais
  expect(response.statusCode).toBe(200)
})
```

**Proteção:** configurar `onUnhandledRequest: 'error'` no `setupServer()` faz o teste falhar
imediatamente se qualquer chamada HTTP não for mockada. Adicione esta opção sempre.

---

## Dependências

Antes de usar esta skill, leia:

| Skill | Motivo |
|-------|--------|
| `foundation/typescript-patterns` | Convenções de import, naming de arquivos, estrutura de módulos |
| `foundation/vitest-setup` | Como o servidor `msw` está configurado globalmente (`tests/setup.ts`) |
| `domain/azure-functions` | Assinatura dos handlers (`handler(event)`) e formato do response |
| `domain/novatech-logistics` | Fixtures e vocabulário do domínio (chunks, perguntas, documentos) |
```

---

## Entregável 2 — Checklist de revisão rápida (< 2 minutos por teste)

Execute este checklist em cada teste gerado por IA antes de aprovar no code review.
Todas as perguntas são binárias (sim/não). Um único "Não" bloqueia o merge.

---

### Checklist de revisão — Testes de Integração

**Teste em revisão:** `____________________________`
**Revisor:** `____________________________`
**Data:** `____________________________`

---

#### Bloco 1 — Nomenclatura (30 segundos)

- [ ] **1.1** O `describe` contém o nome do módulo/função sendo testada (não é genérico como `handler` ou `test`)?
- [ ] **1.2** O `it` descreve o comportamento esperado no formato `should [o quê] when [condição]`?
- [ ] **1.3** Lendo apenas o nome do `it`, dá para entender o que é testado sem ler o corpo?

---

#### Bloco 2 — Estrutura (20 segundos)

- [ ] **2.1** O teste tem as três seções Arrange / Act / Assert separadas (comentário ou linha em branco)?
- [ ] **2.2** Todo setup de mock está no `Arrange`, antes do `Act`?
- [ ] **2.3** O `Act` é uma única chamada ao código sendo testado?

---

#### Bloco 3 — Mocking e isolamento (30 segundos)

- [ ] **3.1** O servidor `msw` está configurado com `onUnhandledRequest: 'error'`?
- [ ] **3.2** Todo handler HTTP externo (Azure AI Search, Azure OpenAI) está mockado com `server.use(...)`?
- [ ] **3.3** `afterEach(() => server.resetHandlers())` está presente no describe?
- [ ] **3.4** Nenhum `vi.fn()` inline substitui `fetch` ou qualquer cliente HTTP globalmente?

---

#### Bloco 4 — Assertions (20 segundos)

- [ ] **4.1** Nenhuma assertion usa `toBeDefined()` ou `toBeTruthy()` como **única** verificação de um comportamento?
- [ ] **4.2** O `statusCode` da resposta é verificado com valor concreto (ex: `.toBe(200)`, `.toBe(400)`)?
- [ ] **4.3** Ao menos um campo do `body` é verificado com valor concreto (não apenas que existe)?

---

#### Bloco 5 — Dados de teste (20 segundos)

- [ ] **5.1** Nenhum dado genérico como `"test"`, `"hello"`, `"foo"`, `123` é usado como pergunta ou input de negócio?
- [ ] **5.2** As perguntas pertencem ao domínio de logística da NovaTech (frete, devolução, SLA, carga perigosa)?
- [ ] **5.3** Os dados de chunk vêm de `fixtures.*` ou de uma factory (não hardcoded inline)?

---

#### Resultado

| Bloco | Aprovado? |
|-------|-----------|
| 1 — Nomenclatura | ☐ Sim / ☐ Não |
| 2 — Estrutura | ☐ Sim / ☐ Não |
| 3 — Mocking | ☐ Sim / ☐ Não |
| 4 — Assertions | ☐ Sim / ☐ Não |
| 5 — Dados | ☐ Sim / ☐ Não |

**Decisão final:**
- [ ] **Aprovado** — todos os blocos marcados "Sim"
- [ ] **Reprovado** — um ou mais blocos marcados "Não" (listar abaixo os itens falhos)

**Itens falhos (preencher se reprovado):**

```
_____________________________________________
_____________________________________________
_____________________________________________
```

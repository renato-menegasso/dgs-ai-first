# Exercício 2.1 — Contribuição para o AGENTS.md: Seção "Testing Standards"

## Entregáveis
1. Seção "Testing Standards" do AGENTS.md
2. Teste reescrito (antes/depois com explicações)
3. Critérios objetivos de review de testes gerados por IA

---

## Entregável 1 — Seção "Testing Standards" do AGENTS.md

```markdown
## Testing Standards

> Esta seção é de responsabilidade do QA. Todo agente de IA (Copilot, Claude Code) deve seguir estes
> padrões ao gerar qualquer arquivo de teste neste repositório. Não gere testes sem ler esta seção.

### Stack de testes

| Ferramenta | Uso |
|-----------|-----|
| **Vitest** | Testes unitários e de integração |
| **msw** (Mock Service Worker) | Mock de chamadas HTTP externas (Azure AI Search, Azure OpenAI) |
| **GitHub Actions** | Execução de testes no CI em cada PR |

**Coverage mínimo obrigatório:** 80% de linhas. O CI rejeita PRs abaixo deste threshold.

---

### 1. Nomenclatura de testes

Use `describe` com o nome do módulo ou função sendo testada e `it` com frases descritivas em inglês
no formato `should [comportamento esperado] when [condição]`.

```typescript
// CORRETO
describe('queryEndpoint', () => {
  it('should return answer with source_document when question matches a known chunk', async () => { ... })
  it('should return 404 when no chunks are retrieved from Azure AI Search', async () => { ... })
  it('should include warning when confidence score is below threshold', async () => { ... })
})

// ERRADO — nome não descreve o comportamento
describe('query', () => {
  it('works', async () => { ... })
  it('should work correctly', async () => { ... })
  it('test endpoint', async () => { ... })
})
```

**Regra:** lendo apenas o nome do `it`, qualquer pessoa do time deve entender o que o teste valida e
sob qual condição — sem precisar ler o corpo.

---

### 2. Estrutura obrigatória: Arrange / Act / Assert

Todo teste deve ter as três seções explicitamente separadas por comentário ou linha em branco.

```typescript
it('should return explicit refusal when question asks about returning dangerous cargo', async () => {
  // Arrange
  const question = 'Posso devolver uma carga de líquidos inflamáveis avariada?'
  const mockChunk = fixtures.chunks.pol001CarregaPerigosa
  server.use(handlers.azureSearch.returnsChunks([mockChunk]))
  server.use(handlers.azureOpenAI.returnsAnswer('Cargas perigosas não são elegíveis para devolução pelo processo padrão.'))

  // Act
  const response = await handler({ body: JSON.stringify({ question }) })
  const body = JSON.parse(response.body)

  // Assert
  expect(response.statusCode).toBe(200)
  expect(body.answer).toMatch(/não (são|é) elegív/)
  expect(body.answer).not.toMatch(/devolver|devolução padrão/i)
  expect(body.source_document).toBe('POL-001-B')
})
```

---

### 3. O que todo teste DEVE ter

| Requisito | Descrição |
|-----------|-----------|
| **Arrange/Act/Assert** | Seções separadas, mesmo que por linha em branco |
| **Assertions específicas** | Verificar valor concreto: status code, campo, string esperada |
| **Dados realistas** | Perguntas e respostas do domínio de logística da NovaTech |
| **Isolamento** | Toda dependência externa mockada antes do `Act` |
| **Nome descritivo** | `describe` + `it` auto-explicativos sem ler o corpo |

**Exemplos de assertions específicas (correto):**
```typescript
expect(response.statusCode).toBe(200)
expect(body.source_document).toBe('POL-001-A')
expect(body.answer).toContain('7 dias úteis')
expect(body.confidence).toBeGreaterThan(0.7)
```

---

### 4. O que todo teste NÃO DEVE ter

| Proibição | Motivo |
|-----------|--------|
| Acesso real ao Azure AI Search | Testes tornam-se flaky e dependem de infra |
| Acesso real ao Azure OpenAI | Custo, latência e respostas não-determinísticas |
| `toBeDefined()` ou `toBeTruthy()` sozinhos | Qualquer retorno (inclusive erro) passaria |
| Dependência de ordem entre testes | Cada teste deve ser executável isoladamente |
| Dados genéricos: `"test"`, `"hello"`, `"foo"` | Não refletem o domínio; escondem erros semânticos |
| Mocks inline com `jest.fn()` / `vi.fn()` direto | Use `msw` para HTTP; factories para dados |

---

### 5. Padrão de mocking

#### 5.1 HTTP externo — usar msw

Todas as chamadas HTTP para serviços externos (Azure AI Search, Azure OpenAI) devem ser interceptadas
pelo `msw` configurado em `tests/setup.ts`. Nunca faça chamadas reais nos testes.

```typescript
// Em tests/mocks/handlers.ts — handlers reutilizáveis
export const handlers = {
  azureSearch: {
    returnsChunks: (chunks: Chunk[]) =>
      http.post('*/indexes/*/docs/search', () => HttpResponse.json({ value: chunks })),
    returnsEmpty: () =>
      http.post('*/indexes/*/docs/search', () => HttpResponse.json({ value: [] })),
  },
  azureOpenAI: {
    returnsAnswer: (answer: string, confidence = 0.9) =>
      http.post('*/chat/completions', () =>
        HttpResponse.json({ choices: [{ message: { content: answer }, confidence }] })),
  },
}

// No teste
server.use(handlers.azureSearch.returnsChunks([fixtures.chunks.pol001PrazoGeral]))
server.use(handlers.azureOpenAI.returnsAnswer('O prazo de devolução é de 7 dias úteis.'))
```

#### 5.2 Dados de teste — usar factories

Funções em `tests/factories/` que geram objetos realistas com valores padrão sobrescrevíveis.

```typescript
// Em tests/factories/chunk.factory.ts
export function makeChunk(overrides: Partial<Chunk> = {}): Chunk {
  return {
    id: 'POL-001-A',
    content: 'O cliente pode solicitar a devolução em até 7 dias úteis...',
    document: 'POL-001',
    score: 0.92,
    ...overrides,
  }
}
```

---

### 6. Padrão de fixtures

Fixtures ficam em `tests/fixtures/` e são importadas pelos testes. Conteúdo obrigatório:

```
tests/
  fixtures/
    chunks/
      pol-001-chunks.ts     # chunks de política de devolução
      proc-042-chunks.ts    # chunks de frete especial
      sla-2024-chunks.ts    # chunks de SLA
    queries/
      logistics-queries.ts  # perguntas realistas do domínio
    responses/
      expected-responses.ts # respostas esperadas do assistente
```

**Exemplo de fixture de query:**
```typescript
// tests/fixtures/queries/logistics-queries.ts
export const queries = {
  devolucaoPrazo: 'Qual o prazo para solicitar devolução de mercadoria?',
  devolucaoCaregaPerigosa: 'Posso devolver uma carga de produtos inflamáveis avariada?',
  freteEspecialNordeste: 'Qual o multiplicador de frete para carga de 2.000kg com destino ao Nordeste?',
  slaClienteGold: 'Qual o tempo de resposta para incidente crítico de cliente Gold?',
  tierInexistente: 'Qual o SLA do cliente Platinum?',
}
```

---

### 7. Coverage e CI

- Coverage mínimo: **80% de linhas** (`vitest --coverage`).
- O CI (`.github/workflows/test.yml`) roda `vitest run --coverage` em todo PR.
- PRs com coverage abaixo do threshold são bloqueados automaticamente.
- Não use `/* v8 ignore */` sem aprovação explícita do QA.
```

---

## Entregável 2 — Teste reescrito (antes/depois com explicações)

### ANTES — Teste original (problemático)

```typescript
// Teste gerado pelo Copilot sem guidance
test('query endpoint works', async () => {
  const result = await handler({ body: '{"question": "test"}' });
  expect(result).toBeDefined();
});
```

### DEPOIS — Teste reescrito seguindo os padrões

```typescript
import { describe, it, expect, beforeAll, afterEach, afterAll } from 'vitest'
import { setupServer } from 'msw/node'
import { http, HttpResponse } from 'msw'
import { handler } from '../src/functions/queryEndpoint'
import { fixtures } from './fixtures'
import { handlers } from './mocks/handlers'

const server = setupServer()

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

describe('queryEndpoint', () => {
  it('should return answer with source_document when question matches a known chunk', async () => {
    // Arrange
    const question = 'Qual o prazo de devolução de mercadoria?'
    const chunk = fixtures.chunks.pol001PrazoGeral
    server.use(handlers.azureSearch.returnsChunks([chunk]))
    server.use(handlers.azureOpenAI.returnsAnswer(
      'O prazo de devolução é de 7 dias úteis após a data de recebimento.'
    ))

    // Act
    const response = await handler({ body: JSON.stringify({ question }) })
    const body = JSON.parse(response.body)

    // Assert
    expect(response.statusCode).toBe(200)
    expect(body.answer).toContain('7 dias úteis')
    expect(body.source_document).toBe('POL-001-A')
  })
})
```

### Explicação de cada melhoria

| Problema original | Melhoria aplicada | Por quê |
|-------------------|-------------------|---------|
| `test('query endpoint works')` — nome vago | `describe('queryEndpoint')` + `it('should return answer with source_document when question matches a known chunk')` | O nome do `it` descreve comportamento e condição sem precisar ler o corpo do teste |
| `body: '{"question": "test"}'` — dado genérico | `question = 'Qual o prazo de devolução de mercadoria?'` | Pergunta realista do domínio de logística NovaTech; "test" não exercita o parser semântico do RAG |
| Chamada direta ao `handler` sem mocks | `server.use(handlers.azureSearch...)` + `server.use(handlers.azureOpenAI...)` | Isola o teste de serviços externos; torna o teste determinístico e sem custo de infra |
| `expect(result).toBeDefined()` — vaga | `expect(response.statusCode).toBe(200)` + `expect(body.answer).toContain(...)` + `expect(body.source_document).toBe(...)` | Verifica valores concretos; um erro HTTP ou resposta vazia não passaria |
| Ausência de Arrange/Act/Assert | Seções explicitamente comentadas | Torna a intenção do teste clara; facilita manutenção |
| Sem setup/teardown do servidor msw | `beforeAll`/`afterEach`/`afterAll` | Garante que handlers não vázem entre testes; `onUnhandledRequest: 'error'` captura chamadas não mockadas |

---

## Entregável 3 — Critérios objetivos de review de testes gerados por IA

Os critérios abaixo são binários (sim/não). Dois QAs aplicando-os ao mesmo teste devem chegar à mesma conclusão.

### Critério 1 — O nome do teste descreve comportamento e condição

**Verificar:** o texto do `it(...)` responde às perguntas "o que acontece?" e "em qual situação?" sem
precisar ler o corpo do teste.

- **Aprovado:** `it('should return explicit refusal when question asks about returning dangerous cargo')`
- **Reprovado:** `it('works')`, `it('should work')`, `it('test dangerous cargo')`

---

### Critério 2 — Todas as assertions verificam valores concretos

**Verificar:** nenhuma assertion usa `toBeDefined()`, `toBeTruthy()`, `toBeNull()` ou `not.toThrow()`
como **única** verificação de um comportamento. Toda assertion deve inspecionar um campo, valor ou
estrutura específica.

- **Aprovado:**
  ```typescript
  expect(response.statusCode).toBe(200)
  expect(body.source_document).toBe('POL-001-B')
  expect(body.answer).toMatch(/não (são|é) elegív/)
  ```
- **Reprovado:**
  ```typescript
  expect(result).toBeDefined()            // qualquer retorno passa
  expect(body).toBeTruthy()              // objeto vazio {} passa
  ```

---

### Critério 3 — Nenhuma chamada HTTP real é feita durante o teste

**Verificar:** o servidor `msw` está configurado com `onUnhandledRequest: 'error'` e o teste não causa
nenhum warning de "request not handled". Toda chamada ao Azure AI Search e Azure OpenAI está
interceptada por um handler do `msw`.

- **Aprovado:** `server.use(handlers.azureSearch.returnsChunks([...]))` antes do `Act`
- **Reprovado:** handler ausente, uso de `vi.fn()` inline sem interceptar a camada HTTP

---

### Critério 4 — Os dados de entrada pertencem ao domínio de logística

**Verificar:** perguntas, chunks e respostas usados no teste são do contexto da NovaTech (frete,
devolução, SLA, carga perigosa). Nenhum dado genérico como `"test"`, `"hello"`, `"foo"`, `123` ou
`example.com` aparece como input de negócio.

- **Aprovado:** `question = 'Qual o multiplicador de frete para 2.000kg com destino ao Nordeste?'`
- **Reprovado:** `question = 'test'`, `body = '{"question": "hello"}'`

---

### Critério 5 — O teste é independente de ordem de execução

**Verificar:** o teste passa quando executado isoladamente (`vitest run --testNamePattern`) e não
depende de estado criado por outro teste (variáveis globais mutadas, banco sem rollback, handlers
do `msw` não resetados).

- **Aprovado:** `afterEach(() => server.resetHandlers())` presente no describe; sem `let` mutado
  fora do `it`
- **Reprovado:** handler configurado no `beforeAll` sem reset no `afterEach`; variável compartilhada
  entre testes

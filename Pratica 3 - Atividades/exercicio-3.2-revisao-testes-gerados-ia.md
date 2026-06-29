# Exercício 3.2 — Revisão Crítica dos Testes Gerados por IA

**Papel:** QA  
**Tópico:** Revisão Crítica de Outputs de IA  
**Data:** 29/06/2026  
**Contexto:** 3 testes de integração gerados pelo Copilot estão no repositório. O Tech Lead pediu revisão antes do merge.

---

## Testes Fornecidos (input)

```typescript
// Teste 1 — assertions vagas
describe('query endpoint', () => {
  it('should return a response', async () => {
    const res = await request(app).post('/api/query').send({ question: 'prazo devolução' });
    expect(res.status).toBe(200);
    expect(res.body).toBeDefined();
  });
});

// Teste 2 — dados irreais (não exercitam o domínio)
describe('query endpoint edge cases', () => {
  it('should handle empty question', async () => {
    const res = await request(app).post('/api/query').send({ question: '' });
    expect(res.status).toBe(400);
  });
});

// Teste 3 — mock que mascara bug
describe('feedback endpoint', () => {
  it('should save feedback', async () => {
    const mockCreate = jest.fn().mockResolvedValue({ id: '123' });
    const res = await request(app).post('/api/feedback').send({
      queryId: 'q1', rating: 5, comment: 'great'
    });
    expect(res.status).toBe(200);
    expect(mockCreate).toHaveBeenCalled();
  });
});
```

---

## Parte 1 — Minha Revisão (feita antes de consultar o Claude)

Antes de começar a análise técnica, uma coisa me saltou aos olhos: **os três testes usam `jest` (`jest.fn()` no Teste 3), mas o Anexo C mostra que o projeto tem `vitest.config.ts` — o framework de teste é Vitest, não Jest.** Isso é uma inconsistência imediata. O Copilot provavelmente gerou os testes com padrão Jest por ter sido treinado mais nesse framework. Em um pull request real, isso bloquearia o CI.

Dito isso, vou analisar cada teste pelo que testa (ou falha em testar):

---

### Teste 1 — "should return a response"

**O que o teste faz:**
- Envia uma pergunta real do domínio (`prazo devolução`)
- Verifica se o status é 200
- Verifica se `res.body` existe (`.toBeDefined()`)

**O que o teste falha em testar:**
- Não verifica o *conteúdo* da resposta. Qualquer texto retornado passa.
- Não verifica se `source_document` está presente (campo obrigatório do structured output).
- Não verifica se a resposta menciona o prazo correto (7 dias úteis, conforme POL-001).
- Não verifica `confidence_score`.

**Risco se o teste passar com o código errado:**
Se alguém quebrar o retrieval e o assistente começar a devolver `{ answer: "Não sei", source_document: null, confidence_score: 0.1 }`, o teste ainda passa. O teste dá uma falsa sensação de que o endpoint está funcionando corretamente, quando na verdade pode estar entregando lixo ao atendente.

**Classificação:** Insuficiente — verifica que a resposta *existe*, não que está *correta*.

---

### Teste 2 — "should handle empty question"

**O que o teste faz:**
- Envia uma pergunta vazia
- Verifica se o servidor retorna 400 (Bad Request)

**O que o teste falha em testar:**
- É um teste válido de validação de input — faz o que promete.
- Mas é o **único** teste do endpoint de query, e ele só testa o caminho de erro de input inválido.
- Nenhum teste exercita o domínio real: nenhuma pergunta sobre logística, frete, SLA ou devolução.

**Risco se o teste passar com o código errado:**
Se alguém desativar o retrieval ou trocar o model por um genérico sem contexto da NovaTech, todos os testes passam. O CI fica verde e o sistema vai para staging quebrado para o domínio de negócio.

**Observação adicional:** Esse teste em si não está *errado* — edge cases de input vazio são importantes. O problema é que ele não deveria ser o único teste. A suíte está incompleta, não incorreta.

**Classificação:** Incompleto — cobre edge case de input inválido mas ignora completamente os casos de uso reais.

---

### Teste 3 — "should save feedback"

**O que o teste faz:**
- Cria um `jest.fn()` chamado `mockCreate`
- Faz uma requisição POST para `/api/feedback`
- Verifica status 200
- Verifica se `mockCreate` foi chamado

**O que o teste falha em testar — e por que é perigoso:**

O `mockCreate` é criado como uma variável local, mas **nunca é injetado no módulo testado**. O `feedbackHandler` usa `container.items.create` internamente — esse método real nunca é substituído pelo mock. Então:

1. `expect(mockCreate).toHaveBeenCalled()` vai sempre **falhar** porque `mockCreate` nunca é chamado por ninguém — a handler usa o `container.items.create` real, não o mock.
2. Se de alguma forma o teste estiver passando no ambiente do Copilot, significa que o mock não está sendo verificado corretamente — o que é ainda pior.
3. Não há validação de input: o teste envia `queryId: 'q1', rating: 5, comment: 'great'` e espera 200. Se alguém remover toda a validação Zod do handler, esse teste ainda passa (desde que o Cosmos aceite os dados).

**Problemas identificados:**
| Problema | Classificação |
|----------|---------------|
| `jest.fn()` sem patch no módulo — mock nunca é chamado | Bug de teste (falso positivo/negativo) |
| `jest` em projeto que usa Vitest | Violação do AGENTS.md |
| Sem validação de input no teste | Cobertura insuficiente |
| `expect(mockCreate).toHaveBeenCalled()` testa o mock, não o comportamento real | Assertion sem sentido |

**Classificação:** Perigoso — dá confiança falsa de que o feedback está sendo salvo e que a validação existe, quando nenhum dos dois é testado de forma confiável.

---

## Parte 2 — Revisão do Claude

Depois de terminar minha análise, submeti os 3 testes ao Claude com o contexto do Anexo C (estrutura do repositório, Vitest como framework) e o resumo do AGENTS.md.

### O que o Claude identificou

**Teste 1:**
- Concordou com a análise de assertions vagas
- Adicionou: a string `'prazo devolução'` no input está sem acento (`devolução` com cedilha seria mais representativo do uso real), o que pode afetar o retrieval dependendo do embedding
- Sugeriu que o nome do teste (`should return a response`) já indica o problema — bom sinal de alerta para code review

**Teste 2:**
- Concordou que é válido mas incompleto
- Adicionou: seria interessante ter testes com perguntas que deveriam retornar "fora de escopo" para validar o guardrail de escopo, não só input inválido
- Identificou que o teste não verifica o formato do erro 400 (o body da resposta pode ser útil pro cliente da API)

**Teste 3:**
- Concordou que o mock não está injetado
- Identificou que `jest.fn()` é incompatível com Vitest (deve ser `vi.fn()`) — confirmou minha observação
- Adicionou: mesmo que o mock fosse corrigido, o teste não verifica que dados inválidos (ex: `rating: 99`, `queryId: null`) são rejeitados — a validação de input está 100% sem cobertura
- Observou que o `require` dinâmico do CosmosClient dentro do handler (do código do Exercício 3.2 do Dev) viola o AGENTS.md (`imports estáticos no topo`)

**O que o Claude não capturou que eu havia notado:**  
Nada relevante que eu tivesse visto e ele não. O Claude foi mais completo em Teste 2 e Teste 3.

---

## Parte 3 — Comparação das Revisões

| Teste | Minha análise | Análise do Claude | Concordância |
|-------|--------------|-------------------|:------------:|
| **#1** | Assertions vagas, não verifica conteúdo nem source | Igual + input sem acento pode afetar retrieval | ✅ Total nos pontos críticos |
| **#2** | Válido mas incompleto — não exercita domínio | Igual + sugeriu teste de fora-de-escopo como complemento | ✅ Total |
| **#3** | Mock não injetado, jest vs Vitest, sem validação de input | Igual + adicionou falta de cobertura de input inválido e violação de AGENTS.md no import | ✅ Total, Claude mais completo |

### O que eu capturei que o Claude também capturou

- jest vs Vitest: ambos identificaram imediatamente
- Mock não conectado no Teste 3: identificação idêntica

### O que o Claude acrescentou

- A questão do `require` dinâmico violando AGENTS.md (no Teste 3, referenciando o handler do Dev)
- A ausência de teste para inputs inválidos no feedback (ex: rating fora do range)
- Sugestão de teste de guardrail de escopo no Teste 2

### Reflexão honesta

O Claude foi mais minucioso no Teste 3. Eu foquei no problema central (mock não injetado) e na inconsistência de framework. O Claude foi além e mapeou o que mais falta na cobertura. Porém, identifiquei todos os problemas principais antes dele — a diferença foi de profundidade, não de direção.

O Claude também foi mais rápido para sugerir soluções em vez de só listar problemas, o que foi útil para a próxima etapa.

---

## Parte 4 — Teste 1 Reescrito

A reescrita mantém a estrutura do teste original, corrige o framework (Vitest) e substitui as assertions vagas por verificações de conteúdo que realmente testam se a resposta do assistente está correta.

```typescript
import { describe, it, expect } from 'vitest'
import request from 'supertest'
import { app } from '../../src/app'

describe('query endpoint', () => {
  it('should return the correct return deadline with source citation', async () => {
    const res = await request(app)
      .post('/api/query')
      .send({ question: 'qual o prazo de devolução?' })

    // Verifica estrutura do structured output
    expect(res.status).toBe(200)
    expect(res.body).toMatchObject({
      answer: expect.any(String),
      source_document: 'POL-001',
      confidence_score: expect.any(Number),
    })

    // Verifica que o conteúdo menciona o prazo correto (7 dias úteis)
    expect(res.body.answer).toMatch(/7.*(dia|útei)/i)

    // Confidence score precisa ser confiável
    expect(res.body.confidence_score).toBeGreaterThanOrEqual(0.7)
  })
})
```

### Por que cada assertion importa

| Assertion | O que garante |
|-----------|---------------|
| `res.status).toBe(200)` | Endpoint respondeu sem erro técnico |
| `source_document: 'POL-001'` | A fonte correta foi recuperada e citada — se o retrieval quebrar ou trocar de documento, isso falha |
| `answer: expect.any(String)` | Garante que o campo existe e é texto (não null, não undefined) |
| `confidence_score: expect.any(Number)` | Campo obrigatório do structured output está presente |
| `answer.toMatch(/7.*(dia|útei)/i)` | O prazo correto foi incluído na resposta — um assistente que diz "10 dias" ou "não sei" falha aqui |
| `confidence_score >= 0.7` | Resposta com confiança baixa não deve passar silenciosamente — indica problema de retrieval |

### Diferença fundamental em relação ao original

| Original | Reescrito |
|----------|-----------|
| `expect(res.body).toBeDefined()` | Verifica estrutura completa do structured output |
| Não verifica conteúdo | Verifica prazo correto (7 dias) na resposta |
| Não verifica fonte | Verifica `source_document: 'POL-001'` |
| Framework Jest (inconsistente) | Framework Vitest (alinhado ao AGENTS.md) |
| Nome: `should return a response` | Nome: `should return the correct return deadline with source citation` |

O nome do teste também é parte do entregável: um teste com nome descritivo falha de forma legível no CI — você sabe exatamente o que quebrou sem precisar abrir o código.

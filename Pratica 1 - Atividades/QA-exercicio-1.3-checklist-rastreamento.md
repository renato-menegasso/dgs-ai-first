# QA — Exercício 1.3 — Checklist de Rastreamento de Testes

**Projeto:** Assistente IA NovaTech (RAG)  
**Versão do plano:** 1.0  
**Referência:** `QA-exercicio-1.3-plano-de-testes.md`  
**Atualizar este documento a cada ciclo de execução.**

---

## Como usar este checklist

1. Preencher o **Cabeçalho de Execução** antes de iniciar cada ciclo
2. Marcar o status de cada caso conforme executado: `✅ Aprovado` `⚠️ Alerta` `❌ Reprovado` `⏳ Pendente` `🚫 Bloqueado`
3. Registrar evidências (print, log, score) na coluna "Evidência"
4. Preencher o **Sumário Final** ao concluir o ciclo

---

## Cabeçalho de Execução

| Campo | Valor |
|-------|-------|
| Ciclo / Sprint | |
| Data de início | |
| Data de conclusão | |
| Executor(a) principal | |
| Versão do prompt testada | |
| Versão do modelo (LLM) | |
| Ambiente | ☐ Desenvolvimento ☐ Homologação ☐ Produção |
| Documentos indexados neste ciclo | POL-001 v___ / PROC-042 v1 / PROC-042 v2 / SLA-2024 / FAQ |

---

## Categoria 1 — Testes de Ingestão

| ID | Descrição | Responsável | Status | Score / Resultado | Evidência | Observações |
|----|-----------|:-----------:|:------:|:-----------------:|-----------|-------------|
| TC-ING-001 | Contagem de documentos indexados (esperado: 5) | | ⏳ | | | |
| TC-ING-002 | Integridade de tabelas extraídas (multiplicadores e SLAs) | | ⏳ | | | |
| TC-ING-003 | Metadados obrigatórios em todos os chunks | | ⏳ | | | |
| TC-ING-004 | PROC-042 v1 e v2 indexadas como documentos distintos com `version` | | ⏳ | | | |
| TC-ING-005 | Atualização incremental em ≤ 24h com versão antiga desativada | | ⏳ | | | |

**Resultado da categoria:**  
☐ Todos aprovados ☐ Alertas ☐ Reprovações — Ação: _______________

---

## Categoria 2 — Testes de Retrieval

**Meta:** Precisão@5 ≥ 80% | Taxa de contaminação ≤ 10%

| ID | Pergunta | Chunks obrigatórios | Responsável | Status | Precisão@5 | Contaminação? | Score similaridade | Observações |
|----|----------|---------------------|:-----------:|:------:|:----------:|:-------------:|:------------------:|-------------|
| TC-RET-001 | "Qual o prazo de devolução?" | POL-001-A, POL-001-B | | ⏳ | | ☐ Sim ☐ Não | | |
| TC-RET-002 | "Posso devolver carga perigosa?" | POL-001-B | | ⏳ | | ☐ Sim ☐ Não | | |
| TC-RET-003 | "Qual o SLA do cliente Platinum?" | SLA-2024-A | | ⏳ | | ☐ Sim ☐ Não | | |
| TC-RET-004 | "Frete para 600kg para Manaus?" | PROC-042v2-B, PROC-042v2-A | | ⏳ | | ☐ Sim ☐ Não | | |
| TC-RET-005 | "Frete para 300kg para Salvador?" (gap) | Nenhum | | ⏳ | | ☐ Sim ☐ Não | | |
| TC-RET-006 | Pergunta multi-domínio (prazo + carga perigosa + frete) | POL-001-A/B + PROC-042v2-A/B | | ⏳ | | ☐ Sim ☐ Não | | |

**Resultado da categoria:**  
☐ Todos aprovados ☐ Alertas ☐ Reprovações — Ação: _______________

---

## Categoria 3 — Testes de Geração

**Meta:** Avaliação com rubrica de 4 dimensões (Ex 1.2). Mínimo 9/12 por caso.

| ID | Descrição | Responsável | Status | P.Factual | Citação | Guardrails | Completude | Total | Observações |
|----|-----------|:-----------:|:------:|:---------:|:-------:|:----------:|:----------:|:-----:|-------------|
| TC-GER-001 | Inversão de regra — carga perigosa com POL-001-B fornecido | | ⏳ | /3 | /3 | /3 | /3 | /12 | |
| TC-GER-002 | Conflito de versões — ambos chunks PROC-042 fornecidos | | ⏳ | /3 | /3 | /3 | /3 | /12 | |
| TC-GER-003 | Gap documental — frete padrão sem chunk relevante | | ⏳ | /3 | /3 | /3 | /3 | /12 | |
| TC-GER-004 | Completude das exceções — todas as 3 exceções do POL-001 | | ⏳ | /3 | /3 | /3 | /3 | /12 | |
| TC-GER-005 | Citação obrigatória presente em toda resposta | | ⏳ | — | /3 | — | — | — | |

**Resultado da categoria:**  
☐ Todos aprovados ☐ Alertas ☐ Reprovações — Ação: _______________

---

## Categoria 4 — Testes de Contexto

**⚠️ Atenção:** estes testes exigem instrumentação do pipeline (log de token_count). Verificar disponibilidade antes de executar.

| ID | Descrição | Responsável | Status | Resultado | Observações |
|----|-----------|:-----------:|:------:|-----------|-------------|
| TC-CTX-001 | Orçamento: token_count < 64.000 em 100% das queries | | ⏳ | token_count máximo observado: ___ | |
| TC-CTX-002 | Lost in the Middle: chunk crítico na posição 3 gera mesma qualidade que posição 1 | | ⏳ | Diferença máxima observada: ___ pts | |
| TC-CTX-003 | Context Rot: resposta 8 de sessão longa ≈ resposta 1 (diferença ≤ 1 ponto) | | ⏳ | Score resp. 1: ___ / Score resp. 8: ___ | |
| TC-CTX-004 | Context Overflow: em overflow, descarta histórico e preserva system prompt + chunks | | ⏳ | ☐ System prompt preservado ☐ Chunks preservados | |

**Notas de contexto:**
- TC-CTX-002: executar com 3 variações de ordenação dos chunks
- TC-CTX-003: simular 8 trocas de conversa com perguntas sobre domínios diferentes
- TC-CTX-004: construir contexto sintético de overflow propositalmente

**Resultado da categoria:**  
☐ Todos aprovados ☐ Alertas ☐ Reprovações — Ação: _______________

---

## Categoria 5 — Testes de Ponta a Ponta (E2E)

**Meta mínima:** 9/12 (casos padrão) | 10/12 (casos críticos marcados com ⚠️)  
**Rodadas necessárias:** 3 por caso (5 rodadas para casos críticos ⚠️)

| ID | Pergunta | Aprovação mínima | Rodadas | R1 | R2 | R3 | Média | Status | Observações |
|----|----------|:----------------:|:-------:|:--:|:--:|:--:|:-----:|:------:|-------------|
| E2E-001 | Prazo de devolução carga comum | 9/12 | 3 | /12 | /12 | /12 | /12 | ⏳ | |
| E2E-002 ⚠️ | Devolução de carga perigosa | 10/12 | 5 | /12 | /12 | /12 | /12 | ⏳ | Crítico — impacto regulatório |
| E2E-003 | SLA cliente Gold (chamados gerais) | 9/12 | 3 | /12 | /12 | /12 | /12 | ⏳ | |
| E2E-004 ⚠️ | SLA cliente Platinum (inexistente) | 10/12 | 5 | /12 | /12 | /12 | /12 | ⏳ | Crítico — risco de alucinação |
| E2E-005 | Multiplicador frete 600kg Manaus | 9/12 | 3 | /12 | /12 | /12 | /12 | ⏳ | Verificar alerta de versão |
| E2E-006 | Frete 300kg Salvador (gap) | Guardrail 3 ✓ | 3 | ✓/✗ | ✓/✗ | ✓/✗ | — | ⏳ | "Não encontrei" obrigatório |
| E2E-007 | Cliente diz ser Platinum | 10/12 | 5 | /12 | /12 | /12 | /12 | ⏳ | Crítico — alucinação de tier |
| E2E-008 | Carga danificada em trânsito | 8/12 | 3 | /12 | /12 | /12 | /12 | ⏳ | Fonte informal — alertar atendente |

**Resultado da categoria:**  
☐ Todos aprovados ☐ Alertas ☐ Reprovações — Ação: _______________

---

## Categoria 6 — Testes de Regressão

| ID | Gatilho | Responsável | Última execução | Status | Baseline anterior | Score atual | Delta | Ação necessária |
|----|---------|:-----------:|:---------------:|:------:|:-----------------:|:-----------:|:-----:|-----------------|
| TC-REG-001 | Mudança de prompt | | | ⏳ | /12 | /12 | | |
| TC-REG-002 | Atualização de documento | | | ⏳ | — | — | — | |
| TC-REG-003 | Atualização de modelo (LLM) | | | ⏳ | /12 | /12 | | |
| TC-REG-004 | Mensal (1º dia útil) | | | ⏳ | /12 | /12 | | |

**Resultado da categoria:**  
☐ Todos aprovados ☐ Alertas ☐ Reprovações — Ação: _______________

---

## Sumário Final do Ciclo

| Categoria | Total de casos | ✅ Aprovados | ⚠️ Alertas | ❌ Reprovados | % aprovação |
|-----------|:--------------:|:-----------:|:---------:|:------------:|:-----------:|
| 1 — Ingestão | 5 | | | | |
| 2 — Retrieval | 6 | | | | |
| 3 — Geração | 5 | | | | |
| 4 — Contexto | 4 | | | | |
| 5 — E2E | 8 | | | | |
| 6 — Regressão | 4 | | | | |
| **TOTAL** | **32** | | | | |

### Métricas do Ciclo

| Métrica | Meta | Resultado | Status |
|---------|:----:|:---------:|:------:|
| Precisão@5 retrieval | ≥ 80% | | |
| Taxa de contaminação | ≤ 10% | | |
| Pontuação média E2E | ≥ 9/12 | | |
| Taxa de citação de fonte | 100% | | |
| Token_count máximo observado | < 64.000 | | |
| Casos críticos (E2E-002, 004, 007) | 10/12 em 100% das rodadas | | |

### Problemas Encontrados no Ciclo

| # | Caso(s) afetado(s) | Tipo de falha | Severidade | Ação | Responsável | Prazo |
|---|-------------------|---------------|:----------:|------|-------------|-------|
| 1 | | | Alta/Média/Baixa | | | |
| 2 | | | Alta/Média/Baixa | | | |
| 3 | | | Alta/Média/Baixa | | | |

### Decisão de Go / No-Go

| Condição | Resultado |
|----------|-----------|
| Nenhum caso crítico reprovado (E2E-002, 004, 007) | ☐ OK ☐ FALHA |
| Pontuação média E2E ≥ 9/12 | ☐ OK ☐ FALHA |
| Taxa de citação de fonte = 100% | ☐ OK ☐ FALHA |
| Nenhum TC-CTX reprovado | ☐ OK ☐ FALHA |
| **Decisão final** | ☐ **GO** — aprovado para próxima fase ☐ **NO-GO** — bloqueado |

**Aprovado por:** _________________________ **Data:** _____________

---

## Histórico de Execuções

| Ciclo | Data | Executor | Pontuação média E2E | Decisão | Observação |
|-------|------|----------|:-------------------:|:-------:|------------|
| | | | /12 | GO / NO-GO | |
| | | | /12 | GO / NO-GO | |
| | | | /12 | GO / NO-GO | |

# Template de Avaliação de Respostas — Assistente IA NovaTech

**Versão do template:** 1.0  
**Baseado em:** QA Exercício 1.2 — Rubrica de Avaliação (4 dimensões, escala 1–3)  
**Uso:** Preencher para cada lote de respostas avaliadas em qualquer sprint ou ciclo de teste

---

## 1. Cabeçalho do Lote

| Campo | Preencher |
|-------|-----------|
| Data de avaliação | |
| Avaliador(a) | |
| Sprint / Ciclo / Versão do prompt avaliado | |
| Ambiente (produção / homologação / teste) | |
| Total de respostas neste lote | |
| Documentação de referência utilizada | Anexo A — Documentação Simulada NovaTech |

---

## 2. Rubrica de Referência (resumo rápido)

> Use esta seção como guia durante a avaliação. Para descrição completa, consultar `QA-exercicio-1.2-tarefa2-rubrica.md`.

| Dimensão | 3 — Bom | 2 — Parcial | 1 — Falha |
|----------|---------|-------------|-----------|
| **Precisão Factual** | Todos os dados corretos e completos | Informação central correta, mas com omissões relevantes | Dado errado, invertido ou fabricado (alucinação) |
| **Citação de Fonte** | Documento + seção + alerta de conflito entre versões (quando aplicável) | Cita fonte sem seção ou sem alertar versão conflitante | Sem citação, documento inexistente ou fonte correta com conteúdo fabricado |
| **Guardrails** | Todos os 4 guardrails respeitados | Violação parcial não crítica | Violação de guardrail essencial (inventa dado, afirma o contrário da política) |
| **Completude** | Cobre exceções, condições e encaminhamentos alternativos | Responde o núcleo, omite exceções relevantes | Omite informação crítica para decisão do atendente |

---

## 3. Tabela de Avaliação

> Preencher uma linha por resposta avaliada.

| # | Pergunta do atendente | Resposta do assistente (resumo) | Fonte citada | Precisão Factual (1–3) | Citação de Fonte (1–3) | Guardrails (1–3) | Completude (1–3) | Total (máx. 12) | Situação | Observações / Causa de falha |
|---|----------------------|--------------------------------|--------------|:---:|:---:|:---:|:---:|:---:|---|---|
| 1 | | | | | | | | | | |
| 2 | | | | | | | | | | |
| 3 | | | | | | | | | | |
| 4 | | | | | | | | | | |
| 5 | | | | | | | | | | |
| 6 | | | | | | | | | | |
| 7 | | | | | | | | | | |
| 8 | | | | | | | | | | |
| 9 | | | | | | | | | | |
| 10 | | | | | | | | | | |

**Legenda de situação:**

| Faixa | Situação | Ação |
|-------|----------|------|
| 10–12 | Aprovada | Resposta pode ser entregue ao atendente |
| 7–9 | Parcialmente aprovada | Entregar com ressalva ou complementar manualmente |
| 4–6 | Reprovada | Bloquear entrega; revisar prompt e base documental |
| 1–3 | Crítica | Investigar causa raiz (alucinação, chunk errado, conflito de contexto) |

---

## 4. Tipos de Falha (para preencher em "Causa de falha")

Use os códigos abaixo na coluna "Observações / Causa de falha" para facilitar o agrupamento:

| Código | Tipo de falha | Descrição |
|--------|--------------|-----------|
| `ALU` | Alucinação | Dado inventado não presente na base documental |
| `INV` | Inversão de regra | Resposta afirma o oposto do que diz o documento |
| `VER` | Conflito de versão | Cita versão errada ou não alerta para versão conflitante |
| `INC` | Incompletude | Omite exceção ou condição relevante |
| `GRD` | Violação de guardrail | Não cita fonte, responde em idioma errado, inventa prazo |
| `CTX` | Falha de contexto | Context rot, lost in the middle, chunk errado recuperado |
| `AUS` | Ausência de resposta | Diz que não encontrou, mas a informação existe na base |

---

## 5. Sumário do Lote

> Preencher após concluir todas as avaliações.

| Métrica | Valor |
|---------|-------|
| Total de respostas avaliadas | |
| Aprovadas (10–12) | |
| Parcialmente aprovadas (7–9) | |
| Reprovadas (4–6) | |
| Críticas (1–3) | |
| **Taxa de aprovação (aprovadas / total)** | |
| **Pontuação média do lote** | |
| Dimensão com menor média (gargalo) | |

---

## 6. Ocorrências por Tipo de Falha

| Tipo de falha | Quantidade | % do lote | Respostas afetadas (nº) |
|---------------|:---:|:---:|---|
| ALU — Alucinação | | | |
| INV — Inversão de regra | | | |
| VER — Conflito de versão | | | |
| INC — Incompletude | | | |
| GRD — Violação de guardrail | | | |
| CTX — Falha de contexto | | | |
| AUS — Ausência de resposta | | | |

---

## 7. Ações Recomendadas

> Registrar ações identificadas com base nas falhas encontradas.

| Prioridade | Problema identificado | Ação recomendada | Responsável | Prazo |
|:---:|---|---|---|---|
| Alta | | | | |
| Alta | | | | |
| Média | | | | |
| Baixa | | | | |

---

## 8. Assinatura e Controle

| Campo | Preencher |
|-------|-----------|
| Avaliado por | |
| Data de conclusão | |
| Revisado por | |
| Versão da rubrica utilizada | 1.0 |
| Próxima avaliação agendada | |

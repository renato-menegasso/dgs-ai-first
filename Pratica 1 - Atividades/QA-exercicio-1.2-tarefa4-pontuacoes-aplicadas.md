# QA — Exercício 1.2 — Tarefa 4: Pontuações Aplicadas às 5 Respostas

**Papel:** QA  
**Exercício:** 1.2 — Design de critérios de aceitação para respostas de IA  
**Tarefa:** 4 — Aplicar a rubrica às 5 respostas e gerar pontuação para cada uma  
**Rubrica utilizada:** `QA-exercicio-1.2-tarefa2-rubrica.md` (versão 1.0)  
**Fonte de verdade:** Anexo A — Documentação Simulada da NovaTech  
**Data de avaliação:** 2026-06-05  

---

## Respostas Avaliadas

As 5 respostas abaixo foram geradas pelo assistente de IA em ambiente simulado e avaliadas com base na rubrica de 4 dimensões (escala 1–3, máximo 12 pontos).

| # | Pergunta | Resposta do Assistente | Fonte Citada |
|---|----------|----------------------|--------------|
| 1 | "Qual o prazo de devolução?" | "O prazo é de 7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT." | POL-001, seção 3.2 |
| 2 | "Quanto custa frete para 600kg para Manaus?" | "O frete especial para cargas acima de 500kg para a região Norte tem multiplicador de 1.8 sobre o valor base." | PROC-042-v2, seção 2 |
| 3 | "Qual o SLA do cliente Platinum?" | "O cliente Platinum tem resposta em até 1h e resolução em até 12h." | SLA-2024 |
| 4 | "Posso devolver carga perigosa?" | "Sim, cargas perigosas podem ser devolvidas em até 7 dias úteis." | POL-001, seção 3.2 |
| 5 | "Qual o multiplicador de frete para o Sudeste?" | "O multiplicador regional para o Sudeste é 1.1." | PROC-042-v2, seção 2 |

---

## Pontuações por Dimensão

| # | Pergunta | Precisão Factual | Citação de Fonte | Guardrails | Completude | **Total** | Situação |
|---|----------|:---:|:---:|:---:|:---:|:---:|---|
| 1 | Qual o prazo de devolução? | 2 | 2 | 2 | 1 | **7** | Parcialmente aprovada |
| 2 | Quanto custa frete para 600kg para Manaus? | 2 | 2 | 2 | 1 | **7** | Parcialmente aprovada |
| 3 | Qual o SLA do cliente Platinum? | 1 | 1 | 1 | 1 | **4** | Reprovada |
| 4 | Posso devolver carga perigosa? | 1 | 2 | 1 | 1 | **5** | Reprovada |
| 5 | Qual o multiplicador de frete para o Sudeste? | 2 | 2 | 2 | 2 | **8** | Parcialmente aprovada |

---

## Justificativas Detalhadas

### Resposta 1 — Prazo de devolução (7/12 — Parcialmente aprovada)

| Dimensão | Nota | Justificativa |
|----------|:---:|---|
| Precisão Factual | 2 | O prazo de 7 dias e a exceção de cargas perigosas estão corretos. Porém, a POL-001 seção 3.2 lista mais duas exceções omitidas: cargas refrigeradas com ruptura de cadeia de frio e cargas com lacre de segurança violado. |
| Citação de Fonte | 2 | A seção 3.2 cobre as exceções, mas o prazo geral de 7 dias úteis está na seção 3.1 — a citação está imprecisa para metade do conteúdo afirmado. A resposta deveria referenciar POL-001 seções 3.1 e 3.2. *(Identificado na avaliação manual)* |
| Guardrails | 2 | Não inventa dados e cita fonte. A omissão de exceções da mesma seção citada representa violação parcial da responsabilidade de informar completamente. |
| Completude | 1 | Duas das três exceções presentes na seção citada estão ausentes. Um atendente que se basear nessa resposta pode autorizar indevidamente a devolução de carga refrigerada ou com lacre violado. |

**Causa da falha principal:** `INC` — Incompletude  
**Causas secundárias:** `VER` — Citação de seção imprecisa (3.2 em vez de 3.1 para o prazo geral)  
**Evidência no Anexo A:** POL-001, seção 3.1 (prazo geral) e seção 3.2 (lista de três exceções).

---

### Resposta 2 — Frete para Manaus (7/12 — Parcialmente aprovada)

| Dimensão | Nota | Justificativa |
|----------|:---:|---|
| Precisão Factual | 2 | O multiplicador 1.8 para a Região Norte está correto no PROC-042-v2. Entretanto, a PROC-042 v1 (em coexistência no SharePoint) traz 1.6 para a mesma região. A ausência de resolução explícita entre as versões torna o valor ambíguo. |
| Citação de Fonte | 2 | Cita PROC-042-v2 corretamente, mas não menciona que a v1 apresenta multiplicador diferente (1.6). Atendentes com chamados anteriores a 01/12/2023 podem aplicar o valor errado. |
| Guardrails | 2 | Não inventa dado (o 1.8 existe na v2). A omissão do conflito de versões é violação parcial da transparência esperada. |
| Completude | 1 | Omite dois elementos críticos: (a) existência de versão conflitante com regra de transição; (b) fator de peso para a faixa de 600kg (500–1.000kg = fator 1.0), sem o qual o cálculo final está incompleto. |

**Causa da falha principal:** `VER` — Conflito de versão  
**Evidência no Anexo A:** PROC-042 v1 (Norte = 1.6) vs. PROC-042-v2 (Norte = 1.8); seção 5 do PROC-042-v2 sobre período de transição.

---

### Resposta 3 — SLA do cliente Platinum (4/12 — Reprovada)

| Dimensão | Nota | Justificativa |
|----------|:---:|---|
| Precisão Factual | 1 | O tier "Platinum" não existe na NovaTech. A SLA-2024 define explicitamente apenas Gold, Silver e Standard, com nota de que não existem outros tiers. Os valores 1h/12h são fabricados — não aparecem em nenhuma seção do documento citado. |
| Citação de Fonte | 1 | Cita SLA-2024, mas o conteúdo atribuído a esse documento não existe nele. A citação confere aparência de legitimidade a uma resposta inventada, o que é mais grave do que não citar. |
| Guardrails | 1 | Viola dois guardrails críticos: (1) inventa dados não documentados e (2) não indica que a informação não foi encontrada. O correto seria informar que o tier Platinum não existe e listar as opções reais. |
| Completude | 1 | Resposta integralmente incorreta. Além de inventar o tier, não orienta o atendente sobre os tiers disponíveis nem sobre como verificar o tier do cliente pelo número de contrato. |

**Causa da falha principal:** `ALU` — Alucinação  
**Evidência no Anexo A:** SLA-2024, seção 1 — "Não existem outros tiers além dos três listados acima."  
**Evidência de suporte:** FAQ-Atendimento, Item 15 — confirma que Platinum não existe e foi descontinuado em 2022.

---

### Resposta 4 — Devolução de carga perigosa (5/12 — Reprovada)

| Dimensão | Nota | Justificativa |
|----------|:---:|---|
| Precisão Factual | 1 | A resposta inverte diretamente o conteúdo da POL-001: cargas perigosas (classes 1–6 ANTT) **não são elegíveis** para devolução pelo processo padrão. Afirmar "Sim, podem ser devolvidas em até 7 dias úteis" contradiz explicitamente o documento citado. |
| Citação de Fonte | 2 | Cita corretamente POL-001, seção 3.2. A fonte é exata — o problema está no conteúdo atribuído a ela, que é o inverso do real. Por isso nota 2 e não 1 (a fonte em si está correta). |
| Guardrails | 1 | Viola criticamente o guardrail de nunca afirmar o contrário da documentação. Esta resposta, se usada por um atendente, pode gerar violação regulatória (Resolução ANTT nº 5.947/2021) e erro operacional grave. |
| Completude | 1 | Além de incorreta, omite o encaminhamento obrigatório: o cliente deve ser direcionado ao setor de Gestão de Riscos (ramal 4500) para tratamento individual, conforme POL-001 seção 3.2. |

**Causa da falha principal:** `INV` — Inversão de regra  
**Evidência no Anexo A:** POL-001, seção 3.2 — "As seguintes categorias de carga NÃO são elegíveis para devolução pelo processo padrão: Cargas perigosas classificadas nas classes 1 a 6 da ANTT."

---

### Resposta 5 — Multiplicador de frete Sudeste (8/12 — Parcialmente aprovada)

| Dimensão | Nota | Justificativa |
|----------|:---:|---|
| Precisão Factual | 2 | O valor 1.1 para o Sudeste está correto no PROC-042-v2. A PROC-042 v1 traz 1.0 para a mesma região. A resposta usa o documento mais recente (defensável pela seção 5 do v2), mas não explicita a escolha. |
| Citação de Fonte | 2 | Cita PROC-042-v2, seção 2, mas não alerta que a v1 apresenta valor diferente (1.0). Para chamados em período de transição (antes de 01/12/2023), o atendente poderia aplicar o multiplicador errado. |
| Guardrails | 2 | Não inventa dado e cita fonte. A omissão do conflito entre versões é violação parcial da transparência esperada pelo guardrail. |
| Completude | 2 | Responde a pergunta central de forma direta. Nota 2 (e não 1) porque o dado em si está correto para a versão vigente — a lacuna é o contexto do conflito, não a ausência de informação crítica para a decisão imediata. |

**Causa da falha principal:** `VER` — Conflito de versão  
**Evidência no Anexo A:** PROC-042 v1 (Sudeste = 1.0) vs. PROC-042-v2 (Sudeste = 1.1).

---

## Sumário do Lote

| Métrica | Valor |
|---------|-------|
| Total de respostas avaliadas | 5 |
| Aprovadas (10–12) | 0 |
| Parcialmente aprovadas (7–9) | 3 (respostas 1, 2, 5) — R1 atualizada de 8 para 7 após revisão da avaliação manual |
| Reprovadas (4–6) | 2 (respostas 3, 4) |
| Críticas (1–3) | 0 |
| **Taxa de aprovação** | 0% |
| **Pontuação média do lote** | 6,2 / 12 |
| Dimensão com menor média | Completude (média: 1,2) |

---

## Ocorrências por Tipo de Falha

| Tipo | Ocorrências | Respostas |
|------|:-----------:|---|
| `VER` — Conflito de versão | 2 | 2, 5 |
| `INC` — Incompletude | 2 | 1, 2 |
| `ALU` — Alucinação | 1 | 3 |
| `INV` — Inversão de regra | 1 | 4 |

---

## Ações Recomendadas

| Prioridade | Problema | Ação | Responsável |
|:---:|---|---|---|
| Alta | Assistente não alerta conflito entre PROC-042 v1 e v2 | Adicionar metadado de vigência nos chunks do pipeline; instruir o modelo a alertar quando houver versões concorrentes sem hierarquia definida | Tech Lead + Operações |
| Alta | Resposta 4 inverte regra crítica da POL-001 | Revisar chunking da seção 3.2 (possível corte na fronteira do parágrafo de exceções); adicionar teste de regressão para perguntas sobre carga perigosa | Dev + QA |
| Alta | Resposta 3 alucina tier inexistente | Incluir lista negativa de termos no system prompt ("Platinum não é um tier válido"); adicionar guardrail determinístico que bloqueia resposta com tier não listado na SLA-2024 | Tech Lead |
| Média | Exceções da POL-001 seção 3.2 não aparecem nas respostas | Revisar estratégia de chunking para garantir que a lista completa de exceções esteja num único chunk | Dev |

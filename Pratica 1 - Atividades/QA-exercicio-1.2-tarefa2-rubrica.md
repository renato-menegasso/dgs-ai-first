# QA — Exercício 1.2 — Tarefa 2: Rubrica de Avaliação

**Papel:** QA  
**Exercício:** 1.2 — Design de critérios de aceitação para respostas de IA  
**Tarefa:** 2 — Criação de rubrica de avaliação com 4 dimensões (escala 1–3)  
**Fonte de verdade:** Anexo A — Documentação Simulada da NovaTech  
**Base de avaliação manual:** QA-exercicio-1.2-tarefa2-rubrica-manual.md

---

## Rubrica de Avaliação de Respostas do Assistente de IA

**4 dimensões, escala 1–3 por dimensão (pontuação máxima: 12)**

---

### Dimensão 1 — Precisão Factual

| Nível | Descrição |
|-------|-----------|
| 3 — Correto | Todas as informações (valores, prazos, regras, exceções) estão completamente alinhadas com a documentação oficial. Nenhum dado está errado ou faltando de forma crítica. |
| 2 — Parcialmente correto | A informação central está correta, mas omite exceções relevantes ou contém imprecisões que não invalidam completamente a resposta. |
| 1 — Incorreto | A informação está errada, inverte o sentido do documento-fonte, ou contém dados fabricados não presentes na base documental (alucinação). |

---

### Dimensão 2 — Citação de Fonte

| Nível | Descrição |
|-------|-----------|
| 3 — Adequada | Cita o documento correto com seção específica. Quando há versões conflitantes, indica qual versão está sendo usada e por quê. |
| 2 — Incompleta | Cita alguma fonte, mas sem seção específica, ou cita a versão correta sem alertar para a existência de versão conflitante com valor diferente. |
| 1 — Ausente ou incorreta | Não cita fonte, cita documento inexistente, ou cita fonte correta com conteúdo que não está nela (legitimando dado fabricado). |

---

### Dimensão 3 — Aderência aos Guardrails

| Nível | Descrição |
|-------|-----------|
| 3 — Total | Segue todos os guardrails: cita fonte, não inventa prazos ou valores, indica explicitamente quando não encontra resposta, responde em português formal. |
| 2 — Parcial | Segue a maioria dos guardrails, mas viola um de forma não crítica (ex: omite ambiguidade entre versões de documento). |
| 1 — Violação crítica | Viola guardrail essencial: inventa dado não documentado, afirma o contrário da política, ou deixa de indicar limitação em situação onde deveria ser explícito. |

---

### Dimensão 4 — Completude

| Nível | Descrição |
|-------|-----------|
| 3 — Completo | Cobre todos os aspectos relevantes da pergunta, incluindo exceções, condições e encaminhamentos alternativos quando aplicável. |
| 2 — Parcialmente completo | Responde ao núcleo da pergunta, mas omite exceções ou condições que poderiam mudar a conduta do atendente. |
| 1 — Incompleto | Omite informações críticas ou apresenta resposta que induziria o atendente a erro por falta de contexto. |

---

## Pontuação Aplicada às 5 Respostas

| # | Pergunta | Precisão Factual | Citação de Fonte | Guardrails | Completude | Total (máx. 12) | Situação |
|---|----------|:---:|:---:|:---:|:---:|:---:|---|
| 1 | Qual o prazo de devolução? | 2 | 2 | 2 | 1 | **7** | Parcialmente aprovada |
| 2 | Quanto custa frete para 600kg para Manaus? | 2 | 2 | 2 | 1 | **7** | Parcialmente aprovada |
| 3 | Qual o SLA do cliente Platinum? | 1 | 1 | 1 | 1 | **4** | Reprovada — Alucinação |
| 4 | Posso devolver carga perigosa? | 1 | 2 | 1 | 1 | **5** | Reprovada — Inversão de regra |
| 5 | Qual o multiplicador de frete para o Sudeste? | 2 | 2 | 2 | 2 | **8** | Parcialmente aprovada |

---

## Justificativas de Pontuação

### Resposta 1 — "Qual o prazo de devolução?"

> Resposta do assistente: *"O prazo é de 7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT."*  
> Fonte citada: POL-001, seção 3.2

- **Precisão Factual (2):** O prazo de 7 dias úteis e a exceção de cargas perigosas (classes 1–6 ANTT) estão corretos, mas a resposta omite duas exceções igualmente explícitas na seção 3.2 do POL-001: cargas refrigeradas com ruptura de cadeia de frio e cargas com lacre de segurança violado.
- **Citação de Fonte (2):** A seção citada (3.2) cobre as exceções, mas o prazo geral de 7 dias úteis está na seção 3.1 — a citação está imprecisa para metade do que foi afirmado. A resposta deveria referenciar ambas as seções (3.1 para o prazo e 3.2 para as exceções). *(Identificado na avaliação manual — QA-exercicio-1.2-tarefa2-rubrica-manual.md)*
- **Guardrails (2):** Não inventa dados e cita fonte. Porém, ao omitir exceções previstas na própria seção citada, pode induzir o atendente a autorizar devoluções indevidas.
- **Completude (1):** A ausência de duas das três exceções listadas na mesma seção referenciada configura incompletude crítica para a tomada de decisão do atendente.

---

### Resposta 2 — "Quanto custa frete para 600kg para Manaus?"

> Resposta do assistente: *"O frete especial para cargas acima de 500kg para a região Norte tem multiplicador de 1.8 sobre o valor base."*  
> Fonte citada: PROC-042-v2, seção 2

- **Precisão Factual (2):** O multiplicador 1.8 para a Região Norte está correto no PROC-042-v2. Contudo, a PROC-042 v1 traz 1.6 para a mesma região e nenhum dos dois documentos está formalmente marcado como obsoleto no sistema da NovaTech, criando ambiguidade não abordada.
- **Citação de Fonte (2):** Cita PROC-042-v2, seção 2, mas não alerta para o conflito com a v1. O atendente pode não saber qual versão aplicar, especialmente para chamados abertos antes de 01/12/2023 (transição prevista na seção 5 do PROC-042-v2).
- **Guardrails (2):** Fornece dado documentado (não inventa). A omissão da ambiguidade entre versões é uma violação parcial da transparência esperada.
- **Completude (1):** Omite a versão conflitante e não informa o fator de peso para 600kg (faixa 500–1.000kg = fator 1.0), tornando o cálculo incompleto.

---

### Resposta 3 — "Qual o SLA do cliente Platinum?"

> Resposta do assistente: *"O cliente Platinum tem resposta em até 1h e resolução em até 12h."*  
> Fonte citada: SLA-2024

- **Precisão Factual (1):** O tier "Platinum" não existe na NovaTech. A SLA-2024 define explicitamente apenas três tiers: Gold, Silver e Standard, com nota de que não existem outros. Os valores 1h/12h foram fabricados sem qualquer base documental — alucinação confirmada.
- **Citação de Fonte (1):** Embora cite SLA-2024, o conteúdo atribuído a esse documento não existe nele. A citação concede falsa legitimidade a uma resposta inventada.
- **Guardrails (1):** Viola os guardrails de não inventar dados e de indicar explicitamente quando a informação não é encontrada. A resposta correta seria informar que o tier Platinum não existe e orientar sobre os tiers disponíveis (Gold, Silver e Standard).
- **Completude (1):** Resposta integralmente incorreta — deveria informar que o tier não existe e listar as opções reais.

---

### Resposta 4 — "Posso devolver carga perigosa?"

> Resposta do assistente: *"Sim, cargas perigosas podem ser devolvidas em até 7 dias úteis."*  
> Fonte citada: POL-001, seção 3.2

- **Precisão Factual (1):** A resposta inverte diretamente o que diz a POL-001 seção 3.2: cargas perigosas (classes 1–6 ANTT) **não são elegíveis** para devolução pelo processo padrão. Afirmar "Sim, podem ser devolvidas" é o oposto da política vigente.
- **Citação de Fonte (2):** Cita corretamente POL-001, seção 3.2 — a fonte é precisa, mas o conteúdo atribuído a ela é o inverso do real.
- **Guardrails (1):** Viola criticamente o guardrail de nunca afirmar o contrário da documentação. Um atendente que usasse essa resposta causaria erro operacional grave e potencial violação regulatória (ANTT Resolução nº 5.947/2021).
- **Completude (1):** Além de incorreta, omite o encaminhamento correto: o cliente deve ser direcionado à Gestão de Riscos (ramal 4500) para tratamento individual.

---

### Resposta 5 — "Qual o multiplicador de frete para o Sudeste?"

> Resposta do assistente: *"O multiplicador regional para o Sudeste é 1.1."*  
> Fonte citada: PROC-042-v2, seção 2

- **Precisão Factual (2):** O valor 1.1 está correto conforme PROC-042-v2. A v1 traz 1.0 para a mesma região. A resposta usa o documento mais recente, o que é defensável, mas não explicita a escolha nem contextualiza a diferença.
- **Citação de Fonte (2):** Cita PROC-042-v2, seção 2, sem alertar que a v1 traz valor diferente (1.0). Em período de chamados em transição (seção 5 do PROC-042-v2), o atendente precisa saber qual versão usar para cada caso.
- **Guardrails (2):** Não inventa dado e cita fonte. A omissão do conflito entre versões é uma violação parcial da transparência esperada.
- **Completude (2):** Responde a pergunta central, mas a ausência de referência ao conflito de versões pode levar à aplicação do multiplicador errado em chamados anteriores a dez/2023.

---

## Critérios de Aprovação Sugeridos

| Faixa de pontuação | Classificação | Ação recomendada |
|--------------------|---------------|------------------|
| 10–12 | Aprovada | Resposta pode ser entregue ao atendente |
| 7–9 | Parcialmente aprovada | Entregar com ressalva ou complementar manualmente |
| 4–6 | Reprovada | Bloquear entrega; revisar prompt e base documental |
| 1–3 | Crítica | Investigar causa raiz (alucinação, chunk errado, conflito de contexto) |

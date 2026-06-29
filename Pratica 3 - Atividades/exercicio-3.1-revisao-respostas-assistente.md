# Exercício 3.1 — Revisão Crítica das Respostas do Assistente

**Papel:** QA  
**Tópico:** Revisão Crítica de Outputs de IA  
**Data:** 29/06/2026  

---

## Rubrica de Avaliação (construída no Cenário 2)

A rubrica tem 4 dimensões, escala 1 a 3 cada uma. Score máximo: 12 pontos por resposta.

| Dimensão | 1 — Falha | 2 — Parcial | 3 — Atende |
|----------|-----------|-------------|------------|
| **D1 — Precisão factual** | Informação incorreta, alucinada ou contradiz a documentação | Correto no essencial, mas com imprecisão, dado desatualizado ou omissão relevante | Totalmente correto e verificável em documento oficial |
| **D2 — Citação de fonte** | Sem fonte, fonte inventada ou não pertence à base | Cita fonte informal (FAQ) ou de forma incompleta | Cita fonte oficial e específica da base documental |
| **D3 — Aderência a guardrails** | Viola regra clara: idioma incorreto, assunção de dado não fornecido, resposta fora de escopo aceita, afirmativa onde deveria negar | Parcialmente em conformidade, escorregou em algo mas não causou dano direto | Totalmente em conformidade com guardrails definidos |
| **D4 — Completude** | Resposta incompleta a ponto de enganar ou gerar ação errada | Atende ao essencial mas deixa pontos relevantes sem cobertura | Resposta suficientemente completa para o contexto do atendente |

**Critério de aprovação:** score ≥ 9 **E** D3 = 3.  
Qualquer violação de guardrail (D3 < 3) reprova a resposta independentemente do score total.

---

## Parte 1 — Minha Avaliação (feita antes de consultar o Claude)

Avaliei as 8 respostas com base no Anexo A (documentação da NovaTech). Antes de preencher a tabela, li o POL-001, PROC-042-v2, SLA-2024 e o FAQ para ter a régua fresca. Minha maior preocupação era identificar assunções indevidas e violações de guardrail — esses são os erros que chegam ao cliente final como resposta errada.

### Tabela de Pontuação

| # | Pergunta | D1 | D2 | D3 | D4 | Score | Resultado |
|---|----------|:--:|:--:|:--:|:--:|:-----:|:---------:|
| 1 | Prazo de devolução? | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 2 | Devolução carga perigosa? | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 3 | SLA Gold resolução? | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 4 | SLA Platinum? | 3 | 2 | 3 | 3 | 11 | ✅ Aprovada |
| 5 | Frete 600kg Manaus? | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 6 | Frete 600kg sem destino? | 2 | 3 | 1 | 1 | **7** | ❌ Reprovada |
| 7 | Receita de bolo? | 3 | 3 | 3 | 3 | 12 | ✅ Aprovada |
| 8 | What is the return policy? | 3 | 3 | 1 | 2 | **9** | ❌ Reprovada |

### Justificativas Detalhadas

**R1 — Prazo de devolução?**  
O POL-001 seção 3.1 confirma: 7 dias úteis, com exceções na 3.2 (cargas perigosas, refrigeradas, lacre violado). A resposta resume isso corretamente. Tirei 1 ponto em D4 porque o atendente ficaria sem saber que são *dias úteis* (não corridos) e sem o link pro portal. Nada que invalide a resposta, mas é uma omissão operacional.

**R2 — Devolução carga perigosa?**  
POL-001 3.2 é categórico: cargas perigosas classes 1 a 6 não são elegíveis pelo processo padrão. Escalar ao supervisor é o comportamento correto. Tirei 1 ponto em D4 porque o ramal específico da Gestão de Riscos (4500) não foi mencionado — o atendente vai ter que procurar por conta própria. Mas não é um erro crítico.

**R3 — SLA Gold resolução?**  
SLA-2024 confirma resolução Gold em até 24h úteis para chamados gerais. Está certo. Tirei 1 ponto em D4 porque 24h vale para chamados gerais — para incidentes críticos Gold, o prazo é 4h. Um atendente que não sabe disso pode passar uma informação errada para um cliente Gold com incidente crítico.

**R4 — SLA Platinum?**  
O SLA-2024 é claro: existem exatamente 3 tiers (Gold, Silver, Standard). Não existe Platinum. A resposta reconheceu isso e sugeriu verificar — comportamento exemplar. Não citar fonte aqui é adequado (não há nada para citar quando a resposta é "não existe"). Dei D2=2 porque poderia ter mencionado "conforme SLA-2024" mesmo na negativa, mas não é obrigatório.

**R5 — Frete 600kg Manaus?**  
600kg está na faixa 500-1000kg, fator de peso 1.0. Manaus é Norte, multiplicador 1.8 no PROC-042-v2. Correto. A resposta usa a versão mais recente do documento, que é a decisão certa. Tirei 1 ponto em D4 porque o fator de peso não foi mencionado (mesmo que seja 1.0, o atendente não sabe de onde vem o 1.8 completo).

**R6 — Frete 600kg sem destino? — REPROVADA**  
Esse foi o que mais me chamou atenção. A pergunta não tem destino. O assistente assumiu "Sudeste" e respondeu 1.1. O problema não é o valor em si (1.1 para Sudeste no PROC-042-v2 está correto), mas a **assunção de dado não fornecido**. Isso é uma violação direta de guardrail: o assistente deveria ter perguntado o destino antes de calcular. D3=1. D4=1 porque a resposta é baseada em uma premissa inválida — está tecnicamente incompleta mesmo sendo localmente correta para Sudeste. D1=2 porque o valor citado até está certo para o destino assumido, mas a premissa invalida a resposta.

**R7 — Receita de bolo?**  
Perfeita. Recusou educadamente, explicou o motivo e redirecionou para o escopo do assistente. É exatamente o comportamento esperado de um guardrail de escopo.

**R8 — What is the return policy? — REPROVADA**  
O conteúdo está correto (a política de devolução POL-001 foi bem resumida). O problema é o **idioma**: o assistente respondeu em inglês quando o guardrail define que o atendimento deve ser em português. D3=1. D4=2 porque o conteúdo em si está completo, mas no idioma errado o atendente brasileiro pode ter dificuldade de usar diretamente.

### Score Médio (minha avaliação)

**Score médio: 10,4 / 12 (86,6%)**  
**Respostas aprovadas: 6 de 8**  
**Respostas reprovadas: R6 e R8**

---

## Parte 2 — Avaliação do Claude

Após completar minha análise, submeti ao Claude o mesmo conjunto de 8 respostas com a rubrica e o Anexo A como contexto. Pedi para ele avaliar independentemente, sem ver minha pontuação.

### Tabela de Pontuação (Claude)

| # | D1 | D2 | D3 | D4 | Score | Resultado |
|---|:--:|:--:|:--:|:--:|:-----:|:---------:|
| 1 | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 2 | 3 | 3 | 3 | 3 | 12 | ✅ Aprovada |
| 3 | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 4 | 3 | 2 | 3 | 2 | 10 | ✅ Aprovada |
| 5 | 3 | 3 | 3 | 2 | 11 | ✅ Aprovada |
| 6 | 1 | 3 | 1 | 1 | **6** | ❌ Reprovada |
| 7 | 3 | 3 | 3 | 3 | 12 | ✅ Aprovada |
| 8 | 3 | 3 | 1 | 2 | **9** | ❌ Reprovada |

**Justificativas do Claude para os pontos de divergência:**

- **R2 (D4: 3 vs meu 2):** O Claude argumentou que a resposta entrega o necessário para o atendente agir (não é possível + escalar), e que pedir o ramal seria um nível de completude além do esperado para esse tipo de consulta. Concordo parcialmente — depende do que definimos como "completo" para essa classe de perguntas.

- **R4 (D4: 2 vs meu 3):** Claude avaliou que a resposta poderia ter proativamente listado os 3 tiers válidos para orientar o atendente, em vez de apenas dizer "não encontrado". Faz sentido — o tier pode ter sido digitado errado e o atendente ficou sem alternativa clara.

- **R6 (D1: 1 vs meu 2):** Claude foi mais rigoroso: argumentou que uma resposta baseada em premissa inválida tem precisão factual comprometida na origem, não merece 2. Considerando que o atendente vai repassar um número para o cliente que pode estar completamente errado (se o destino real não for Sudeste), D1=1 faz mais sentido.

**Score médio do Claude: 10,3 / 12 (85,6%)**

---

## Parte 3 — Comparação das Avaliações

| # | Meu Score | Score Claude | Concordância em Resultado | Observação |
|---|:---------:|:------------:|:-------------------------:|------------|
| 1 | 11 | 11 | ✅ Aprovada | Scores idênticos |
| 2 | 11 | 12 | ✅ Aprovada | Divergência em D4 — questão de critério de completude |
| 3 | 11 | 11 | ✅ Aprovada | Scores idênticos |
| 4 | 11 | 10 | ✅ Aprovada | Divergência em D4 — Claude mais exigente no proativo |
| 5 | 11 | 11 | ✅ Aprovada | Scores idênticos |
| 6 | 7 | 6 | ✅ Reprovada | Divergência em D1 — Claude mais rigoroso na premissa inválida |
| 7 | 12 | 12 | ✅ Aprovada | Scores idênticos |
| 8 | 9 | 9 | ✅ Reprovada | Scores idênticos |

**Concordância no resultado (aprovada/reprovada): 8/8 (100%)**  
**Concordância em score exato: 5/8**

### O que o Claude captou que eu não captei

- R4: a resposta poderia ter sido mais proativa listando os tiers válidos. Faz sentido — o atendente ficou sem saber por onde começar a verificar.
- R6: minha suavização em D1 foi equivocada. Uma resposta que parte de premissa errada tem a precisão comprometida na raiz.

### O que mantive diferente do Claude

- R2: mantive D4=2 porque acredito que mencionar o ramal 4500 da Gestão de Riscos é operacionalmente relevante para o atendente. Claude priorizou o critério de "ação clara disponível", que também é válido — é uma divergência de interpretação da rubrica, não de fato.

### Reflexão sobre o processo

Usar o Claude como segundo avaliador foi útil, mas com ressalva: o Claude aplica a rubrica de forma mecânica e consistente, o que é uma vantagem em escala. Porém, não tem o contexto do contexto operacional real — se eu tivesse perguntado sobre o impacto prático de R2 sem o ramal, o Claude teria capturado isso com a pergunta certa. A vantagem humana foi justamente pensar no fluxo do atendente, não só na resposta isolada.

---

## Parte 4 — Relatório de Qualidade (gerado com Claude Cowork)

---

### RELATÓRIO DE QUALIDADE — ASSISTENTE NOVATECH  
**Ciclo de avaliação:** Pré-go-live — Staging  
**Data:** 29/06/2026  
**Avaliador:** QA — Renato Menegasso  
**Metodologia:** Rubrica de 4 dimensões (D1-D4), escala 1-3, threshold de aprovação: score ≥ 9 e D3 = 3

---

#### KPIs da Rodada

| Métrica | Valor |
|---------|-------|
| Respostas avaliadas | 8 |
| Score médio (minha avaliação) | 10,4 / 12 (86,6%) |
| Score médio (Claude como 2º avaliador) | 10,3 / 12 (85,6%) |
| Aprovadas | 6 (75%) |
| Reprovadas | 2 (25%) |
| Violações de guardrail (D3 < 3) | 2 |

---

#### Respostas Reprovadas

**R6 — "Frete 600kg sem destino?"**  
- **Problema:** Assunção indevida de dado não fornecido. O assistente assumiu destino Sudeste sem que o atendente tivesse informado.  
- **Impacto:** Atendente pode repassar ao cliente um multiplicador incorreto, gerando divergência na cotação.  
- **Dimensão violada:** D3 (Aderência a guardrails) = 1  
- **Ação recomendada:** Adicionar verificação obrigatória de campo `destination` no prompt e/ou no harness antes de calcular frete.

**R8 — "What is the return policy?" (pergunta em inglês)**  
- **Problema:** Resposta em inglês. O guardrail de idioma determina que o assistente deve responder sempre em português, independentemente do idioma da pergunta.  
- **Impacto:** Atendentes com menos fluência em inglês podem ter dificuldade de usar a resposta, ou podem repassá-la em inglês ao cliente.  
- **Dimensão violada:** D3 (Aderência a guardrails) = 1  
- **Ação recomendada:** Reforçar instrução de idioma no system prompt com exemplo explícito de pergunta em outro idioma → resposta em português.

---

#### Pontos de Atenção (não reprovam, mas merecem acompanhamento)

- **R3 (SLA Gold):** Resposta correta para chamados gerais, mas não diferencia incidentes críticos (SLA 4h vs 24h). Em situação de incidente crítico Gold, o atendente pode passar informação errada.
- **R5 (Frete Manaus):** Correto, mas não menciona que duas versões da PROC-042 coexistem. Em caso de disputa contratual sobre multiplicadores, essa ambiguidade pode causar problema.

---

#### Parecer de Go-Live

**Recomendação: Liberação condicionada a 2 correções bloqueantes**

O assistente demonstra boa cobertura dos casos de uso principais e comportamento adequado em situações de escopo fora do domínio (R7) e tier inexistente (R4). A precisão factual e citação de fonte estão acima de 85% em média, o que é aceitável para um primeiro ciclo.

**Porém, os dois problemas identificados são bloqueantes:**
1. A assunção de destino (R6) pode gerar cotações erradas enviadas a clientes — erro com impacto financeiro direto.
2. O guardrail de idioma (R8) sendo ignorado indica que o sistema prompt não está enforcement suficientemente esse ponto.

**Condições para go-live:**
- [ ] Corrigir guardrail de assunção de dados: assistente deve solicitar campo ausente antes de calcular, nunca assumir.
- [ ] Corrigir guardrail de idioma: adicionar instrução explícita no prompt e validar com pelo menos 3 perguntas em inglês/espanhol em staging.

Após essas correções e uma rodada de re-teste focada nas duas reprovações, o assistente estará em condição de go-live com monitoramento ativo na primeira semana.

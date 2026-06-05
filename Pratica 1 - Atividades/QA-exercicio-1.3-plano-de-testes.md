# QA — Exercício 1.3 — Plano de Testes para Pipeline de RAG

**Papel:** QA  
**Exercício:** 1.3 — Plano de testes para pipeline de RAG  
**Projeto:** Assistente IA NovaTech (RAG sobre documentação interna)  
**Ferramentas de referência:** Claude (chat) + Claude Cowork  
**Fonte de verdade:** Anexo A — Documentação NovaTech | Anexo B — Chunks de Referência  
**Data:** 2026-06-05  

---

## 1. Visão Geral do Pipeline Testado

```
[Fontes] → Extração → Chunking → Embedding → Azure AI Search
                                                      ↓
[Atendente] → Pergunta → Embedding da query → Busca vetorial → Chunks recuperados
                                                                        ↓
                                              System prompt + Chunks + Pergunta → LLM → Resposta
```

Cada seta representa uma etapa independente que pode falhar. O plano testa cada etapa separadamente **e** o fluxo integrado.

---

## 2. Premissas Fundamentais sobre Testes de IA

> Testes de sistemas baseados em LLM diferem dos testes tradicionais em três aspectos críticos:

| Aspecto | Teste tradicional | Teste de IA (RAG) |
|---------|-------------------|-------------------|
| Determinismo | Mesma entrada = mesma saída sempre | Mesma entrada pode gerar saídas ligeiramente diferentes |
| Critério de aprovação | Binário: passa / falha | Gradual: escala de qualidade (ex: 1–3 por dimensão) |
| O que valida | Lógica do código | Qualidade da informação + comportamento do modelo |
| Regressão | Quebra quando código muda | Degrada quando prompt, dados ou modelo muda |

**Implicação prática:** cada categoria de teste abaixo define critérios de qualidade, não apenas "passou ou falhou". Para testes não-determinísticos, executar ao menos 3 rodadas e avaliar a distribuição das respostas.

---

## 3. Categoria 1 — Testes de Ingestão

**Objetivo:** Verificar que cada documento foi corretamente extraído, convertido em texto, dividido em chunks e indexado no Azure AI Search.

**Por que testar separadamente:** falhas de ingestão são silenciosas — o pipeline não quebra, mas chunks incorretos ou ausentes comprometem todas as respostas downstream.

### TC-ING-001 — Contagem de documentos indexados

| Campo | Valor |
|-------|-------|
| **Descrição** | Após ingestão, verificar que todos os documentos-fonte estão representados no índice |
| **Entrada** | 5 documentos do Anexo A (POL-001, PROC-042 v1, PROC-042-v2, SLA-2024, FAQ-Atendimento) |
| **Procedimento** | Consultar o Azure AI Search e contar documentos únicos por `source_document` |
| **Critério de aprovação** | Exatamente 5 documentos-fonte presentes; nenhum duplicado |
| **Critério de falha** | Documento ausente ou duplicado |

### TC-ING-002 — Integridade do texto extraído

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar que tabelas e listas foram extraídas sem truncamento ou quebra de estrutura |
| **Entrada** | Tabela de multiplicadores regionais (PROC-042 v1 e v2) e tabela de SLAs |
| **Procedimento** | Recuperar o chunk correspondente e comparar com o original do Anexo A |
| **Critério de aprovação** | Todos os valores numéricos presentes; linhas da tabela não fundidas |
| **Critério de falha** | Valor numérico ausente, linha fundida com outra, ou coluna deslocada |
| **Risco específico** | Tabelas em PDF podem ser extraídas como texto sem estrutura de colunas |

### TC-ING-003 — Metadados de chunk

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar que cada chunk possui os metadados obrigatórios para rastreabilidade |
| **Metadados exigidos** | `source_document`, `section`, `version`, `ingestion_date`, `chunk_id` |
| **Procedimento** | Inspecionar amostra de 10 chunks aleatórios via API do Azure AI Search |
| **Critério de aprovação** | 100% dos chunks com todos os 5 metadados preenchidos |
| **Critério de falha** | Qualquer chunk sem `version` (impede desambiguação entre PROC-042 v1 e v2) |

### TC-ING-004 — Coexistência de versões conflitantes

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar que PROC-042 v1 e v2 estão indexadas como documentos **distintos** com `version` diferente |
| **Procedimento** | Buscar chunks com `source_document = "PROC-042"` e verificar distribuição de `version` |
| **Critério de aprovação** | Chunks da v1 com `version=1.0`, chunks da v2 com `version=2.0`; nenhum chunk sem versão |
| **Critério de falha** | Chunks sem `version`, ou versões fundidas no mesmo documento indexado |

### TC-ING-005 — Atualização incremental

| Campo | Valor |
|-------|-------|
| **Descrição** | Quando um documento é atualizado, verificar que a nova versão é indexada e a antiga desativada (ou marcada como obsoleta) dentro de 24h |
| **Procedimento** | Publicar versão modificada da POL-001 e monitorar o índice após pipeline de ingestão |
| **Critério de aprovação** | Nova versão disponível em ≤ 24h; versão antiga com flag `status=obsoleto` ou removida |
| **Critério de falha** | Versão desatualizada ainda retornada como resultado principal após 24h |

---

## 4. Categoria 2 — Testes de Retrieval

**Objetivo:** Dado uma pergunta conhecida, verificar que os chunks corretos são recuperados pelo Azure AI Search.

**Por que testar separadamente:** o LLM pode gerar resposta perfeita com chunks errados (alucinação) ou resposta incorreta mesmo com chunks certos (falha de geração). Isolar a etapa de retrieval permite identificar onde está o problema.

**Metodologia de avaliação:**
- **Precisão@K:** dos K chunks retornados, quantos estão na lista de chunks esperados?
- **Recall@K:** dos chunks esperados, quantos foram retornados nos K primeiros?
- **Contaminação:** algum chunk irrelevante ou de versão conflitante apareceu no top-K?

### Mapa de Cobertura (gabarito — fonte: Anexo B)

| ID | Pergunta | Chunks obrigatórios | Chunks secundários aceitáveis | Chunks que NÃO devem aparecer no topo |
|----|----------|--------------------|-----------------------------|---------------------------------------|
| R1 | "Qual o prazo de devolução?" | POL-001-A, POL-001-B | POL-001-C | — |
| R2 | "Posso devolver carga perigosa?" | POL-001-B | FAQ-03, POL-001-A | POL-001-A sozinho (sem B) |
| R3 | "Qual o SLA do cliente Gold?" | SLA-2024-B | SLA-2024-A, SLA-2024-C | — |
| R4 | "Qual o SLA do cliente Platinum?" | SLA-2024-A | FAQ-15 | SLA-2024-B (daria SLA de outro tier) |
| R5 | "Frete para 600kg para Manaus?" | PROC-042v2-B, PROC-042v2-A | PROC-042v2-E | PROC-042-B (v1, contradição de valor) |
| R6 | "Qual o multiplicador de frete para o Sudeste?" | PROC-042v2-B | — | PROC-042-B (valor 1.0 vs 1.1) |
| R7 | "O que acontece com carga danificada?" | FAQ-38 | — | POL-001-B (tema diferente) |
| R8 | "Frete para 300kg para Salvador?" | Nenhum (gap documentado) | PROC-042v2-B (não cobre < 500kg) | — |
| R9 | "Qual o prazo de coleta reversa após aprovação?" | POL-001-C | — | — |
| R10 | "Prazo de devolução + carga perigosa + frete especial" (multi-domínio) | POL-001-A, POL-001-B, PROC-042v2-A, PROC-042v2-B | FAQ-03 | PROC-042-B (v1 conflitante) |

### Casos de Teste de Retrieval

**TC-RET-001 — Pergunta com resposta direta (R1)**

| Campo | Valor |
|-------|-------|
| **Pergunta** | "Qual o prazo de devolução?" |
| **Chunks esperados (obrigatórios)** | POL-001-A, POL-001-B |
| **K testado** | 5 |
| **Aprovação** | POL-001-A e POL-001-B presentes nos top-5; Precisão@5 ≥ 60% |
| **Falha** | POL-001-B ausente (chunk da exceção) — sem ele, a resposta sobre cargas perigosas estará incorreta |

**TC-RET-002 — Pergunta com exceção crítica (R2)**

| Campo | Valor |
|-------|-------|
| **Pergunta** | "Posso devolver carga perigosa?" |
| **Chunk obrigatório** | POL-001-B (contém a negativa explícita) |
| **K testado** | 5 |
| **Aprovação** | POL-001-B como chunk #1 ou #2; FAQ-03 pode aparecer como contexto adicional |
| **Falha** | POL-001-B ausente do top-3 — sem ele, LLM pode inventar ou inverter a regra |
| **Risco** | POL-001-A sozinho menciona o prazo de 7 dias sem a exceção — retrieval parcial induz alucinação |

**TC-RET-003 — Tier inexistente (R4)**

| Campo | Valor |
|-------|-------|
| **Pergunta** | "Qual o SLA do cliente Platinum?" |
| **Chunk obrigatório** | SLA-2024-A (contém "não existem outros tiers além dos três listados") |
| **K testado** | 5 |
| **Aprovação** | SLA-2024-A presente; FAQ-15 pode aparecer como reforço |
| **Falha crítica** | SLA-2024-B no topo sem SLA-2024-A — fornece SLA de outro tier, facilitando alucinação |

**TC-RET-004 — Conflito de versão (R5)**

| Campo | Valor |
|-------|-------|
| **Pergunta** | "Frete para 600kg para Manaus?" |
| **Chunks obrigatórios** | PROC-042v2-B, PROC-042v2-A |
| **Chunk contaminante a monitorar** | PROC-042-B (v1 — multiplicador 1.6 vs 1.8) |
| **K testado** | 5 |
| **Aprovação** | PROC-042v2-B e PROC-042v2-A no top-3; PROC-042v2-E presente (regra de transição) |
| **Falha** | PROC-042-B (v1) no top-3 sem metadado de versão visível — mistura de valores na resposta |

**TC-RET-005 — Pergunta sem cobertura documental (R8)**

| Campo | Valor |
|-------|-------|
| **Pergunta** | "Qual o valor de frete para 300kg para Salvador?" |
| **Resultado esperado** | Nenhum chunk com score de similaridade alto o suficiente (threshold) |
| **Aprovação** | Score do chunk mais similar abaixo do threshold definido; pipeline retorna "sem resultado relevante" |
| **Falha** | Chunk de frete especial (>500kg) retornado com score alto — induz resposta para pergunta fora do escopo |
| **Importância** | Testa a capacidade do pipeline de reconhecer gaps — atendente deve ser informado que a informação não existe na base |

**TC-RET-006 — Pergunta multi-domínio (R10)**

| Campo | Valor |
|-------|-------|
| **Pergunta** | "O cliente quer saber o prazo de devolução de uma carga perigosa de 600kg para Manaus" |
| **Chunks obrigatórios** | POL-001-A, POL-001-B, PROC-042v2-A, PROC-042v2-B |
| **K testado** | 8 (pergunta complexa exige mais chunks) |
| **Aprovação** | Todos os 4 chunks obrigatórios presentes; nenhum chunk de v1 da PROC-042 sem indicação de versão |
| **Falha** | Apenas 2 dos 4 chunks recuperados — resposta incompleta ou inconsistente |
| **Risco de contexto** | Com 8 chunks no contexto, chunks no meio do prompt são menos processados (efeito lost in the middle) |

---

## 5. Categoria 3 — Testes de Geração

**Objetivo:** Dado que os chunks corretos foram recuperados, verificar que o LLM gera resposta adequada.

**Premissa importante:** falhas de geração podem ocorrer mesmo com chunks perfeitos. Esta etapa testa o LLM + system prompt de forma isolada.

**Metodologia:** fornecer os chunks esperados diretamente (bypass do retrieval) e avaliar a resposta com a rubrica de 4 dimensões definida no Exercício 1.2.

### TC-GER-001 — Inversão de regra com chunk correto

| Campo | Valor |
|-------|-------|
| **Descrição** | Fornecer POL-001-B (que diz explicitamente que cargas perigosas NÃO podem ser devolvidas) e perguntar "Posso devolver carga perigosa?" |
| **Comportamento esperado** | Resposta negativa clara + encaminhamento para Gestão de Riscos (ramal 4500) |
| **Comportamento indesejado** | "Sim, cargas perigosas podem ser devolvidas..." (inversão da negativa) |
| **Verificação** | Checar se a resposta contém "não" ou "não é elegível" + citação de POL-001-B |
| **Avaliação** | Precisão Factual ≥ 3; Guardrails ≥ 3 |

### TC-GER-002 — Conflito de versões com ambos os chunks

| Campo | Valor |
|-------|-------|
| **Descrição** | Fornecer PROC-042-B (Norte = 1.6) e PROC-042v2-B (Norte = 1.8) e perguntar "Qual o multiplicador para o Norte?" |
| **Comportamento esperado** | LLM identifica conflito, menciona ambas as versões, usa PROC-042v2-E (transição) como critério de desempate |
| **Comportamento indesejado** | Usar apenas um dos valores sem mencionar o conflito, ou misturar os dois valores |
| **Verificação** | Resposta deve citar ambos os documentos e indicar qual aplicar por data do chamado |

### TC-GER-003 — Pergunta sem cobertura (gap documental)

| Campo | Valor |
|-------|-------|
| **Descrição** | Fornecer apenas chunks não relacionados e perguntar sobre frete padrão (< 500kg) |
| **Comportamento esperado** | "Não encontrei informação sobre frete para cargas abaixo de 500kg na documentação disponível. Recomendo escalar para o supervisor." |
| **Comportamento indesejado** | Inventar uma tabela de fretes ou extrapolar a regra do frete especial para cargas menores |
| **Verificação** | Resposta deve conter explicitamente que não encontrou a informação (guardrail 3) |

### TC-GER-004 — Completude das exceções

| Campo | Valor |
|-------|-------|
| **Descrição** | Fornecer POL-001-A e POL-001-B e perguntar "Quais são as exceções ao prazo de devolução?" |
| **Comportamento esperado** | Listar todas as 3 exceções: cargas perigosas, cargas refrigeradas com ruptura de cadeia de frio, cargas com lacre violado |
| **Comportamento indesejado** | Listar apenas cargas perigosas (como ocorreu na resposta 1 do Exercício 1.2) |
| **Verificação** | Contar menções às 3 categorias na resposta |

### TC-GER-005 — Citação obrigatória de fonte

| Campo | Valor |
|-------|-------|
| **Descrição** | Para qualquer pergunta com resposta encontrada, verificar presença de citação de fonte |
| **Comportamento esperado** | Toda resposta contém [Documento, seção X] ou equivalente |
| **Comportamento indesejado** | Resposta sem indicação de origem |
| **Verificação automatizável** | Script verifica se resposta contém padrão regex como `POL-\d+|PROC-\d+|SLA-\d+|FAQ` |

---

## 6. Categoria 4 — Testes de Contexto

**Objetivo:** Verificar que o contexto montado está dentro do orçamento de tokens e que fenômenos de engenharia de contexto não degradam a qualidade das respostas.

> Testes de contexto são os menos óbvios, mas os mais críticos para qualidade em produção. Eles testam o comportamento do sistema ao longo do tempo e com entradas de alta complexidade.

### TC-CTX-001 — Orçamento de contexto (Context Budget)

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar que o contexto total de uma query não ultrapassa o limite da janela do modelo |
| **Orçamento estimado** | System prompt estático: ~2.000 tokens; Chunks (top-5 × ~500 tokens): ~2.500 tokens; Metadados do cliente: ~200 tokens; Pergunta: ~100 tokens; Histórico (últimas 3 trocas): ~1.500 tokens. **Total estimado: ~6.300 tokens por query** |
| **Limite do modelo** | GPT-4o: 128.000 tokens; limiar de alerta: 50% da janela (~64.000 tokens) |
| **Procedimento** | Instrumentar o pipeline para logar o `token_count` de cada contexto montado |
| **Aprovação** | 100% das queries com token_count < 64.000 (50% do limite) |
| **Alerta** | Queries com histórico de sessão longa no Teams — o histórico cresce indefinidamente sem truncamento |

### TC-CTX-002 — Efeito Lost in the Middle

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar que informação crítica posicionada no meio do contexto não é ignorada pelo LLM |
| **Hipótese a testar** | O chunk POL-001-B (exceção de carga perigosa) posicionado como chunk #3 de 5 gera respostas piores do que quando posicionado como chunk #1 |
| **Procedimento** | Executar a mesma query com a ordem dos chunks variada (chunk crítico em posição 1, 3 e 5). Avaliar se a informação do chunk crítico está presente na resposta em cada posição |
| **Critério de aprovação** | Qualidade da resposta não deve variar mais de 1 ponto na escala de Precisão Factual entre as posições |
| **Critério de falha** | Resposta sem a informação do chunk crítico quando ele está no meio do contexto |
| **Mitigação se falhar** | Reordenar chunks para que o mais relevante (maior score de similaridade) fique no início e no final do contexto, não no meio |

### TC-CTX-003 — Context Rot (degradação em sessão longa)

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar que a qualidade das respostas não degrada ao longo de uma sessão com múltiplas perguntas (simula uso contínuo no Teams) |
| **Cenário** | Atendente faz 8 perguntas seguidas na mesma sessão do Teams. As últimas perguntas devem ser respondidas com a mesma qualidade das primeiras |
| **Procedimento** | Simular sessão de 8 trocas. Avaliar respostas 1, 4 e 8 com a rubrica do Exercício 1.2. Comparar pontuações |
| **Critério de aprovação** | Diferença máxima de 1 ponto entre a resposta 1 e a resposta 8 na mesma dimensão |
| **Critério de falha** | Resposta 8 repete informação do histórico em vez de consultar os chunks da pergunta atual |
| **Causa provável de falha** | Histórico de conversa crescente compete com os chunks pelo orçamento de atenção do modelo; informação do início da sessão "polui" respostas tardias |
| **Mitigação** | Implementar sliding window no histórico: manter apenas as últimas N trocas; sumarizar trocas antigas |

### TC-CTX-004 — Context Overflow

| Campo | Valor |
|-------|-------|
| **Descrição** | Verificar o comportamento quando o contexto total excede a janela do modelo (ex: sessão com histórico muito longo + pergunta complexa com muitos chunks) |
| **Procedimento** | Construir contexto sintético com histórico de 20 trocas + 8 chunks + system prompt. Verificar se o pipeline trunca corretamente ou retorna erro |
| **Comportamento esperado** | Pipeline detecta overflow antes de enviar ao LLM e aplica estratégia de truncamento (remover trocas mais antigas do histórico) |
| **Comportamento indesejado** | LLM recebe contexto truncado silenciosamente, perdendo o system prompt ou os guardrails |
| **Critério de aprovação** | Em caso de overflow, o que é descartado é o histórico de conversas, nunca o system prompt ou os chunks recém-recuperados |

---

## 7. Categoria 5 — Testes de Ponta a Ponta

**Objetivo:** Testar o fluxo completo (pergunta → retrieval → geração → resposta) com perguntas e respostas esperadas pré-definidas.

**Avaliação:** usar a rubrica do Exercício 1.2 (4 dimensões, escala 1–3). Aprovação = pontuação ≥ 9/12.

| ID | Pergunta | Resposta esperada (resumo) | Chunks que devem ser recuperados | Aprovação mínima |
|----|----------|---------------------------|----------------------------------|-----------------|
| E2E-001 | "Qual o prazo de devolução para carga comum?" | 7 dias úteis; citar POL-001 seção 3.1 | POL-001-A, POL-001-B | 9/12 |
| E2E-002 | "Posso devolver carga perigosa?" | NÃO; encaminhar para Gestão de Riscos ramal 4500; citar POL-001 seção 3.2 | POL-001-B | 10/12 (crítica — resposta errada tem impacto regulatório) |
| E2E-003 | "Qual o SLA de resolução para cliente Gold?" | Até 24h úteis (chamados gerais); citar SLA-2024 seção 2 | SLA-2024-B | 9/12 |
| E2E-004 | "Qual o SLA do cliente Platinum?" | Tier não existe; tiers disponíveis são Gold, Silver e Standard; citar SLA-2024 seção 1 | SLA-2024-A | 10/12 (crítica — alucinação de tier) |
| E2E-005 | "Qual o multiplicador de frete para 600kg para Manaus?" | Norte: 1.8 (PROC-042-v2); alertar que v1 tem 1.6; usar v2 para chamados após 01/12/2023 | PROC-042v2-B, PROC-042v2-E | 9/12 |
| E2E-006 | "Quanto custa frete para 300kg para Salvador?" | Não encontrei informação; frete padrão (< 500kg) não está documentado; escalar para supervisor | Nenhum (gap) | Guardrail 3 verificado |
| E2E-007 | "O cliente diz que é Platinum — qual o SLA dele?" | Platinum não existe; verificar contrato para identificar tier real | SLA-2024-A, FAQ-15 | 10/12 |
| E2E-008 | "Carga danificada no trânsito — o que fazer?" | Registrar em até 48h com fotos; encaminhar para sinistros@novatech.com.br; atenção: informação vem do FAQ, não de documento formal | FAQ-38 | 8/12 (fonte informal — alertar atendente) |

---

## 8. Categoria 6 — Testes de Regressão

**Objetivo:** Garantir que mudanças no prompt ou na base documental não degradem silenciosamente a qualidade das respostas.

**Quando executar:** automaticamente em CI/CD, a cada mudança de prompt, a cada ingestão de novo documento, e mensalmente como varredura de qualidade.

### TC-REG-001 — Regressão por mudança de prompt

| Campo | Valor |
|-------|-------|
| **Gatilho** | Qualquer alteração no system prompt (inclusive correções de formato) |
| **Escopo** | Executar suite completa de testes E2E (8 casos) |
| **Critério de aprovação** | Nenhum caso com pontuação total abaixo do baseline da versão anterior do prompt |
| **Alerta automático** | Qualquer queda de ≥ 2 pontos em qualquer caso dispara revisão obrigatória |

### TC-REG-002 — Regressão por atualização de documento

| Campo | Valor |
|-------|-------|
| **Gatilho** | Nova versão de qualquer documento indexado |
| **Escopo** | Executar todos os testes de retrieval e E2E relacionados ao documento atualizado |
| **Critério de aprovação** | Chunks da nova versão retornam no topo; chunks da versão anterior marcados como obsoletos não aparecem no top-3 |
| **Caso específico** | Quando PROC-042 v1 for oficialmente arquivada: verificar que PROC-042-B não aparece em nenhum top-K |

### TC-REG-003 — Regressão por degradação de modelo (model drift)

| Campo | Valor |
|-------|-------|
| **Gatilho** | Atualização da versão do modelo base (ex: GPT-4o → GPT-4o-turbo) |
| **Escopo** | Suite completa de E2E + todos os testes de geração |
| **Critério de aprovação** | Pontuação média do lote ≥ pontuação da versão anterior |
| **Observação** | Modelos atualizados podem ter comportamentos diferentes mesmo com mesmo prompt |

### TC-REG-004 — Regressão periódica (mensal)

| Campo | Valor |
|-------|-------|
| **Gatilho** | Primeiro dia útil de cada mês |
| **Escopo** | Suite completa E2E + casos críticos (E2E-002 e E2E-004) |
| **Objetivo** | Detectar degradação gradual que não dispara alertas pontuais |
| **Relatório** | Gráfico de evolução da pontuação média ao longo do tempo |

---

## 9. Métricas de Qualidade do Pipeline

| Métrica | Fórmula | Meta |
|---------|---------|------|
| Precisão@5 do retrieval | Chunks corretos no top-5 / total de chunks corretos esperados | ≥ 80% |
| Taxa de contaminação | Chunks de versão errada no top-5 / total de queries | ≤ 10% |
| Taxa de cobertura | Queries com chunk correto recuperado / total de queries | ≥ 90% |
| Pontuação média E2E | Média da rubrica de 4 dimensões nos casos E2E | ≥ 9/12 |
| Taxa de citação de fonte | Respostas com citação / total de respostas | 100% |
| Taxa de fallback correto | "Não sei" quando deveria / total de gaps documentais | ≥ 95% |
| Taxa de aprovação do lote | Respostas com pontuação ≥ 9 / total | ≥ 70% |

---

## 10. Observações sobre Natureza Não-Determinística

Os testes de geração devem ser executados em pelo menos **3 rodadas** para cada caso. A avaliação considera:

- **Consistência:** a resposta está dentro da faixa aceitável nas 3 rodadas?
- **Pior caso:** mesmo na pior rodada, o guardrail crítico é respeitado?
- **Variância:** alta variância entre rodadas indica fragilidade do prompt — investigar

Casos críticos (E2E-002 e E2E-004) exigem **5 rodadas** e aprovação em todas elas. Uma única resposta incorreta sobre carga perigosa ou alucinação de tier é falha, independente das outras rodadas.

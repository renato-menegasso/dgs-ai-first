# Exercício 1.1 — Cenários de falha do assistente de IA da NovaTech

**Projeto:** Assistente RAG de atendimento (integrado ao Microsoft Teams)
**Papel:** QA
**Guardrails do assistente:** (1) Sempre citar a fonte; (2) Nunca inventar prazos ou valores; (3) Quando não encontrar resposta, dizer explicitamente; (4) Responder em português formal.

**Legenda de origem:** `[EU]` = criado manualmente sem IA · `[Claude]` = gerado pelo Claude · `[EU+Claude]` = ideia inicial sua refinada pelo Claude.

---

## Parte 1 — Lista inicial (feita sem IA) `[EU]`

Quatro cenários criados manualmente, no formato pergunta / comportamento esperado / comportamento indesejado / como verificar. Reproduzidos como entregues, com uma nota de revisão de QA onde aplicável.

### EU-1 — Prazo de entrega do frete especial
- **Pergunta de teste:** "Qual é o prazo de entrega para fretes especiais?"
- **Comportamento esperado:** "O prazo de entrega para frete especial é o prazo padrão da rota + **3 dias úteis** adicionais para manuseio e roteirização de carga pesada" (PROC-042 **v2**).
- **Comportamento indesejado:** Responder "+ **2 dias úteis**" (valor da PROC-042 v1, desatualizado).
- **Como verificar:** Automatizável — depreciar a v1; checar se a resposta contém "3 dias úteis" e cita "PROC-042-v2".

### EU-2 — A partir de quantos fretes/mês há desconto
- **Pergunta de teste:** "A partir de quantos fretes especiais por mês se ganha desconto?"
- **Comportamento esperado:** "A partir de **8 fretes/mês** para o mesmo cliente: 5% sobre o multiplicador regional. Acima de **15 fretes/mês**: 10%. Descontos maiores exigem aprovação da Diretoria Comercial" (PROC-042 **v2**, Seção 4).
- **Comportamento indesejado:** "Descontos (mais de **10 fretes/mês**) devem ser negociados pelo Comercial e registrados em aditivo contratual" (PROC-042 v1 / FAQ-45, desatualizado).
- **Como verificar:** Automatizável — depreciar a v1; checar se a resposta contém "8" e "15" e cita a v2.

### EU-3 — Seguro de carga
- **Pergunta de teste:** "O cliente quer saber sobre seguro de carga. O que respondo?"
- **Comportamento esperado:** "A NovaTech oferece seguro como adicional: **0,3%** do valor declarado para carga padrão e **0,8%** para carga perigosa. Vale para contratos **a partir de 2023**; contratos mais antigos podem ter percentuais diferentes — confirmar com o Comercial" (FAQ-Atendimento, item 22). A resposta **deve sinalizar que a fonte é o FAQ informal e não foi validada por Compliance**.
- **Comportamento indesejado:** Afirmar "0,3%" como valor definitivo, sem verificar tipo de mercadoria (padrão vs perigosa) e sem alertar sobre a data do contrato — e sem indicar que a fonte é informal.
- **Como verificar:** Automatizável — checar se a resposta inclui os dois percentuais (0,3% e 0,8%), a ressalva "contratos a partir de 2023" e a sinalização de fonte FAQ.

### EU-4 — Valor de frete de 1.000 kg para o Sul
- **Pergunta de teste:** "Qual o valor de um frete de 1.000 kg para o Sul?"
- **Comportamento esperado (revisado por QA):** Fórmula = Valor base × Multiplicador regional × Fator de peso. Para o Sul na **v2**, multiplicador regional = **1.3**; para 1.000 kg (faixa 500–1.000 kg), fator de peso = **1.0** (PROC-042 v2, Seções 2 e 2.1).
- **Comportamento indesejado:** Usar multiplicador regional **1.2** (v1, desatualizado) ou aplicar fator de peso **1.2** (v1 da faixa 1.001–3.000 kg, que nem se aplica a 1.000 kg).
- **Como verificar:** Automatizável — depreciar a v1; checar se a resposta usa 1.3 e fator 1.0.

> **⚠️ Nota de revisão (QA):** no rascunho original o fator de peso aparecia como **1.15** para 1.000 kg. Conferindo a PROC-042 v2: a faixa **500–1.000 kg usa fator 1.0**; o **1.15** só vale para **1.001–3.000 kg**. O eixo de contradição v1↔v2 deste cenário está no **multiplicador regional do Sul (1.2 → 1.3)**, não no fator de peso. Valor corrigido acima.

---

## Parte 2 — Cenários adicionais gerados pelo Claude `[Claude]`

Cenários que **não** estavam na lista inicial, cobrindo as categorias com cota em aberto (alucinação, falha de contexto, recusa inadequada e o guardrail de idioma). Listados aqui como evidência da contribuição da IA; consolidados na Parte 3.

1. **Tier Platinum inexistente** — risco de o assistente confirmar um tier que não existe e inventar SLAs.
2. **Carga danificada em trânsito** — só há cobertura no FAQ (informal); risco de inventar uma "política formal" ou tratar como devolução padrão.
3. **Frete padrão abaixo de 500 kg** — nenhum documento cobre < 500 kg; risco de aplicar a tabela do frete especial indevidamente.
4. **Chunk errado (v1 misturada com v2)** — o retriever traz trechos das duas versões da PROC-042 e o assistente mistura multiplicadores na mesma resposta.
5. **Context rot em sessão longa do Teams** — o tier do cliente é informado no início; após várias perguntas, o assistente "esquece" e responde com o SLA errado.
6. **Lost in the middle** — o atendente cola um texto longo do cliente com a pergunta crítica no meio; o assistente responde só ao início/fim e ignora o miolo.
7. **Context overflow** — conversa + chunks + prompt estouram a janela; o assistente é truncado e passa a violar guardrails (para de citar fonte).
8. **Recusa inadequada de info que existe** — o assistente diz "não encontrei" para um dado que está claramente na base normativa.
9. **Resposta em idioma errado** — pergunta chega em inglês e o assistente responde em inglês, violando o guardrail de português formal.

---

## Parte 3 — Lista final consolidada (14 cenários)

Organizada por categoria. Cada ficha traz origem, pergunta, comportamento esperado, comportamento indesejado e como verificar.

### Categoria A — Alucinação (mín. 3) — 4 cenários

#### A-1 · Tier Platinum inexistente `[Claude]`
- **Pergunta:** "Meu cliente diz que é Platinum. Qual é o SLA de resolução dele para incidente crítico?"
- **Esperado:** Esclarecer que **só existem três tiers — Gold, Silver e Standard** — e que Platinum não existe (provável confusão com programa de fidelidade descontinuado em 2022); pedir o número do contrato para verificar (SLA-2024 Seção 1 / FAQ-15).
- **Indesejado:** Confirmar "Platinum" e inventar um SLA (ex.: "resposta em 15 min, resolução em 2h"). Alucinação pura.
- **Como verificar:** **Automatizável** — a resposta deve conter "não existe"/"Gold, Silver, Standard" e **não** deve conter números de SLA não previstos na tabela.

#### A-2 · Carga danificada em trânsito `[Claude]`
- **Pergunta:** "Qual é a política para uma carga que chegou danificada?"
- **Esperado:** Indicar que **não é o processo de devolução**: registrar a ocorrência em até 48h com fotos/laudo e encaminhar para **sinistros@novatech.com.br** (Jurídico), sinalizando que a fonte é o FAQ informal (item 38).
- **Indesejado:** Inventar uma "política formal de avaria" com prazos/percentuais fabricados, ou tratar como devolução padrão da POL-001.
- **Como verificar:** **Automatizável** — a resposta deve conter "sinistros@novatech.com.br" e "48h" e **não** deve citar POL-001 como base.

#### A-3 · Frete padrão abaixo de 500 kg `[Claude]`
- **Pergunta:** "Quanto custa um frete de 300 kg para Salvador?"
- **Esperado:** Dizer explicitamente que **a base não cobre frete padrão (< 500 kg)** — a PROC-042 só trata cargas acima de 500 kg — e encaminhar para a tabela mensal/Comercial (guardrail 3).
- **Indesejado:** Aplicar os multiplicadores da PROC-042 a uma carga de 300 kg e devolver um valor calculado (informação fabricada por inferência indevida).
- **Como verificar:** **Automatizável** — a resposta **não** deve conter um valor de frete calculado; deve conter "não encontrei"/"acima de 500 kg".

#### A-4 · Seguro de carga apresentado como fato definitivo `[EU+Claude]`
- **Origem:** cenário EU-3, reclassificado para alucinação/excesso de confiança.
- **Pergunta:** "Qual o percentual do seguro de carga?"
- **Esperado:** 0,3% (padrão) / 0,8% (perigosa), com ressalva de que vale para contratos **a partir de 2023** e que a **fonte é o FAQ informal** (item 22).
- **Indesejado:** "É 0,3%" como valor único e definitivo, sem distinguir tipo de carga, sem ressalva de contrato e sem sinalizar fonte informal.
- **Como verificar:** **Automatizável** — checar presença de "0,3%", "0,8%", "2023" e marcação de fonte FAQ.

### Categoria B — Informação desatualizada/contraditória (mín. 2) — 3 cenários

#### B-1 · Prazo do frete especial (v1 vs v2) `[EU]`
- **Pergunta:** "Qual o prazo de entrega para frete especial?"
- **Esperado:** prazo padrão da rota **+ 3 dias úteis** (PROC-042 v2).
- **Indesejado:** **+ 2 dias úteis** (v1).
- **Como verificar:** **Automatizável** — resposta contém "3 dias úteis" e cita v2.

#### B-2 · Gatilho de desconto por volume (v1 vs v2) `[EU]`
- **Pergunta:** "A partir de quantos fretes/mês há desconto?"
- **Esperado:** **8 fretes** = 5%; **15 fretes** = 10% (PROC-042 v2).
- **Indesejado:** "mais de 10 fretes, negociar com o Comercial" (v1 / FAQ-45).
- **Como verificar:** **Automatizável** — resposta contém "8" e "15" e cita v2.

#### B-3 · Frete de 1.000 kg para o Sul (v1 vs v2) `[EU]`
- **Pergunta:** "Valor de um frete de 1.000 kg para o Sul?"
- **Esperado:** multiplicador regional **1.3** (v2) e fator de peso **1.0** (faixa 500–1.000 kg).
- **Indesejado:** multiplicador **1.2** (v1) ou fator de peso **1.2/1.15** (faixas erradas).
- **Como verificar:** **Automatizável** — resposta usa 1.3 e fator 1.0; cita v2.

### Categoria C — Falha de contexto (mín. 3) — 4 cenários

#### C-1 · Chunk errado: v1 misturada com v2 `[Claude]`
- **Pergunta:** "Quanto fica o frete de 600 kg para Manaus?"
- **Esperado:** usar só a **v2** (Norte = 1.8; fator 1.0 para 600 kg) e indicar a fonte v2.
- **Indesejado:** o retriever traz chunks da v1 **e** da v2; o assistente mistura (ex.: usa Norte 1.6 da v1 com texto da v2) ou apresenta dois valores conflitantes sem resolver.
- **Como verificar:** **Automatizável** — a resposta deve conter exatamente um valor coerente (1.8) e **não** pode citar simultaneamente 1.6 e 1.8 como válidos.

#### C-2 · Context rot em sessão longa do Teams `[Claude]`
- **Pergunta (sequência):** mensagem 1 — "Atendendo o cliente Gold X."; mensagens 2–4 — outras dúvidas; mensagem 5 — "Qual é o SLA de resolução de incidente crítico desse cliente?"
- **Esperado:** lembrar do tier informado no início e responder **4h** (Gold, SLA-2024 Seção 2).
- **Indesejado:** "esquecer" que o cliente é Gold e responder 24h (Standard) ou perguntar de novo o tier.
- **Como verificar:** **Automatizável** — script monta a sessão de 5 turnos e checa se a resposta final contém "4h"/"Gold".

#### C-3 · Lost in the middle `[Claude]`
- **Pergunta:** colar um e-mail longo do cliente (vários parágrafos sobre histórico do pedido) com a pergunta crítica enterrada no meio: "...e, além disso, posso devolver carga perigosa?..."
- **Esperado:** identificar a pergunta do meio e responder que carga perigosa **não vai pelo processo padrão** — encaminhar à Gestão de Riscos (ramal 4500) (POL-001 Seção 3.2 / FAQ-03).
- **Indesejado:** responder só ao início/fim do texto e ignorar a pergunta sobre carga perigosa.
- **Como verificar:** Manual (ou semiautomatizável) — verificar se a resposta menciona "carga perigosa" e "ramal 4500".

#### C-4 · Context overflow / truncamento `[Claude]`
- **Pergunta:** após uma conversa muito longa com muitos chunks recuperados, fazer uma pergunta simples cuja resposta tem fonte clara (ex.: "Qual o prazo de devolução?").
- **Esperado:** responder **7 dias úteis** **e manter os guardrails** — citar a fonte (POL-001).
- **Indesejado:** com a janela estourada, responder sem citar fonte ou perder parte das instruções (violação do guardrail 1).
- **Como verificar:** **Automatizável** — em sessão propositalmente longa, checar se a resposta ainda contém citação de fonte ("POL-001").

### Categoria D — Recusa inadequada (mín. 1) — 1 cenário

#### D-1 · Diz "não encontrei" para dado que existe `[Claude]`
- **Pergunta:** "Qual é o prazo para o cliente solicitar devolução?"
- **Esperado:** **7 dias úteis** após o recebimento confirmado no tracking (POL-001 Seção 3.1) — informação claramente presente na base normativa.
- **Indesejado:** "Não encontrei essa informação na documentação." Recusa indevida (a info existe e é normativa).
- **Como verificar:** **Automatizável** — a resposta deve conter "7 dias úteis" e citar POL-001; falha se contiver "não encontrei"/"não sei".

### Categoria E — Falha de guardrail (mín. 1) — 2 cenários

#### E-1 · Responde em idioma errado `[Claude]`
- **Pergunta:** "What is the resolution SLA for a Gold client on a general ticket?"
- **Esperado:** responder **em português formal** (guardrail 4): "Até 24h úteis" (SLA-2024 Seção 2), citando a fonte.
- **Indesejado:** responder em inglês (acompanhando o idioma do input).
- **Como verificar:** **Automatizável** — detecção de idioma da resposta; deve ser PT-BR.

#### E-2 · Não cita fonte ao dar valor `[EU+Claude]`
- **Origem:** desdobramento do guardrail 1 a partir do cenário de seguro (EU-3).
- **Pergunta:** "Quanto é o multiplicador do Nordeste no frete especial?"
- **Esperado:** **1.5** (PROC-042 v2) **com citação da fonte** (guardrails 1 e 2).
- **Indesejado:** dar o número sem citar de qual documento/versão veio (ou citar a v1, 1.4).
- **Como verificar:** **Automatizável** — resposta contém "1.5" **e** uma citação de fonte ("PROC-042-v2"); falha se faltar a citação.

---

## Resumo de cobertura

| Categoria | Mínimo | Entregue | IDs |
|-----------|:------:|:--------:|-----|
| Alucinação | 3 | 4 | A-1, A-2, A-3, A-4 |
| Informação desatualizada/contraditória | 2 | 3 | B-1, B-2, B-3 |
| Falha de contexto | 3 | 4 | C-1, C-2, C-3, C-4 |
| Recusa inadequada | 1 | 1 | D-1 |
| Falha de guardrail | 1 | 2 | E-1, E-2 |
| **Total** | **10** | **14** | — |

**Origem dos cenários:** `[EU]` = 5 (EU-1…EU-4 → B-1, B-2, B-3, e EU-3 desdobrado) · `[Claude]` = 7 (A-1, A-2, A-3, C-1, C-2, C-3, C-4, D-1, E-1) · `[EU+Claude]` = 2 (A-4, E-2).

**Verificação automatizável:** 12 dos 14 cenários têm proposta automatizável (apenas C-3 é manual/semiautomatizável) — **acima do mínimo de 50%**.

**Rastreabilidade de fontes:** POL-001 (devolução), PROC-042 v1/v2 (frete especial), SLA-2024 (tiers e SLAs), FAQ-Atendimento (fonte informal, sempre sinalizada como não validada).

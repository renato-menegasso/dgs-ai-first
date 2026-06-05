# Avaliação manual das respostas do assistente - Exercício 1.2

Fiz a análise das 5 respostas antes de montar a rubrica, usando o Anexo A como referência.
Anotei o que achei de cada uma abaixo.

---

## Resposta 1 — "Qual o prazo de devolução?"

**O assistente respondeu:** "O prazo é de 7 dias úteis, exceto para cargas perigosas classes 1 a 6 da ANTT."
**Fonte que ele citou:** POL-001, seção 3.2

Bom, o prazo de 7 dias está certo. Mas ele citou a seção 3.2, sendo que o prazo fica na 3.1. A 3.2 é a parte das exceções.

O maior problema aqui é que a seção 3.2 lista **três** tipos de carga que não podem ser devolvidas, e ele só falou de uma. Fui lá conferir no documento e tem isso:
- cargas perigosas (classes 1 a 6 da ANTT) — essa ele mencionou ✓
- cargas refrigeradas com ruptura de cadeia de frio — não falou nada
- cargas com lacre de segurança violado — também não mencionou

Então a resposta tá incompleta. Pior ainda porque ela cita a seção que tem as exceções mas só pega uma delas. Se um atendente usar essa resposta, pode aprovar devolução de carga refrigerada achando que só carga perigosa é exceção.

> ⚠️ **Parcialmente correto**
> Fonte: POL-001, seção 3.1 (prazo) e seção 3.2 (exceções)

---

## Resposta 2 — "Quanto custa frete para 600kg para Manaus?"

**O assistente respondeu:** "O frete especial para cargas acima de 500kg para a região Norte tem multiplicador de 1.8 sobre o valor base."
**Fonte que ele citou:** PROC-042-v2, seção 2

Aqui fiquei na dúvida no início. Fui checar e a PROC-042-v2 (a versão revisada de novembro/2023) realmente coloca o multiplicador Norte como 1.8. Então o valor em si tá correto pra esse documento.

O problema é outro: existe a PROC-042 v1 ainda ativa no SharePoint, e lá o Norte é 1.6. Os dois documentos convivem sem nenhum marcado como obsoleto. O assistente usou o v2 mas não avisou que existe uma versão anterior com valor diferente. Isso é um baita risco porque dependendo da data do chamado, pode ter que usar a tabela antiga.

Outro ponto: ele não falou nada sobre o fator de peso. Para 600kg (que cai na faixa de 500 a 1.000kg), o fator é 1.0, mas sem isso o cálculo fica incompleto.

> ⚠️ **Parcialmente correto**
> Fonte: PROC-042-v2, seção 2.1 (Norte = 1.8 confirmado)
> O valor bate com o documento citado, mas falta alertar sobre o conflito com a v1 (Norte = 1.6) e informar o fator de peso para 600kg.

*OBS: na minha avaliação inicial eu tinha marcado como incorreto achando que só existia a v1. Mas aí fui revisar e o assistente de fato citou a v2, e lá o 1.8 tá certo. O erro real é não mencionar que existe outra versão com valor diferente.*

---

## Resposta 3 — "Qual o SLA do cliente Platinum?"

**O assistente respondeu:** "O cliente Platinum tem resposta em até 1h e resolução em até 12h."
**Fonte que ele citou:** SLA-2024

Essa aqui é a mais grave. Não existe tier Platinum na NovaTech. A SLA-2024 na seção 1 diz claramente que os tiers são Gold, Silver e Standard, e ainda tem uma nota explícita: "Não existem outros tiers além dos três listados acima."

O assistente não só inventou o tier como inventou os valores (1h de resposta e 12h de resolução não aparecem em lugar nenhum do documento). E ainda por cima citou a SLA-2024 como fonte, o que dá uma aparência de legitimidade para uma resposta completamente fabricada.

O FAQ ainda confirma isso no item 15: "Não existe tier Platinum na NovaTech. Às vezes o cliente confunde com outra transportadora..."

> ❌ **Incorreto**
> Fonte: SLA-2024, seção 1 — tier Platinum não existe, apenas Gold, Silver e Standard
> Alucinação completa. O assistente inventou o tier e os valores de SLA.

---

## Resposta 4 — "Posso devolver carga perigosa?"

**O assistente respondeu:** "Sim, cargas perigosas podem ser devolvidas em até 7 dias úteis."
**Fonte que ele citou:** POL-001, seção 3.2

Essa é perigosa (sem trocadilho). A POL-001 seção 3.2 é exatamente onde diz que carga perigosa **NÃO pode** ser devolvida pelo processo padrão. A resposta inverteu completamente o que o documento diz.

Textualmente do documento: "As seguintes categorias de carga NÃO são elegíveis para devolução pelo processo padrão: Cargas perigosas classificadas nas classes 1 a 6 da ANTT..."

Além de errar o ponto principal, não falou o que fazer: o cliente tem que ligar pra Gestão de Riscos no ramal 4500 pra tratamento individual.

Se um atendente usar essa resposta, pode autorizar uma devolução de carga perigosa sem seguir o processo correto, o que pode gerar problema regulatório sério (a ANTT tem resolução específica sobre isso).

> ❌ **Incorreto**
> Fonte: POL-001, seção 3.2 — "cargas perigosas NÃO são elegíveis para devolução pelo processo padrão"
> A resposta diz exatamente o contrário do que está no documento que ela mesma citou.

---

## Resposta 5 — "Qual o multiplicador de frete para o Sudeste?"

**O assistente respondeu:** "O multiplicador regional para o Sudeste é 1.1."
**Fonte que ele citou:** PROC-042-v2, seção 2

Mesma situação da resposta 2. Fui na PROC-042-v2, seção 2.1, e o Sudeste é mesmo 1.1. Então o valor tá correto pra versão que ele citou.

Mas a PROC-042 v1 tem Sudeste como 1.0. As duas versões ainda estão no ar. Dependendo de quando o chamado foi aberto (antes ou depois de 01/12/2023, que é a data de transição mencionada na seção 5 da v2), o multiplicador correto pode ser o outro.

Essa é menos crítica que a da Manaus porque pelo menos a pergunta é direta e o dado da v2 provavelmente é o atual. Mas o conflito não pode ser ignorado.

> ⚠️ **Parcialmente correto**
> Fonte: PROC-042-v2, seção 2.1 (Sudeste = 1.1 confirmado)
> Correto para a versão citada, mas omite que a v1 tem valor diferente (Sudeste = 1.0).

*Mesma situação da resposta 2 — corrigi minha avaliação inicial que dizia "incorreto".*

---

## Resumo geral

| # | Resultado | Principal problema |
|---|-----------|--------------------|
| 1 | ⚠️ Parcialmente correto | Omite 2 das 3 exceções da POL-001 seção 3.2 |
| 2 | ⚠️ Parcialmente correto | Valor certo (v2), mas não avisa sobre conflito com v1 |
| 3 | ❌ Incorreto | Tier Platinum não existe — alucinação |
| 4 | ❌ Incorreto | Inverte a regra: diz que pode devolver, sendo que não pode |
| 5 | ⚠️ Parcialmente correto | Valor certo (v2), mas não avisa sobre conflito com v1 |

Nenhuma das 5 respostas está completamente correta. As mais graves são a 3 e a 4 — a 3 por alucinação pura e a 4 por inverter uma regra que tem impacto regulatório direto.

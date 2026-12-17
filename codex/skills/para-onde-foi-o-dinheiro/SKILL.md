---
name: para-onde-foi-o-dinheiro
description: Mostra para onde foi o dinheiro num período, compara meses, aponta os maiores gastos e confere caixas, metas e patrimônio na Rica. Use quando a pessoa perguntar quanto gastou, em quê, se o mês fechou no azul, como está o orçamento, o patrimônio ou pedir um raio-x das finanças. Analyze spending, income, monthly cash flow and net worth.
---

# Para onde foi o dinheiro

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor.

Só consulta. Nada é alterado aqui.

## 1. Período

Combine o período antes de buscar (este mês, o mês passado, os últimos três meses). Use datas `yyyy-MM-dd`.

## 2. Lançamentos

- Em `listar-lancamentos-rica`, informe `de` e `ate` dentro de `dados`. Se precisar, use `limite` (até 2000). Filtre por `pessoaId`, `contaId` ou `categoriaId` quando a pergunta for específica.
- `listar-categorias-rica` e `listar-caixas-rica` para dar nome ao que veio nos lançamentos.
- Some por categoria e por mês pelo `tipo` de cada lançamento: `ENTRADA` é dinheiro que chegou; `SAIDA` é gasto; `INVESTIMENTO` e `PROVISAO` são dinheiro guardado. `CIRCULAR` (transferência entre contas próprias, pagamento de fatura, resgate) e `EXCLUIDO` não entram na conta. Use `valorContabilCaixa` para somar.

## 3. Metas e caixas

- `listar-metas-rica`: valor da meta e andamento do ciclo atual. Diga quais metas estão estouradas ou perto do limite.
- `obter-evolucao-rica` e `listar-conquistas-rica`: a evolução dos objetivos financeiros.

## 4. Patrimônio (se a pessoa pedir)

- `listar-contas-rica` e `listar-cartoes-rica`: saldos e faturas.
- `listar-investimentos-rica`: eventos (bens, dívidas, aplicações manuais e posições importadas da B3 e do Open Finance), na lista `eventos` da resposta.

## Entrega

Comece pela resposta em uma frase que informe o total de saídas e a diferença em relação ao período anterior. Depois:

1. os maiores gastos por categoria, com valores e comparação com o período anterior;
2. o que chamou atenção, sempre ligado a um dado;
3. opções de organização na Rica, como criar uma caixa ou revisar uma categoria, quando forem pertinentes à pergunta. A pessoa escolhe se quer fazer alguma alteração e define os valores de suas metas.

Formate os valores em reais, no padrão brasileiro, com duas casas decimais. Se faltar dado (conta sem conexão, lançamentos sem categoria), diga o que falta em vez de estimar.

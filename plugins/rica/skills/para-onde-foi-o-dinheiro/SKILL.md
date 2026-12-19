---
name: para-onde-foi-o-dinheiro
description: Confere lançamentos de um período e identifica mudanças desde a última conferência. Mostra para onde foi o dinheiro num período, compara meses, aponta os maiores gastos e confere caixas, metas e patrimônio na Rica. Use quando a pessoa perguntar quanto gastou, em quê, se o mês fechou no azul, como está o orçamento, o patrimônio ou pedir um raio-x das finanças. Analyze spending, income, monthly cash flow and net worth.
---

# Para onde foi o dinheiro

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor.

Só consulta. A conferência guarda uma referência para comparações, sem alterar lançamentos.

## 1. Período

Combine o período antes de buscar (este mês, o mês passado, os últimos três meses). Use datas `yyyy-MM-dd`.

## 2. Lançamentos

Use `listar-lancamentos-rica` com `de` e `ate`. Envie os parâmetros dentro de `dados`. Filtre por conta, pessoa, projeto, categoria ou `semCategoria` conforme o pedido. Para totais, use `formato=resumo` e, se útil, `agruparPor`. Use o resumo integral uma única vez, mantendo moedas separadas.

Para conferir a cobertura do período, use `modo=conferir` e `formato=resumo`. O servidor processa todos os registros e guarda a referência. Diferencie essa contagem da revisão individual.

Para revisar os itens um a um, use `modo=conferir` e `formato=compacto`, sem escolher um limite. Enquanto `temMais`, chame a mesma ferramenta com os argumentos de `proximaConsulta`, que já incluem a `continuacao`. Se os dados mudarem, descarte as páginas e reinicie. Só declare a leitura integral depois de contar tantos IDs distintos quanto `totalEncontrado`. Se a leitura parar ou faltar algum item, informe quantos foram lidos e quantos faltam. Resolva a paginação internamente, sem pedir ajuda à pessoa ou mostrar nomes técnicos.

Para saber o que mudou, use `modo=novidades` com os mesmos filtros da conferência anterior ou informe `desde` para buscar eventos desde um dia específico. Separe importações, criações, alterações e mudanças de visibilidade. Se faltar uma referência, explique isso. A cobertura se refere ao que a Rica recebeu e pode mostrar. Não garanta que o banco enviou tudo.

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

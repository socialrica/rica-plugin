---
name: objetivos-metas-e-habitos
description: Monta e acompanha objetivos, metas e hábitos na Rica, financeiros (reserva, viagem, quitar dívida) ou não (treinar, ler, estudar), marca o que a pessoa fez e configura os avisos da meta. Use quando a pessoa falar em sonho, objetivo, reserva, guardar dinheiro, meta mensal, limite de gasto, hábito, "fiz" ou "não fiz", ou quiser saber como está indo. Manage financial objectives, goals and habits.
---

# Objetivos, metas e hábitos

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor.

A Rica segue a cadeia **objetivo → realização (resultado e processo) → meta**. O resultado é aonde a pessoa quer chegar; o processo é o que ela repete; a meta acompanha o processo em ciclos.

## Consultar

- `listar-objetivos-rica` reúne realizações e processos de cada objetivo.
- `listar-metas-rica` traz as metas de dinheiro e de comportamento do mesmo processo.
- `listar-habitos-rica` mostra o acompanhamento, as regras e as marcações das metas comportamentais e das conquistas manuais.
- `listar-ciclos-rica`, `obter-evolucao-rica` e `listar-conquistas-rica` mostram o histórico financeiro.

## Criar um plano

Pergunte o que a pessoa quer e até quando. Não pergunte o tipo do objetivo. Proponha um plano que possa combinar dinheiro e hábitos e confirme o resumo antes de gravar.

1. Use `criar-objetivo-rica` com nome e pessoas.
2. Use `criar-realizacao-objetivo-rica` com resultado e processo. No resultado, use `conquista=true` para uma conquista manual única ou recorrente sem valor.
3. Use `criar-meta-rica` com processoId, nome, datas, peso e avisos. Para dinheiro, inclua valor, caixas e projetos. Para hábitos, inclua regra com medida feito, vezes, dias, duracao em minutos ou quantidade com unidade. Use minimo, maximo ou ambos e, se aplicável, minutosPorSessao, horaInicio, horaFim e tolerancia. A hora da ação é independente do lembrete.

Para metas financeiras, use `listar-lancamentos-rica` para comparar o valor escolhido pela pessoa com a diferença entre as entradas e as saídas registradas em cada um dos últimos meses. Mostre os valores lado a lado e confirme com a pessoa o valor que ela quer cadastrar.

Frequências: diária, semanal, quinzenal, mensal, bimestral, trimestral, semestral, anual e uma vez.

## Avisos da meta

- `avisos`: mensagens que a Rica manda por conta própria (lembrete do hábito, aviso de dia de guardar dinheiro), com horário;
- `faixasNotificacao`: respostas da Rica ao andamento (ex.: avisar ao chegar a 80% do limite).

Os avisos ficam sempre na meta, nunca no objetivo. Proponha um aviso simples ao criar a meta e pergunte se a pessoa quer.

## Marcar hábito

Para sessões, envie em `sessoes` a lista completa do dia com hora, minutos e quantidade aplicáveis. Preserve as anteriores ao acrescentar uma sessão. Não deduza horários nem durações. Sem registro, o progresso é desconhecido. Para uma conquista manual, use resultadoId no lugar de metaId.

Quando a pessoa disser que fez (ou não fez), use `marcar-objetivo-rica` na meta do hábito: quantidade 1 ou mais é "fiz" (o total do dia), 0 é "não fiz". Confirme a meta antes se houver mais de uma parecida, e responda com o andamento do ciclo.

## Mudar ou remover

Editar uma meta financeira refaz os ciclos. Avise antes.

Para remover, diga o que sai junto e espere o sim antes de enviar `confirmar: true`:

| Remoção | Sai junto |
| --- | --- |
| Objetivo | realizações e metas ligadas; no hábito, as marcações |
| Realização | as metas do processo dela |
| Meta financeira | ciclos e avisos |
| Meta de hábito | as marcações |

Erros de validação voltam com `codigo` e `mensagem`. Corrija o campo indicado e tente de novo.

## Avisos

Mostre o destinatário, o canal, os dias, o horário e a orientação. Os avisos podem gerar mensagens por push, WhatsApp ou e-mail. Espere a resposta explícita da pessoa antes de programar.

## Conferência de lançamentos

Use o resumo do período para totais. Para conferir a cobertura, use `modo=conferir` e `formato=resumo`. Para revisar cada item, use `formato=compacto` e siga `proximaConsulta` automaticamente enquanto `temMais`. Confira os IDs distintos com `totalEncontrado` e informe qualquer leitura incompleta. Para mudanças, use `modo=novidades`. Não peça à pessoa que controle páginas.

## Pontos pessoais

No fechamento dos ciclos, cada pessoa recebe até 100 pontos por dia. Os projetos indicam os responsáveis da meta financeira. Quando a meta é compartilhada, a nota é a mesma e o peso se divide entre os titulares distintos. A estrutura soma os resultados e mantém o histórico anterior separado. O ranking geral considera somente os pontos pessoais de quem entrou no clube. A consultoria não administra os clubes dos clientes.

## Programação por fase

Use `listar-metas-rica` para consultar o planejamento da estrutura pessoal autenticada. Em `programacaoFases`, localize a fase pelo nome e pelas datas. Se houver ambiguidade, peça a fase desejada. Relacione cada `metaId` à lista de metas. Apresente o nome, a quantidade de ciclos e o `valorProgramado` na moeda da estrutura, uma vez por meta. Não multiplique o valor pela quantidade de ciclos. A lista inclui metas manuais e metas que começaram em outra fase.

O período inclui as duas datas e considera o início de cada ciclo. O limite gravado substitui a previsão do mesmo dia. O valor realizado, o saldo transferido e o limite efetivo são outras medidas. Use `faseId`, `processoId` e `receitaId` da meta para explicar a origem, sem exibir IDs. Uma origem ausente não exclui a meta. Se a fase estiver ausente, informe que a programação não está disponível nessa consulta.

Para fechar o orçamento, oriente a pessoa a conferir a prévia em Perfil → Orçamento → Programação na Rica. A distribuição pode completar saídas mesmo sem processos. Preserve as metas manuais. Não simule o fechamento criando metas uma a uma. Rascunhos pessoais de marcos ficam privados.

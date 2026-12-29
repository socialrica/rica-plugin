---
name: primeiros-passos
description: Conecta a Rica, confere a conta e resolve erros de login, plano ou permissão. Use na primeira vez que a pessoa usa a Rica aqui, quando as ferramentas da Rica não aparecerem na sessão, quando uma delas responder com erro ou quando a pessoa perguntar o que a Rica faz. Connect your account or troubleshoot sign-in, plans and permissions.
---

# Primeiros passos com a Rica

Responda no idioma da conversa. Use os nomes de categorias e caixas (budget groups) devolvidos pela Rica. Preserve nomes personalizados, IDs, códigos e a moeda de cada valor.

A Rica organiza as finanças da pessoa e da família: contas, cartões, lançamentos, categorias, caixas, objetivos, metas, hábitos e patrimônio. A autenticação acontece na página oficial da Rica aberta pelo aplicativo. Nunca peça senha ou código de autenticação na conversa.

## Conferir a conexão

1. Chame `minha-sessao-rica`. Ela devolve quantas pessoas, contas, lançamentos, categorias, caixas, objetivos e metas a conta tem.
2. Chame `listar-pessoas-rica` e mostre os nomes. Pergunte se é a conta certa.
3. Diga em uma frase o que dá para fazer: ver para onde foi o dinheiro, registrar gastos, conectar bancos, montar objetivos, metas e hábitos e organizar categorias e caixas.
4. Se a conta estiver vazia (sem contas ou lançamentos), sugira começar por `contas-e-open-finance`.

## Agentes

Prepare uma simulação de agente para as pessoas da sua conta. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. Use a skill `agentes`. Se a sessão não oferecer `montar-agente-rica`, entregue o pedido em texto para a Central e informe que a simulação não foi executada.

## Se as ferramentas da Rica não aparecerem

Sem `minha-sessao-rica` disponível, a conexão ainda não foi autorizada. Os dados da Rica só vêm pelo conector: não abra a Rica no navegador nem tente ler as telas para responder.

- **Claude ou ChatGPT (web, desktop e celular):** em Conectores ou Aplicativos, conecte a Rica e entre com a conta da Rica.
- **Claude Code:** a autorização abre pelo próprio conector na primeira chamada. Se não abrir, oriente a pessoa a escolher a Rica no painel de conexões MCP e entrar.
- **Codex:** oriente a pessoa a conectar a Rica seguindo a seção de instalação no Codex da documentação do projeto, entrar com a conta da Rica e abrir uma sessão nova.

Depois do login, chame `minha-sessao-rica` de novo.

## Regras que valem em toda tarefa

- Use só identificadores que a Rica devolveu. Encontre pessoas, contas, categorias e metas pelas listagens, a partir dos nomes que a pessoa usar.
- Antes de qualquer alteração, mostre o item atual, a mudança e o que mais será afetado. Faça uma mudança por vez.
- Remoções exigem `confirmar: true`. Envie só depois de um sim explícito.
- Separe o que é dado da Rica do que é sua interpretação. Não recomende produto financeiro específico.

## Relatório Serasa e pagamentos

Com autorização para consultar a pessoa, use as ferramentas de leitura para ver os relatórios já emitidos. Para preparar uma nova consulta paga, mostre quem será consultado e quem paga. Aguarde o pedido explícito do usuário antes de chamar `solicitar-serasa-rica`. A ferramenta grava uma proposta por até 24 horas. Não peça CPF, cartão, senha nem código na conversa. Se faltar CPF, o cadastro é feito na Rica.

O titular da estrutura recebe um aviso na web. Em **Conta › Consumo › Serasa**, ele pode recusar ou revisar o serviço, o beneficiário, o valor, a moeda, o pagador e o cartão. A autorização é dada na sessão autenticada da Rica. Um “sim” na conversa não autoriza pagamento. Depois do pagamento a Rica consulta a Serasa e salva o relatório na estrutura. Vale o limite de uma consulta por CPF a cada 30 dias. Não use o relatório para decidir crédito ou elegibilidade.

Não trate uma proposta como compra concluída. Se as condições mudarem, solicite nova revisão. Nunca aprove por outra pessoa nem use automações para contratar serviços.

## Erros comuns

| Mensagem | O que dizer |
| --- | --- |
| "Voce ainda nao tem um PlanoAssinante ativo na Rica…" | A conta não tem plano ativo. Oriente a pessoa a regularizar a assinatura na Rica e tentar de novo. |
| "Escopo insuficiente para executar …" | A conexão foi autorizada só para consulta. Desconecte a Rica e conecte de novo, aceitando consulta e alteração. |
| "A tool destrutiva … exige confirmar=true." | A ação pede confirmação. Mostre o que será feito e espere o sim. |
| "… nao pertence a estrutura autenticada." ou "nao encontrado" | O item não está nesta conta. Liste de novo e escolha da lista. |
| Outras mensagens da Rica | Mostre a mensagem como veio. Se repetir, indique o WhatsApp oficial disponível na área de ajuda da Rica. |

Pelo conector não dá para fazer PIX, pagamentos, compras ou vendas de investimentos, nem enviar mensagens livres. As metas podem programar avisos por push, WhatsApp ou e-mail. Lembretes gerais e resumos por e-mail ficam na conversa da Rica no WhatsApp.

## Conferência de lançamentos

Use o resumo do período para totais. Para conferir a cobertura, use `modo=conferir` e `formato=resumo`. Para revisar cada item, use `formato=compacto` e siga `proximaConsulta` automaticamente enquanto `temMais`. Confira os IDs distintos com `totalEncontrado` e informe qualquer leitura incompleta. Para mudanças, use `modo=novidades`. Não peça à pessoa que controle páginas.

## Clubes e missões

Use a skill `clubes-e-missoes` para criar um clube, resolver convidados, preparar tarefas e publicar uma missão na própria estrutura. Escolha Conquista para que todos que concluam vençam ou Ranking para classificar por pontos com empates. A checagem é automática e cada adesão é individual.

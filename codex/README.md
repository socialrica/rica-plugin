# Rica

O plugin Rica é mantido pela Social Rica para adultos que organizam as próprias finanças e as da família. Consulte para onde foi o dinheiro, registre e corrija gastos, conecte bancos pelo Open Finance e acompanhe objetivos, metas e hábitos na sua conta.

As análises do plugin Rica têm finalidade informativa e não constituem aconselhamento financeiro profissional.

É preciso ter uma conta da Rica com plano ativo. Cada pessoa entra com a própria conta e vê só os próprios dados.

## Conferir lançamentos

> Confira todos os meus lançamentos de setembro a dezembro.

A Rica calcula os totais do período e orienta o assistente a buscar os detalhes restantes automaticamente. Se a leitura parar, o assistente deve informar o que ficou pendente. Depois, peça “O que mudou desde a última conferência desse período?”. A comparação usa os mesmos filtros no mesmo aplicativo por até 90 dias.

## O que vem no plugin

- **Conector Rica** com as consultas e alterações da sua conta.
- **Skills** com os roteiros mais comuns:
  - `agentes` — Prepare uma simulação de agente para as pessoas da sua conta.
  - `primeiros-passos`: conectar, conferir a conta e resolver erros;
  - `para-onde-foi-o-dinheiro`: gastos por categoria e por mês, metas e patrimônio;
  - `registrar-lancamentos`: registrar, corrigir e remover lançamentos, parcelados e recorrentes;
  - `objetivos-metas-e-habitos`: objetivos, metas, hábitos, marcações e avisos;
  - `categorias-e-caixas`: categorias, conceitos e caixas do orçamento;
  - `contas-e-open-finance`: pessoas, contas, cartões, eventos (investimentos, bens e dívidas) e as conexões com bancos e B3.

## Como o acesso funciona

Selecione Rica nas conexões do aplicativo e entre na página de autenticação da Rica por OAuth com PKCE. A senha permanece com a Rica. A permissão de consulta permite ler os dados autorizados. A de alteração permite gravar mudanças e preparar pedidos.

Para cortar o acesso, remova ou desconecte a Rica no aplicativo.

## O que o plugin envia e recebe

O pacote contém instruções em texto e um conector remoto operado pela Social Rica Ltda. As ferramentas enviam ao conector os dados necessários para cada consulta ou alteração autorizada. As respostas podem trazer nomes de pessoas do planejamento, contas, lançamentos, saldos e metas para a conversa. Senhas, tokens bancários e dados do cartão ficam fora dessas respostas. O aplicativo de IA aplica suas próprias regras à conversa.

O consentimento de Open Finance é dado no próprio banco. A Rica usa os dados de cadastro para iniciar a autorização na B3. O conector não faz PIX nem compra ou vende investimentos.

## Alterações e mensagens

O conector pode criar, editar e excluir registros do planejamento, como lançamentos, contas, cartões, projetos, investimentos, objetivos, metas, categorias e caixas. A criação de lançamentos pode acionar agentes configurados. Metas podem programar avisos por push, WhatsApp ou e-mail. É possível alterar a Tag Rica e iniciar autorizações de Open Finance e B3.

As chamadas de gravação têm efeito imediato. Mostre o item e as consequências e aguarde o sim explícito da pessoa antes de chamar. Só envie `confirmar=true` depois dessa resposta. A confirmação dessas mudanças ocorre na conversa. O servidor não verifica uma aprovação separada para as exclusões pessoais.

## Relatório Serasa e pagamentos

Com autorização para consultar a pessoa, use as ferramentas de leitura para ver os relatórios já emitidos. Para preparar uma nova consulta paga, mostre quem será consultado e quem paga. Aguarde o pedido explícito do usuário antes de chamar `solicitar-serasa-rica`. A ferramenta grava uma proposta por até 24 horas. Não peça CPF, cartão, senha nem código na conversa. Se faltar CPF, o cadastro é feito na Rica.

O titular da estrutura recebe um aviso na web. Em **Conta › Consumo › Serasa**, ele pode recusar ou revisar o serviço, o beneficiário, o valor, a moeda, o pagador e o cartão. A autorização é dada na sessão autenticada da Rica. Um “sim” na conversa não autoriza pagamento. Depois do pagamento a Rica consulta a Serasa e salva o relatório na estrutura. Vale o limite de uma consulta por CPF a cada 30 dias. Não use o relatório para decidir crédito ou elegibilidade.

Não trate uma proposta como compra concluída. Se as condições mudarem, solicite nova revisão. Nunca aprove por outra pessoa nem use automações para contratar serviços.

## Agentes

Prepare uma simulação de agente para as pessoas da sua conta. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. Se a ferramenta estiver indisponível, peça o texto para levar à Central.

## Experimente na conversa

- Simule para mim um agente que pergunte pelo WhatsApp o que comprei quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.
- Quanto gastei com restaurantes nos últimos três meses?
- Como estão meus objetivos e metas neste mês?
- Quero registrar uma despesa de farmácia. Mostre os dados antes de gravar.

## Licença

Os arquivos deste plugin são distribuídos sob a licença MIT. O serviço Rica e a marca Rica não estão cobertos por ela.

## Clubes e missões

Use a skill `clubes-e-missoes` para criar um clube, resolver convidados, preparar tarefas e publicar uma missão em um clube da própria pessoa. Escolha Conquista para que todos que concluam vençam ou Ranking para classificar por pontos com empates. A checagem é automática e cada adesão é individual.

## Programação por fase

Use `listar-metas-rica` para consultar o planejamento da estrutura pessoal autenticada. Em `programacaoFases`, localize a fase pelo nome e pelas datas. Se houver ambiguidade, peça a fase desejada. Relacione cada `metaId` à lista de metas. Apresente o nome, a quantidade de ciclos e o `valorProgramado` na moeda da estrutura, uma vez por meta. Não multiplique o valor pela quantidade de ciclos. A lista inclui metas manuais e metas que começaram em outra fase.

O período inclui as duas datas e considera o início de cada ciclo. O limite gravado substitui a previsão do mesmo dia. O valor realizado, o saldo transferido e o limite efetivo são outras medidas. Use `faseId`, `processoId` e `receitaId` da meta para explicar a origem, sem exibir IDs. Uma origem ausente não exclui a meta. Se a fase estiver ausente, informe que a programação não está disponível nessa consulta.

Para fechar o orçamento, oriente a pessoa a conferir a prévia em Perfil → Orçamento → Programação na Rica. A distribuição pode completar saídas mesmo sem processos. Preserve as metas manuais. Não simule o fechamento criando metas uma a uma. Rascunhos pessoais de marcos ficam privados.

# Rica

O plugin Rica é mantido pela Social Rica para adultos que organizam as próprias finanças e as da família. Consulte para onde foi o dinheiro, registre e corrija gastos, conecte bancos pelo Open Finance e acompanhe objetivos, metas e hábitos na sua conta.

As análises do plugin Rica têm finalidade informativa e não constituem aconselhamento financeiro profissional.

É preciso ter uma conta da Rica com plano ativo. Cada pessoa entra com a própria conta e vê só os próprios dados.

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

Selecione Rica nas conexões do aplicativo e entre na página de autenticação da Rica por OAuth com PKCE. A senha permanece com a Rica. A permissão de consulta permite ler dados da conta. A de alteração permite gravar mudanças depois que a pessoa confere os dados e confirma.

Para cortar o acesso, remova ou desconecte a Rica no aplicativo.

## O que o plugin envia e recebe

O pacote contém instruções em texto e um conector remoto operado pela Social Rica Ltda. As ferramentas enviam ao conector os dados necessários para cada consulta ou alteração autorizada. As respostas podem trazer nomes de pessoas do planejamento, contas, lançamentos, saldos e metas para a conversa. Senhas, tokens bancários e dados do cartão ficam fora dessas respostas. O aplicativo de IA aplica suas próprias regras à conversa.

O consentimento de Open Finance é dado no próprio banco. A Rica usa os dados de cadastro para iniciar a autorização na B3. O conector não faz PIX nem compra ou vende investimentos. O relatório Serasa é um serviço pago. A Rica usa o CPF já cadastrado e só solicita o relatório e cobra o cartão salvo depois de mostrar a prévia e receber confirmação explícita.

## Agentes

Prepare uma simulação de agente para as pessoas da sua conta. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. Se a ferramenta estiver indisponível, peça o texto para levar à Central.

## Experimente na conversa

- Simule para mim um agente que pergunte pelo WhatsApp o que comprei quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.
- Quanto gastei com restaurantes nos últimos três meses?
- Como estão meus objetivos e metas neste mês?
- Quero registrar uma despesa de farmácia. Mostre os dados antes de gravar.

## Licença

Os arquivos deste plugin são distribuídos sob a licença MIT. O serviço Rica e a marca Rica não estão cobertos por ela.

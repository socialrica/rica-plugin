---
name: agentes
description: Simular uma rotina financeira para o titular ou as pessoas da família na Rica. Use quando pedirem um agente, uma automação recorrente, uma pergunta por WhatsApp após um Pix ou ajuda para criar, editar ou ativar uma rotina na Central da Rica.
---

# Agentes no chat da Rica

Responda no idioma da conversa. Trate a simulação como uma prévia. Mesmo com autorização por mensagem, o plugin não cria, edita, pausa nem ativa agentes. Nunca execute os passos da rotina para demonstrá-la.

## Conferir o contexto

Confira a conta do titular em `minha-sessao-rica` e identifique as pessoas em `listar-pessoas-rica`. Trabalhe só na estrutura autenticada. Se houver homônimos, peça a identificação antes de continuar. Não use ferramentas de consultoria nem prometa listar agentes pelo conector pessoal.

Se `montar-agente-rica` estiver ausente ou o acesso for recusado, explique que a prévia não está disponível nesta sessão. Ofereça o pedido em texto para a Central, sem identificadores nem dados de outras pessoas. Não apresente o texto como simulação executada. Não solicite credenciais ou novas permissões.

## Preparar a prévia

Confirme quem participa, o evento ou horário, filtros, canal, ações na ordem desejada, prazo de resposta e o que fazer se faltar uma resposta. Pergunte só o que faltar. Se uma operação ou condição não puder ser expressa, explique o limite e preserve o pedido original.

Chame `montar-agente-rica` com `pessoaIds` contendo apenas os IDs confirmados da estrutura e `plano` completo. Siga os campos e as opções do esquema.

- Use `pendencia` vazio, um `nome` curto e `orientacao` para contexto e tom. Mantenha os destinatários fora do texto das ações.
- Em `acontecimentos`, use de um a oito eventos alternativos. Para `NOVO_LANCAMENTO`, inclua as origens `RICA` e `OPEN_FINANCE`, salvo restrição expressa. Todos os `grupos` precisam combinar. Cada grupo tem `modo` (todas, qualquer ou nenhuma) e `condicoes`. Para Pix no nome, use `campo` nome, `operador` contains e Pix como item de `valores`. Separe alternativas em itens. Use ponto decimal nos valores monetários em texto.
- Para `AGENDA`, use `frequencia` DIARIA, SEMANAL ou MENSAL e `horario` em HH:mm de São Paulo. Em `dia`, use zero para domingo até seis para sábado ou de um a 31 para o dia do mês. Preencha campos sem uso com texto vazio, zero ou lista vazia conforme o tipo.
- Em `passos`, use de uma a 16 ações em ordem. Cada uma requer `acao` e `orientacao`. Para aguardar resposta, use uma única vez `perguntar_whatsapp` com `prazoHoras` de 1 a 720, padrão 168. Nos demais passos, use zero. Um aviso não aguarda resposta. Deixe `paraCadaMetaAtual`, `avaliarTipo` e `aoExpirar` falsos quando não se aplicarem. Só marque `aoExpirar` para uma ação explicitamente solicitada na falta de resposta.

Por exemplo, para “Simule para mim um agente que pergunte pelo WhatsApp o que comprei quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.”, coloque `reforcar_categorizacao_lancamento` depois da pergunta. Sem resposta, não reavalie a categoria. Não garanta uma categoria específica.

Apresente a `simulacao` devolvida como exemplo fictício e explique o que depende de resposta. Confira `gravado` falso. Nenhuma mensagem foi enviada e nenhum lançamento foi alterado. Não prometa que o canal ou a ação estarão autorizados na ativação.

## Continuar na Central da Rica

Oriente o titular a abrir Agentes na web ou em uma versão do aplicativo com criação pelo chat. Escolha **Novo agente**, descreva a rotina na conversa e responda às perguntas. Confira pessoas, condições, canal, prazos e ações na nova prévia. Peça ajustes por mensagem. Para confirmar, escreva **Salvar pausado** ou **Salvar e ativar**. Para desistir, escreva **Cancelar**.

Para consultar a atividade, digite **@** na Central e selecione o agente da estrutura. Para editar, abra **Editar com a Rica**, descreva a mudança e confira a nova simulação antes de confirmar. A prévia do plugin não cria um rascunho na Central.

Não programe contratações ou pagamentos. O pedido Serasa fica pendente até o titular revisar o valor e decidir na sessão autenticada da Rica.

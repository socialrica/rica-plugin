# Rica para Claude, ChatGPT e Codex

Este repositório traz o plugin **Rica**, para quem usa a [Rica](https://rica.com.br) para organizar as próprias finanças e as da família. O mesmo plugin funciona no Claude Code, no Codex, no Claude e no ChatGPT: o conector e as skills são os mesmos, e só os manifestos mudam.

O [README do pacote](plugins/rica) descreve o acesso aos dados e traz exemplos para usar na conversa.

Planejadores financeiros têm um plugin próprio, a [Rica Pro](https://github.com/socialrica/rica-pro-plugin).

## Conferir lançamentos

> Confira todos os meus lançamentos de setembro a dezembro.

A Rica calcula os totais do período e orienta o assistente a buscar os detalhes restantes automaticamente. Se a leitura parar, o assistente deve informar o que ficou pendente. Depois, peça “O que mudou desde a última conferência desse período?”. A comparação usa os mesmos filtros no mesmo aplicativo por até 90 dias.

## Antes de conectar

Consulte gastos, conecte bancos e simule agentes. Crie, edite e remova registros do planejamento. As chamadas de alteração gravam na hora. Metas podem programar mensagens. O pedido Serasa fica pendente. Só o titular pode autorizar o valor na sessão autenticada da Rica. Consulte os [efeitos e as instruções de autorização](plugins/rica/README.md).

## Agentes

Prepare uma simulação de agente para as pessoas da sua conta. A prévia, quando disponível, não envia mensagens nem altera dados. Para criar, editar ou ativar o agente, confirme o plano na Central da Rica. [Confira o passo a passo](https://base.rica.com.br/agentes/).

> Simule para mim um agente que pergunte pelo WhatsApp o que comprei quando aparecer Pix no nome do lançamento e reavalie a categoria com a resposta.

## Instalar no Claude Code

```text
/plugin marketplace add https://github.com/socialrica/rica-plugin.git
```

Depois, num segundo comando:

```text
/plugin install rica@socialrica
```

Na primeira consulta, o Claude Code abre o login da Rica no navegador.

## Instalar no Codex

```bash
codex plugin marketplace add https://github.com/socialrica/rica-plugin.git
```

Depois, instale o plugin e entre com a sua conta da Rica:

```bash
codex plugin add rica@socialrica
```

```bash
codex mcp login rica
```

O segundo comando abre o login da Rica no navegador. Feito o login, abra uma sessão nova do Codex.

## Conector e documentação

O conector personalizado usa o [servidor MCP da Rica](https://mcp.rica.com.br/mcp). A página de login da Rica é aberta pelo aplicativo na autorização.

- [Documentação do conector](https://base.rica.com.br/plataforma/mcp)
- [Suporte da Rica](https://base.rica.com.br/ajuda)
- [Política de privacidade](https://socialrica.com.br/politicadeprivacidade)
- [Termos de uso](https://socialrica.com.br/termosdeuso)

## Estrutura

| Arquivo | Para quê |
| --- | --- |
| `plugins/rica/skills/` | Skills compartilhadas pelas duas plataformas |
| `plugins/rica/.claude-plugin/plugin.json` e `.mcp.json` | Manifesto e conector do Claude |
| `codex/.codex-plugin/plugin.json` | Manifesto do Codex. O espelho recebe o MCP e as skills via `scripts/preparar-codex.sh` |
| `openai/plugin.json` e `openai/mcp.json` | Manifesto portátil da OpenAI, usado só no ZIP do diretório do ChatGPT |
| `.claude-plugin/marketplace.json` | Marketplace do Claude Code |
| `.agents/plugins/marketplace.json` | Marketplace do Codex |
| `scripts/validar.sh` | Confere os manifestos e as skills |
| `scripts/empacotar-openai.sh` | Gera o ZIP para o painel de plugins da OpenAI |

## Licença

MIT. O serviço Rica e a marca Rica não estão cobertos por ela.

## Clubes e missões

Use a skill `clubes-e-missoes` para criar um clube, resolver convidados, preparar tarefas e publicar uma missão em um clube da própria pessoa. Escolha Conquista para que todos que concluam vençam ou Ranking para classificar por pontos com empates. A checagem é automática e cada adesão é individual.

## Programação por fase

Use `listar-metas-rica` para consultar o planejamento da estrutura pessoal autenticada. Em `programacaoFases`, localize a fase pelo nome e pelas datas. Se houver ambiguidade, peça a fase desejada. Relacione cada `metaId` à lista de metas. Apresente o nome, a quantidade de ciclos e o `valorProgramado` na moeda da estrutura, uma vez por meta. Não multiplique o valor pela quantidade de ciclos. A lista inclui metas manuais e metas que começaram em outra fase.

O período inclui as duas datas e considera o início de cada ciclo. O limite gravado substitui a previsão do mesmo dia. O valor realizado, o saldo transferido e o limite efetivo são outras medidas. Use `faseId`, `processoId` e `receitaId` da meta para explicar a origem, sem exibir IDs. Uma origem ausente não exclui a meta. Se a fase estiver ausente, informe que a programação não está disponível nessa consulta.

Para fechar o orçamento, oriente a pessoa a conferir a prévia em Perfil → Orçamento → Programação na Rica. A distribuição pode completar saídas mesmo sem processos. Preserve as metas manuais. Não simule o fechamento criando metas uma a uma. Rascunhos pessoais de marcos ficam privados.

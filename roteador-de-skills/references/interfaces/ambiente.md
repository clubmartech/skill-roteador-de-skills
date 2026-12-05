# Ambiente, ferramentas e configuração

Identifique o produto e a superfície antes de escolher caminho, comando ou ferramenta. Mesmo objetivo não significa mesma configuração.

| Alvo | Direção |
| --- | --- |
| Codex | Documentação oficial e recursos nativos disponíveis; skill `openai-docs` |
| Cursor | Skills locais de criação e configuração do Cursor; caminhos `.cursor/` |
| Claude | Documentação e recursos do Claude; não copiar esquemas do Codex ou Cursor |
| Projeto com camada de IA própria | Fontes da camada de IA na pasta declarada em `operacao.skills_fonte`; instalação nos runtimes pelo instalador do projeto (ver `skills-e-agentes`) |
| API ou conector | Ficha da integração no registro do projeto e ferramentas realmente expostas |

Ferramentas citadas por uma skill podem não existir no ambiente atual. Descubra a capacidade antes de montar o fluxo; não afirme que um agendamento ou integração foi criado apenas porque escreveu sua configuração.

Automações usam o recurso próprio do assistente quando disponível e adequado. Rotinas que dependem permanentemente de arquivos locais usam o agendador do sistema (launchd no macOS, cron ou systemd no Linux, Agendador de Tarefas no Windows). Não use agendamento em nuvem supondo acesso ao disco local. Ferramentas de agendamento (`create_scheduled_task` e similares) pertencem ao ambiente que as fornece; não são nomes universais.

A geração de imagem usa o fluxo autorizado pelo usuário (ferramenta local ou serviço contratado). Configuração de contas e autenticação não pertence ao prompt visual. APIs e segredos seguem o gerenciador de segredos do projeto (`operacao.gerenciador_segredos`) e as regras do ambiente, sem inserir credenciais em skills, catálogos ou relatórios.

## Fontes e instalação

Num projeto com camada de IA própria, mantenha **uma fonte editável** (skills próprias, adaptações de skills de terceiros, agentes) e **runtimes gerados** por instalador; plugins gerenciados não se editam no cache. Contratos entre skills, quando existirem, são gerados a partir de um manifesto. Em pasta sem Git, uma ponte relativa de descoberta pode tornar o conjunto visível sem instalar o contexto do projeto no perfil global. O padrão completo (fonte única, instalador, verificador, catálogo) está em `skills-e-agentes`.

Confira a documentação oficial atual do assistente sobre descoberta local de skills, symlinks e metadados: ela muda. Disponibilidade efetiva deve ser conferida no próximo carregamento do ambiente.

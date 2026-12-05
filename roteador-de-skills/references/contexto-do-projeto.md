# Contexto do projeto — roteamento

O roteador é método puro na maior parte: não depende de dados do negócio. Lê poucos campos do
`CONTEXTO-DO-PROJETO.md` (raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`) para saber **onde estão as fontes antes
do método** e quais regras vencem. Nunca invente valores: se faltar, pergunte só o que o pedido exige.

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `operacao.regras_do_projeto` | guardrails do projeto; **vencem qualquer skill** | `REGRAS.md`, `AGENTS.md` | não; sem ele, aplique só os guard-rails das skills |
| `marca.config_visual` | onde está o valor exato de cor, fonte e logo (`marca.json`) | `marca.json` | não; sem ele, paleta neutra e aviso |
| `operacao.repositorio_ativos` | onde ficam mídia, logos, sons (`ATIVOS_DIR`) | `ativos/` | não |
| `canais.ativos` | canais em uso, para escolher a skill de produção do canal | blog, e-mail, Instagram, LinkedIn | não; pergunte o canal quando o pedido não disser |
| `operacao.catalogo_de_skills` | catálogo/inventário de skills do projeto, se existir | `CATALOGO.md` | não |

## Fontes antes do método

| Assunto | Fonte canônica (a preencher no seu projeto) |
| --- | --- |
| Negócio e oferta | `CONTEXTO-DO-PROJETO.md` (`marca.*`, `oferta.*`, `publico.*`) e a ficha do produto, se houver |
| Marca e linguagem | `marca.tom_de_voz`, `marca.palavras_evitar` e o brand book, se houver |
| Voz de quem assina | a ficha de voz documentada de quem assina (nunca inventada) |
| Valores visuais e formatos | `marca.json` (`marca.config_visual`) e a tabela de formatos do projeto |
| Como colaborar com o interlocutor | componente `interfaces/interlocutor.md`; preferência pessoal permanece na memória pessoal do usuário |
| Aprendizados | componente `interfaces/aprendizado.md`; separar pessoa, negócio, método e tarefa |

## Como as camadas cooperam

Pedido claro entra na skill específica. Peça de canal usa a skill de produção do canal (se o projeto tiver uma); método técnico usa a skill da suíte; a complementar fornece profundidade. A skill de formato cuida do recipiente (arquivo, slide, planilha), preservando conteúdo, voz e fontes.

O orçamento de leitura é progressivo: abra o mínimo suficiente, acrescente referências quando o pedido exigir. Não abandone parte da tarefa porque ela precisa de uma terceira referência. Decisões e autorização seguem a passagem entre skills.

## Descoberta e geração

Se o projeto replica skills por instalador para vários assistentes, a existência de um arquivo não prova que ele já entrou na sessão atual: recarregue o ambiente e confira a lista de skills disponíveis antes de afirmar que uma skill "existe". Ver `skills-e-agentes`.

## Comportamento sem os campos

- Sem regras do projeto: aplique os guard-rails de cada skill e peça confirmação para ações com efeito externo.
- Sem `marca.json`: não cite valor visual de memória; use a paleta neutra e avise.
- Sem catálogo: use [`mapa-da-suite.md`](mapa-da-suite.md) e a lista de skills do ambiente.

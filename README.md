# roteador-de-skills

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Camada de IA**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Roteador mestre da suíte: dado um tema, disciplina ou pedido amplo, diz qual skill da suíte usar, qual referência abrir, qual skill complementar dá profundidade, em que ordem e qual fonte consultar. Resolve conflito quando várias disparam (regra do verbo, própria × externa × regra, desempate SEO/GEO), impõe orçamento de leitura, aponta lacunas e diz o que fazer quando uma skill não está instalada.

**Quando usar.** Use para "por onde eu começo", "que skill uso para", "quais skills existem", "tem skill para X?", "monta um plano para", "duas skills fazem a mesma coisa", "revisa a cobertura".

**Quando não usar.** NÃO use quando o pedido já cai claramente numa skill específica — vá direto nela.

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Abra o agente na raiz do projeto, com as skills instaladas.
2. Descreva o resultado que quer, sem escolher a skill: o roteador dispara por pedido amplo ou por 'por onde começo'.
3. Siga a cadeia indicada, na ordem, e confira se alguma skill citada não está instalada antes de começar.

## Exemplo

**Pedido ao agente:**

> Vou lançar um curso online de panificação em Lisboa no mês que vem. Por onde começo e que skills uso, em que ordem?

**O que você recebe:**

Cadeia de trabalho em cinco etapas: posicionamento da oferta, plano de lançamento, funil e origens de tráfego, copy da página e dos e-mails, medição com UTM. Para cada etapa, a skill indicada, o que entra e o que sai; duas skills que disputam a etapa de copy desempatadas pelo verbo do pedido; aviso de que a skill de vídeo não está instalada e o que fazer sem ela.

## O que vem no repositório

```
SKILL.md
references/
  carrosseis-especializacoes.md
  contexto-do-projeto.md
  desempate.md
  desempate.tsv
  interface.md
  interfaces/
  mapa-da-suite.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.catalogo_de_skills` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

| Variável | Obrigatória | Segredo | Para que serve | Como preencher |
| --- | --- | --- | --- | --- |
| `CONTEXTO_PROJETO` | não | não | Caminho do arquivo de contexto do projeto. | padrão: raiz do projeto Ex.: `./CONTEXTO-DO-PROJETO.md`. |

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-roteador-de-skills
cd skill-roteador-de-skills
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Em terminal interativo, o `instalar.sh` pergunta cada variável do `.env.example` e grava em
`~/.config/skills/skills.env` (permissão 600); as chaves de API que os scripts sabem ler do Keychain do macOS
podem ir para lá. Para carregar as variáveis em todo terminal:

```bash
echo '[ -f "$HOME/.config/skills/skills.env" ] && source "$HOME/.config/skills/skills.env"' >> ~/.zshrc
```

Prefere à mão? `cp .env.example .env`, preencha e rode `set -a; source .env; set +a` antes dos scripts.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `roteador-de-skills` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`acervo-de-midia`](https://github.com/clubmartech/skill-acervo-de-midia)
- [`acervo-do-curso`](https://github.com/clubmartech/skill-acervo-do-curso)
- [`animacao-lottie`](https://github.com/clubmartech/skill-animacao-lottie)
- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`automacoes-integracoes`](https://github.com/clubmartech/skill-automacoes-integracoes)
- [`carrossel`](https://github.com/clubmartech/skill-carrossel)
- [`carrossel-direcao-visual`](https://github.com/clubmartech/skill-carrossel-direcao-visual)
- [`carrossel-estruturas`](https://github.com/clubmartech/skill-carrossel-estruturas)
- [`cortes-de-video`](https://github.com/clubmartech/skill-cortes-de-video)
- [`crm-lifecycle`](https://github.com/clubmartech/skill-crm-lifecycle)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`email-html`](https://github.com/clubmartech/skill-email-html)
- [`engenharia-de-loop`](https://github.com/clubmartech/skill-engenharia-de-loop)
- [`estilos-de-copywriting`](https://github.com/clubmartech/skill-estilos-de-copywriting)
- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`ferramentas-html`](https://github.com/clubmartech/skill-ferramentas-html)
- [`funil-isca-digital`](https://github.com/clubmartech/skill-funil-isca-digital)
- [`ganchos-de-video`](https://github.com/clubmartech/skill-ganchos-de-video)
- [`google-ads-operacao`](https://github.com/clubmartech/skill-google-ads-operacao)
- [`governanca-e-privacidade`](https://github.com/clubmartech/skill-governanca-e-privacidade)
- [`ia-aplicada`](https://github.com/clubmartech/skill-ia-aplicada)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`imagens-de-destaque`](https://github.com/clubmartech/skill-imagens-de-destaque)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`infra-web`](https://github.com/clubmartech/skill-infra-web)
- [`marketing-conversacional`](https://github.com/clubmartech/skill-marketing-conversacional)
- [`negocio-loop`](https://github.com/clubmartech/skill-negocio-loop)
- [`noticias-automacao`](https://github.com/clubmartech/skill-noticias-automacao)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`organizacao-do-acervo`](https://github.com/clubmartech/skill-organizacao-do-acervo)
- [`padrao-de-utm`](https://github.com/clubmartech/skill-padrao-de-utm)
- [`pensamento-critico`](https://github.com/clubmartech/skill-pensamento-critico)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`plugin-mcp-wordpress`](https://github.com/clubmartech/skill-plugin-mcp-wordpress)
- [`processo-de-vendas`](https://github.com/clubmartech/skill-processo-de-vendas)
- [`producao-de-video`](https://github.com/clubmartech/skill-producao-de-video)
- [`reavaliacao-da-restricao`](https://github.com/clubmartech/skill-reavaliacao-da-restricao)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteiro-motion-design`](https://github.com/clubmartech/skill-roteiro-motion-design)
- [`seo-e-geo`](https://github.com/clubmartech/skill-seo-e-geo)
- [`simplificacao-tecnica`](https://github.com/clubmartech/skill-simplificacao-tecnica)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)
- [`sintese-de-pesquisa`](https://github.com/clubmartech/skill-sintese-de-pesquisa)
- [`site-wordpress`](https://github.com/clubmartech/skill-site-wordpress)
- [`skills-e-agentes`](https://github.com/clubmartech/skill-skills-e-agentes)
- [`stack-martech`](https://github.com/clubmartech/skill-stack-martech)
- [`threejs-componentes`](https://github.com/clubmartech/skill-threejs-componentes)
- [`thumbnails-youtube`](https://github.com/clubmartech/skill-thumbnails-youtube)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.

---
name: roteador-de-skills
description: >-
  Roteador mestre da suíte: dado um tema, disciplina ou pedido amplo, diz qual skill da suíte usar,
  qual referência abrir, qual skill complementar dá profundidade, em que ordem e qual fonte
  consultar. Resolve conflito quando várias disparam (regra do verbo, própria × externa × regra,
  desempate SEO/GEO), impõe orçamento de leitura, aponta lacunas e diz o que fazer quando uma skill
  não está instalada. Use para "por onde eu começo", "que skill uso
  para", "quais skills existem", "tem skill para X?", "monta um plano para", "duas skills fazem a
  mesma coisa", "revisa a cobertura". NÃO use quando o pedido já cai claramente numa skill
  específica — vá direto nela.
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

# Roteador — por onde começar

Um conjunto grande de skills falha de dois jeitos: a skill certa não é aberta (resposta genérica com cara de específica) ou skills demais são abertas (contexto estourado). Esta skill resolve os dois.

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu projeto pelo arquivo de contexto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.config_visual`, `operacao.regras_do_projeto`, `operacao.repositorio_ativos`, `canais.ativos`. Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

## Antes de qualquer skill: o contexto

Três camadas de contexto vêm antes de qualquer skill de domínio: **o registro do negócio** (o que é, vende, cobra, mede e decidiu: o `CONTEXTO-DO-PROJETO.md` e as fichas que ele aponta), **o registro visual** (o valor exato de cada cor, tipografia e asset: o `marca.json`) e **as regras** (guard-rails do projeto, `operacao.regras_do_projeto` — vencem qualquer skill). Onde ficam e como descrevê-las: [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md).

## Skill não instalada: o que fazer

A suíte é modular; o ambiente pode ter só parte dela. Antes de rotear, confira se a skill existe (pasta `../<nome>/SKILL.md` ou lista de skills do assistente). Se não existir:

1. **Diga em uma linha** qual skill seria a ideal e que ela não está instalada.
2. **Aplique o método da skill vizinha mais próxima** da suíte (a tabela de verbos abaixo indica a vizinha) e declare a lacuna.
3. **Sugira o próximo passo**: instalar a skill, ou criá-la com `skills-e-agentes` se o tema for recorrente no projeto.
4. Nunca finja ter aberto uma skill que não abriu, nem invente o método dela.

Skills **complementares** citadas aqui (de SEO, anúncios, vídeo, e-mail, LLM etc.) são opcionais: valem como profundidade quando instaladas; sem elas, o método da skill da suíte cobre o essencial.

## Orçamento de leitura

Comece por uma skill e pelas referências necessárias ao pedido. Acrescente fontes quando mudarem a execução; não transforme um orçamento de leitura em limite de cobertura. Abrir a menos é pior que abrir a mais: na dúvida entre duas, abra a mais específica e diga qual abriu.

## Desempate pelo verbo

Quase todo erro de roteamento é o **mesmo substantivo com verbo diferente**:

| O pedido é… | Vá para |
| --- | --- |
| **ler** o número | [`dados-e-metricas`](../dados-e-metricas/SKILL.md) |
| **explicar** o número | `dados-e-metricas` **+** [`pensamento-critico`](../pensamento-critico/SKILL.md) — não entregue causa que o dado não separa |
| **projetar** | referência de análise preditiva — projeção em faixa, com o que não sustenta |
| **atribuir** ("isso funcionou?") | experimento (incrementalidade, teste A/B; skills complementares como `ab-testing` ou `incrementality-testing`, se instaladas) — previsão descreve, experimento atribui |
| **achar o gargalo** de uma operação | [`varredura-de-gargalos`](../varredura-de-gargalos/SKILL.md) → [`triagem-de-restricao`](../triagem-de-restricao/SKILL.md) · gargalo já atacado, "e agora?" → [`reavaliacao-da-restricao`](../reavaliacao-da-restricao/SKILL.md) |
| **exigir o dado** por trás de um diagnóstico | [`exigencia-de-evidencia`](../exigencia-de-evidencia/SKILL.md) |
| **escrever** texto novo | [`redacao-editorial`](../redacao-editorial/SKILL.md) |
| **auditar** texto pronto | agente revisor, se instalado (só leitura); senão, revise com os critérios de `redacao-editorial` — não reescreva o que só precisava de ajuste |
| **consultar** valor visual | registro visual (`marca.json`) — não carregue skill inteira para ler um hex |
| **decidir** de marca | [`identidade-de-marca`](../identidade-de-marca/SKILL.md) |
| **documentar** processo | [`operacoes-marketing`](../operacoes-marketing/SKILL.md) |
| **acompanhar** a execução | [`operacoes-marketing`](../operacoes-marketing/SKILL.md) — cadência, planejado × realizado e regra da reincidência em `references/cadencia-e-reincidencia.md` |
| **automatizar** processo | [`automacoes-integracoes`](../automacoes-integracoes/SKILL.md) — não automatize regra que ainda muda |
| **escolher** ferramenta | [`stack-martech`](../stack-martech/SKILL.md) |
| **operar** ferramenta já escolhida | a skill dela (`site-wordpress`, `automacoes-integracoes`, `ferramentas-html`, `google-ads-operacao`); ferramenta sem skill: método de `stack-martech` + documentação oficial |
| **consertar** o site (DNS, servidor, e-mail, performance) | [`infra-web`](../infra-web/SKILL.md) |
| **manter o plugin** que expõe o site por MCP (tool, erro, release) | [`plugin-mcp-wordpress`](../plugin-mcp-wordpress/SKILL.md) — *operar* o site pelo MCP é `site-wordpress` |
| **dimensionar mercado e concorrência** | [`pesquisa-de-mercado`](../pesquisa-de-mercado/SKILL.md) |
| **ler material qualitativo** | [`sintese-de-pesquisa`](../sintese-de-pesquisa/SKILL.md) |
| **vender** (processo, qualificação, proposta, objeção) | [`processo-de-vendas`](../processo-de-vendas/SKILL.md) — a régua automatizada é [`crm-lifecycle`](../crm-lifecycle/SKILL.md); oferta, material de apoio ao vendedor e pontuação de lead são skills complementares (ex.: `offers`, `sales-enablement`, `revops`), se instaladas |
| **captar lead** (isca digital, página de captura, funil de ponta a ponta) | [`funil-isca-digital`](../funil-isca-digital/SKILL.md) — a régua depois da captura é `crm-lifecycle` |
| **modelar a base e a régua** (contato, segmento, gatilho) | [`crm-lifecycle`](../crm-lifecycle/SKILL.md) — escrever a sequência de e-mails e tratar cancelamento e win-back são skills complementares, se instaladas |
| **desenhar bot ou fluxo de mensageria** (WhatsApp ou similar) para aquisição ou qualificação | [`marketing-conversacional`](../marketing-conversacional/SKILL.md) — bot de suporte com intents é uma skill complementar de design de chatbot; passagem de sessão entre agentes segue o contrato comum (`references/interfaces/contrato.md`) |
| **atualizar fato** do negócio | [`negocio-loop`](../negocio-loop/SKILL.md) |
| **fazer rodar sozinho** (loop, agendamento, hook, lote recorrente) ou **verificar** o que um loop produziu | [`engenharia-de-loop`](../engenharia-de-loop/SKILL.md) + agente verificador — a integração em si é `automacoes-integracoes` |
| **escrever com o fato** | a skill de produção do canal do seu projeto (se houver) ou `redacao-editorial`, lendo o registro do negócio |

Etapas dependentes seguem em sequência; leituras independentes podem ocorrer em paralelo quando o ambiente permitir. Preserve o briefing e as decisões entre as etapas.

## Quem vence quando duas disparam

| Conflito | Regra |
| --- | --- |
| Externa × própria, mesmo tema (própria = da suíte ou escrita para o seu projeto; externa = de terceiros) | **a própria vence** no que é decisão do projeto (caminho, padrão, regra); a externa entra como profundidade |
| Qualquer coisa × regra de guard-rail | a regra vence |
| SEO / GEO — várias skills disparam na mesma palavra | **Não decida em prosa.** `seo-e-geo` roda primeiro e fixa a camada; depois o executor (da categoria, instalado ou não) sai da soma de sinais em [`references/desempate.md`](references/desempate.md), com os pesos em [`references/desempate.tsv`](references/desempate.tsv). Margem < 0,15 entre o 1º e o 2º: pergunte, não escolha |
| Imagem | capa fotográfica → `imagens-de-destaque` · peça única → `infograficos` · multi-slide → `carrossel` · achar foto, ícone, vídeo ou áudio, gerar avulsa ou baixar de banco → `acervo-de-midia` · identidade → `identidade-de-marca` |
| Redes sociais | post de canal → a skill de produção do canal no seu projeto (redator de LinkedIn, Instagram etc., se houver), com `identidade-de-marca` · comentar em post alheio e triagem de engajamento → skills complementares de social, se instaladas |
| Simplificar tema técnico | "simplifica", "explica para leigo", "versão engraçada", divisão de tela, curiosidade, lista ou notícia leve → `simplificacao-tecnica` (núcleo, cenários por ótica, gate de ética e humor); depois a skill do canal, `ganchos-de-video` se virar vídeo, `carrossel`/`infograficos` se virar peça visual, `redacao-editorial` se virar artigo ou verbete de glossário |
| Ganchos de vídeo | Abertura viral, gancho visual/textual/auditivo, cenários e storyboard → `ganchos-de-video`; aplicação no roteiro do canal ou em `roteiro-motion-design`; produção → `producao-de-video` |
| Vídeo de criador e VSL | Ideação e progressão → `ganchos-de-video`; título e thumbnail do YouTube como par → `thumbnails-youtube` (imagem) e a skill de pacote de título, se instalada; roteiro longo de análise e VSL com apresentador → a skill de roteiro de vídeo do seu projeto, com `ganchos-de-video`; VSL animada → `roteiro-motion-design`; edição do longo gravado e cortes → `producao-de-video` e `cortes-de-video`; transformação e perfil persuasivo → `estilos-de-copywriting`; render → `producao-de-video`
| Vídeo animado | **escrever** o roteiro (tabela tempo × áudio × motion) → `roteiro-motion-design` · **produzir** o vídeo de ponta a ponta (do roteiro ao MP4 conferido, editar aula, short ou reels) → `producao-de-video`, que chama `hyperframes` na composição · **ajustar** um elemento de projeto HyperFrames já pronto → `hyperframes` direto. Princípios de movimento (emoção, arquétipo, coreografia) → a skill complementar de design de movimento, se instalada, pela ponte `roteiro-motion-design/references/design-de-movimento.md`. Roteiro primeiro, produção depois |
| Animação GSAP | dentro de vídeo/composição → o motor de vídeo do `producao-de-video` · página ou ferramenta no navegador → `ferramentas-html` (`references/receitas-gsap-web.md`) e skills `gsap-*`, se instaladas |
| Animação Lottie | escolher, baixar de banco, recolorir na paleta (claro e escuro), criar ou pôr no site → `animacao-lottie` · tocar dentro de uma composição de vídeo → `producao-de-video` (adaptador Lottie) |
| Decidir × persuadir | decidir → `pensamento-critico` · convencer → skill complementar de psicologia de marketing, se instalada |
| Mídia | operar Google Ads de Pesquisa ou YouTube → `google-ads-operacao` · a conta fechar (CPA/ROAS de equilíbrio, unit economics) → `arquitetura-de-receita` · estratégia multiplataforma, criativo em escala e plataformas como Meta, TikTok ou LinkedIn → skills complementares de mídia paga, se instaladas; sem elas, `google-ads-operacao` (método de lances e funil) e `arquitetura-de-receita` guiam a decisão |
| Gargalo e evidência | "onde trava" → `varredura-de-gargalos` · "tenho uma lista, qual ataco" → `triagem-de-restricao` · "o problema é X" sem número, ou "como comprovo" → `exigencia-de-evidencia` · pontuar ações dentro da restrição já escolhida → skill de frameworks de priorização, se instalada (senão RICE/ICE em `operacoes-marketing`) · acompanhar o número da semana → `operacoes-marketing` |
| "Por onde eu começo" | sem lista de problemas na conversa → este roteador · com lista de problemas ou hipóteses → `triagem-de-restricao` |
| Decisão grande | **e se der certo** (o que quebra no resto da operação) → `simulacao-de-consequencia` · **e se der errado** (pré-mortem) → `pensamento-critico` |
| Preço e conta | efeito na operação de mudar o preço → `simulacao-de-consequencia` · qual preço e como empacotar → skills complementares de preço e de oferta, se instaladas · quanto sobra por venda, LTV, CAC → `arquitetura-de-receita` · quais números levantar e onde → `exigencia-de-evidencia` |
| Perfil de copywriter | Pedido de estilo de copywriter (“no estilo de um autor clássico”) ou comparação de abordagens → `estilos-de-copywriting`; copy sem perfil → skill de copywriting do projeto, ou `redacao-editorial`; revisão → skill de edição de copy, se instalada. Perfil modifica técnica e ritmo, preservando a voz da marca |
| Revisar documento | criticar o que o documento afirma → `pensamento-critico` · tom, marca e padrão editorial → agente revisor editorial, se instalado · humanizar texto de IA → agente revisor, se instalado · polir copy existente → skill de edição de copy, se instalada. O sinal é o objeto: o argumento ou o texto |
| Concorrência e mercado | panorama para uma decisão → `pesquisa-de-mercado` (inline) · delegar a pesquisa inteira → agente pesquisador de mercado, se instalado · um concorrente por URL, página "X vs Y" e battlecard de venda → skills complementares de concorrência, se instaladas (senão, o roteiro de `pesquisa-de-mercado` com um concorrente só) |
| Material qualitativo | corpus já reunido (transcrições, comentários, respostas) → `sintese-de-pesquisa` · roteiro e ciclo de entrevista de discovery → `pesquisa-com-cliente` · buscar voz do cliente fora do material (reviews, fóruns) → skill complementar de pesquisa de cliente, como profundidade |
| Ferramenta × fornecedor | escolher categoria e ferramenta (job, sobreposição, integração, custo de saída) → `stack-martech` · RFP, scorecard e contrato com o fornecedor escolhido → skill complementar de avaliação de fornecedor, como profundidade |
| IA | decidir se e como usar IA, avaliar a saída, custo por unidade de trabalho → `ia-aplicada` · modelo, preço e parâmetro da API do provedor → a documentação oficial dele (ou a skill do provedor, se instalada) · implementar RAG, eval, guardrail ou agente em código → skills complementares de engenharia de LLM, se instaladas |
| Processo e acompanhamento | escrever SOP, definição ou backlog priorizado → `operacoes-marketing` · desenhar a rotina (cadência, dono, reincidência) → `operacoes-marketing` (referência de cadência) · escrever o relatório do período → `relatorio-recorrente` · sistema de documentação → skill complementar de estratégia de documentação, se instalada · rotina que já virou skill → a skill dela, não SOP |
| Operar × manter | usar a ferramenta no site → `site-wordpress` · mudar a ferramenta → `plugin-mcp-wordpress`. O sinal é o objeto do verbo: o post ou o plugin |

## Cadeias de trabalho

Publicar artigo: `seo-e-geo` → `acervo-do-curso` (se o conteúdo vem de um material-base) → `redacao-editorial` → revisor → `imagens-de-destaque` → `site-wordpress` (ou o CMS do projeto) → `seo-e-geo`. "Tráfego caiu": `dados-e-metricas` → `seo-e-geo` → `infra-web` → `pensamento-critico` → `operacoes-marketing`. Diagnóstico de negócio: `varredura-de-gargalos` → `triagem-de-restricao` → `exigencia-de-evidencia` → `simulacao-de-consequencia` → `operacoes-marketing` → `reavaliacao-da-restricao`. Comprar ferramenta: `stack-martech` → avaliação de fornecedor (skill complementar, se instalada) → `governanca-e-privacidade` → `pensamento-critico`. Vender: a oferta (skill complementar de oferta, se instalada) → `processo-de-vendas` (etapas, qualificação, follow-up) → `crm-lifecycle` (a régua) → `dados-e-metricas` (medir por etapa). Fim de sessão real: `negocio-loop`. Tornar recorrente: `operacoes-marketing` (o processo) → `engenharia-de-loop` (portão, estado, verificador, diário) → `automacoes-integracoes` (o gatilho).

## Regras que valem sobre todas

1. O acervo e o contexto do projeto são a fonte, não a memória do modelo — abra o arquivo antes de afirmar.
2. Preserve o escopo e a autorização já dados. Pergunte somente quando faltar uma decisão material ou autorização para um efeito externo novo; não repita confirmação a cada passagem.
3. Texto e imagem de IA passam por revisão humana antes de publicar.
4. Skill se edita na fonte, nunca no runtime; skill longa vira `references/`, não sub-skill.
5. **Roteamento apertado se declara.** Quando duas skills ficam perto, diga qual abriu e qual
   descartou, em uma linha. Quando ficam empatadas, pergunte em vez de chutar — escolha silenciosa
   no empate é o erro que mais custa, porque ninguém vê que houve escolha.
6. **Ferramenta nativa primeiro.** Busca, leitura e navegador do próprio ambiente vêm antes de
   instalar ou acionar ferramenta extra; a extra entra só quando a nativa falha ou não traz o que
   foi pedido. Nome de plataforma ou link no pedido identifica a fonte e nunca dispara, sozinho,
   instalação, login ou cadastro.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| disciplina → skill, cobertura da suíte, cadeias de trabalho e lacunas | [`references/mapa-da-suite.md`](references/mapa-da-suite.md) |
| campos de contexto que o roteador lê e o que fazer sem eles | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |
| o contrato comum entre skills (entrada, passagem, retomada, autorização) | [`references/interfaces/contrato.md`](references/interfaces/contrato.md) |
| duas skills disparam e não está claro qual vence | [`references/desempate.md`](references/desempate.md) |

## Guard-rails

Rotear e planejar: livre. A skill não executa — aponta quem executa.

## Especializações de carrossel por conteúdo

A entrada de multi-slide permanece `carrossel`. Seus apoios `carrossel-estruturas` e `carrossel-direcao-visual` entram apenas para narrativa entre páginas e aplicação dos estilos salvos, respectivamente. Não atendem automaticamente imagem avulsa, infográfico, capa de artigo, identidade, componente, vídeo ou apresentação. Consulte [fronteiras e passagens](references/carrosseis-especializacoes.md) quando houver conflito de roteamento; não abrir todos os apoios por padrão.


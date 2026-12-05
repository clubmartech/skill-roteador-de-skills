# Desempate — quando duas skills disparam na mesma palavra

Rotear errado tem dois custos: a skill certa não abre (resposta genérica com cara de específica) ou
abrem skills demais (contexto estourado). O antídoto não é uma regra mais longa em prosa — é
decompor a decisão em **perguntas atômicas**, somar com **peso versionado** e **declarar a
confiança**.

Prosa não versiona: ninguém consegue dizer o que mudou entre duas redações. Coeficiente versiona.

---

## O protocolo, em três passos

**1 · Precedência.** Algumas regras não entram na conta, vencem antes dela:

| Regra | Vence |
| --- | --- |
| Guard-rail do projeto (`operacao.regras_do_projeto`) | sempre, sobre qualquer skill |
| Própria × externa, mesmo tema | a própria, no que é decisão do projeto; a externa entra como profundidade |
| Camada antes do executor | em SEO/GEO, `seo-e-geo` roda **primeiro** e fixa a camada (SEO · AEO · GEO · AIO · SXO) |

**2 · Sinais.** Responda cada um separado, `1` para sim, `0` para não, `0.5` quando não der para
afirmar. Nunca responda um sinal olhando para a resposta que você quer.

| Sinal | A pergunta |
| --- | --- |
| `s_tecnico` | O pedido toca a **infraestrutura** da página? (schema, sitemap, canonical, robots, redirect, 404, Core Web Vitals) |
| `s_maquina` | O pedido é sobre ser **lido ou citado por IA**? (crawler de IA, `llms.txt`, citabilidade, AI Overviews) |
| `s_escrita` | O pedido é **produzir ou ajustar texto**, não medir nem consertar? |
| `s_diagnostico` | O verbo é **auditar/diagnosticar**, não construir? |
| `s_url` | Existe **URL ou post alvo** concreto? |
| `s_site` | O escopo é o **site inteiro**, não uma página? |

**3 · Soma e confiança.** Os executores são **categorias** (auditoria técnica, auditoria de visibilidade em IA, escrita otimizada, auditoria geral); a coluna `exemplo` do [`desempate.tsv`](desempate.tsv) dá skills de mercado que costumam ocupar cada categoria. Se a skill do exemplo não está instalada, execute a categoria com o método de `seo-e-geo` e declare a lacuna. Pesos:

```
score(executor) = Σ peso(executor, sinal) × valor(sinal)
margem          = (1º − 2º) / 1º
```

| Margem | Faixa | O que fazer |
| --- | --- | --- |
| **≥ 0,40** | alta | execute e diga em uma linha qual abriu |
| **0,15 – 0,40** | média | execute o 1º **e** declare o 2º que foi descartado, com o sinal que decidiu |
| **< 0,15** | baixa | **não escolha** — pergunte uma linha só, com as duas opções nomeadas |

Todos os sinais em `0`? Não é empate, é pedido genérico ("audita o SEO"): rode
`seo-e-geo` → auditoria de visibilidade em IA + auditoria técnica, consolidadas em **um** relatório. Nunca os corpos em
paralelo.

---

## Exemplo — "meu artigo não aparece no ChatGPT"

| Sinal | Valor | Por quê |
| --- | --- | --- |
| `s_tecnico` | 0 | não fala de infraestrutura |
| `s_maquina` | 1 | ser citado por IA é exatamente o pedido |
| `s_escrita` | 0,5 | pode acabar em reescrita, mas não foi pedido |
| `s_diagnostico` | 1 | "não aparece" é diagnóstico |
| `s_url` | 1 | "meu artigo" — há alvo |
| `s_site` | 0 | uma página |

```
visibilidade-ia   = 3(máquina) + 2(diag)              = 5,0
escrita-otimizada = 2(máquina) + 1,5(escrita) − 1(diag) + 1(url) = 3,5
tecnico           = 1(diag) + 1(url)                  = 2,0
auditoria-geral   = −2(máquina) + 2(diag)             = 0,0
```

Margem `(5,0 − 3,5) / 5,0 = 0,30` → **faixa média**. Rode `seo-e-geo` → auditoria de visibilidade em IA, e declare:
*"abri a auditoria de visibilidade em IA; descartei a escrita otimizada porque você pediu diagnóstico, não reescrita — se o que
você quer é reescrever para ser citado, diga."*

---

## Por que só SEO/GEO tem tabela

Os outros conflitos do roteador (imagem, mídia, decidir × persuadir, externa × própria) se
resolvem em **uma linha de precedência** e nunca tiveram erro de roteamento registrado. Tabela de
peso onde precedência basta é cerimônia, e cerimônia apodrece. SEO/GEO ganhou tabela porque são
**várias skills disparando na mesma palavra** — é o único lugar onde a prosa já tinha falhado.

O dia em que outro conflito passar de duas skills e produzir erro de roteamento: acrescente um
bloco aqui, com sinais próprios. Não reaproveite estes — os sinais são do domínio, não do
protocolo.

---

## Manutenção

- Mudou a prioridade? **Mude o número no `.tsv`**, e só.
- Skill nova no assunto? Linha nova no `.tsv`, com peso para cada sinal existente.
- Sinal novo? Coluna nova, e **peso para todos os executores** — coluna pela metade cria empate falso.
- Errou o roteamento na prática? Anote o caso e ajuste o peso do sinal que decidiu errado. É o
  único jeito honesto de calibrar: caso real, não intuição.

# Imagens e componentes visuais

## Escolha pelo artefato

| Entrega | Skill principal |
| --- | --- |
| Capa fotográfica como metáfora | `imagens-de-destaque` |
| Peça educativa única, gráfico ou diagrama | `infograficos` |
| Sequência de slides | `carrossel` |
| Localizar fotografia, ícone ou mídia | `acervo-de-midia` |
| Layout de interface funcional | `frontend-design` ou a skill técnica do projeto |

Valores visuais, formatos e assets: `marca.json` (`marca.config_visual`) e `ATIVOS_DIR`. Voz de quem assina: a ficha de voz do projeto. Não duplique hex, fontes ou tamanhos em todas as skills.

## Brief de produção

Entregue mensagem, função do visual, universo marca/pessoal, proporção, dimensões, texto final, hierarquia, assets de origem e exemplo visual relevante. Para imagem educativa, informe dados e relações que não podem ser alterados. Para capa, descreva a metáfora física ligada ao conteúdo.

Separe título, corpo, rótulo, número, legenda, CTA, logo e assinatura. Use componentes definidos pela marca. Cards se ajustam ao conteúdo; gráficos preservam proporções e unidades. Não preencha espaço com decoração que pareça informação.

Foto de pessoa segue a composição e o tratamento documentados na identidade do projeto; use só imagem de pessoa com autorização de uso de imagem (ver `governanca-e-privacidade`); não substitua por recorte de corpo ou cenário sem relação com o assunto. Conteúdo de tela ou dado real deve vir de fonte observada.

## Execução e passagem

A geração de imagem do projeto segue o executor que o usuário autorizou (CLI de modelo de imagem local ou serviço contratado), em sequência idempotente: pasta de saída por lote, nome determinístico, nada regerado se o arquivo já existe. Uma skill externa pode contribuir com direção ou técnica; não escolhe outro serviço no lugar da decisão do usuário. Respeite sempre as ferramentas e permissões efetivamente disponíveis no ambiente.

Para vídeo, entregue asset, proporção, área livre para texto, transparência quando pertinente e licença. Para publicação, entregue arquivo conferido, alt descritivo, vínculo ao conteúdo e estado de aprovação. Gerar não significa publicar.

Confira leitura em tamanho real, cortes, contraste, fonte carregada, dimensões e integridade. Para gráficos, confira o dado; para fotos, o sentido; para identidade, a fonte canônica.

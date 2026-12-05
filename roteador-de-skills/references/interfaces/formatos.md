# Formatos, arquivos e executores

O usuário escolhe o artefato. A interface preserva essa escolha e identifica qual skill sabe manipular sua estrutura.

| Pedido | Entrada principal (nomes de exemplo; confira no seu ambiente) |
| --- | --- |
| Word / DOCX | `documents:documents` |
| PDF | `pdf:pdf` |
| PowerPoint ou apresentação nova | `presentations:Presentations` |
| Planilha independente | `spreadsheets:Spreadsheets` |
| Excel já aberto, com sessão conectada | `spreadsheets:excel-live-control` |
| Google Docs, Sheets ou Slides existente | `google-drive` e skill específica; preservar a estrutura e referência nativa |
| Página ou Space | skill de Pages pertinente, somente quando esse for o destino pedido |
| Explicação interativa | `visualize:visualize`, se a interação ajudar a compreender |
| Template reutilizável | `template-creator:template-creator` |

Confirme que a skill e a ferramenta existem no ambiente atual. Pode haver mais de uma skill para o mesmo formato (de fornecedores diferentes); não carregue duas implementações por hábito.

## Conteúdo antes do recipiente

Receba objetivo, audiência, dados, referências, template e necessidade de edição. A skill de domínio produz conteúdo; a skill de formato organiza o arquivo. Não deixe uma mudança de formato inventar fatos, reduzir escopo ou eliminar partes de um template.

Para artefatos visuais, leia somente os componentes de identidade aplicáveis (`marca.json`). Formatos e dimensões da marca ficam na tabela de formatos do projeto; limites de plataforma devem ser confirmados na documentação atual quando forem relevantes, porque mudam.

Preserve formato, nomes, fórmulas, campos editáveis, links e hierarquia solicitados. Renderize e confira quando a aparência fizer parte da entrega. Um arquivo convertido sem inspeção não equivale à preservação visual verificada.

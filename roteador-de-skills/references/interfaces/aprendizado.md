# Aprendizados, memória e manutenção

| O que foi aprendido | Onde pertence | Como passa |
| --- | --- | --- |
| Como o usuário prefere trabalhar ou decisão pessoal explícita | Memória pessoal do usuário, fora do projeto | Evidência e escopo pelo protocolo de memória do assistente |
| Fato ou decisão do negócio | O registro do negócio (`operacao.registro_negocio`) | `negocio-loop`, respeitando origem, validação e histórico |
| Sinal ainda não confirmado | O arquivo de sinais (`operacao.sinais`) | Candidato com fonte, sem promovê-lo a fato |
| Correção de método ou skill | Fonte canônica da skill | Proposta ou edição quando autorizada, seguida de geração e verificação |
| Estado de tarefa em andamento | Handoff | Objetivo, decisões, arquivos, próximo passo e bloqueio; não memória durável |

Use durabilidade, evidência e efeito prático como critérios. Não registre algo apenas porque apareceu na conversa. Pedido explícito pode justificar registro; observação isolada não justifica inventar uma regra universal.

Não edite arquivos gerados da memória pessoal. Não copie memórias privadas para o projeto. O loop de negócio não escreve na memória pessoal; encaminha o sinal para o protocolo correto.

Para o registro do projeto, preserve frontmatter, `validado_em` e `Histórico`, se o registro os usar. Para skill de fornecedor, registre uma adaptação local e mantenha o original. A autorização para esta manutenção não se transforma em autorização permanente para publicar, enviar ou mudar fatos do negócio.

Ao atualizar uma regra, procure consumidores e referências concorrentes. Regenerar cópias e conferir paridade faz parte da correção; acrescentar outra regra contraditória não resolve o problema.

## Atualização por padrão

Antes de usar uma informação mutável, consulte a fonte responsável na tabela acima. Verifique evidência, data e escopo. Corrija na origem autorizada e atualize as referências e os gerados afetados; não mantenha duas regras contraditórias nem escolha uma réplica apenas por ser mais recente.

As duas memórias são complementares: a pessoal preserva preferências privadas; a do projeto guarda contexto e métodos compartilhados. A autoridade de cada caminho (o que é original e o que é gerado) deve estar declarada num arquivo de fonte de verdade do projeto, quando houver. Números de versão se consultam na origem, sem serem repetidos manualmente nos registros.

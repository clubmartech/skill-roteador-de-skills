# Interface — roteador-de-skills

**Quando entra:** Roteador mestre da suíte: dado um tema, disciplina ou pedido amplo, diz qual skill da suíte usar, qual referência abrir, qual skill complementar dá profundidade, em que ordem e qual fonte consultar. Resolve conflito quando várias disparam (regra do verbo, própria × externa × regra, desempate SEO/GEO), impõe orçamento de leitura, aponta lacunas e diz o que fazer quando uma skill não está instalada. Use para "por onde eu começo", "que skill uso para", "quais skills existem", "tem skill para X?", "monta um plano para", "duas skills fazem a mesma coisa", "revisa a cobertura". NÃO use quando o pedido já cai claramente numa skill específica — vá direto nela.

**Recebe:** pedido, verbo, artefato, assinatura e contexto disponível

**Entrega:** rota mínima com responsabilidades e passagens definidas

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Aprendizados e memória** — `../roteador-de-skills/references/interfaces/aprendizado.md`. Quando uma descoberta puder alterar memória, documentação ou skill.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se houver criação ou mudança de habilidade → skills-e-agentes** (`propria:skills-e-agentes`). Entregue: rota mínima com responsabilidades e passagens definidas; decisões, fontes, restrições e pendências preservadas. Localização: `../skills-e-agentes/SKILL.md`.
- **Se o pedido for desenhar ou implementar componente 3D de interface web → threejs-componentes** (`propria:threejs-componentes`). Entregue: função, identidade, conteúdo, stack existente, referências e autorização recebida. Localização: `../threejs-componentes/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir nome, descrição, referências, fronteiras, idempotência da geração e cenários de uso; preservar originais de terceiros.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.

# Regras obrigatórias para o Codex

Estas regras valem para todo o repositório.

## Antes de trabalhar

1. Identifique a etapa autorizada, os entregáveis e os limites expressos pelo responsável técnico. Sem autorização para a etapa, aguarde. O [roadmap](docs/ROADMAP.md) indica a sequência prevista.
2. Confira o diretório atual, a raiz Git, a branch, o remoto e a árvore de trabalho. Pare e relate divergências com o ambiente autorizado. Preserve alterações preexistentes.
3. Leia o checkpoint aplicável, as [decisões aprovadas](docs/DECISOES.md) e a Issue correspondente, incluindo as orientações mais recentes, quando houver. Não resolva pendências por conta própria nem altere decisões sem aprovação.

## Durante a execução

- Execute somente o escopo autorizado. Não avance automaticamente para outra etapa.
- A `main` está protegida. Faça alterações somente em branches de trabalho autorizadas. A integração na `main` ocorre exclusivamente por Pull Request, conforme o [fluxo de contribuição](CONTRIBUTING.md).
- Exija revisão técnica e autorização humana explícita antes do merge, mesmo com o mínimo de aprovações do GitHub definido em zero.
- Não importe nem altere a [baseline](docs/BASELINE.md) sem autorização explícita. A auditoria de segurança deve preceder qualquer importação. Preserve o repositório de origem e os bytes dos três scripts operacionais, inclusive codificação, BOM e finais de linha. Limite futuras adaptações ao instalador operacional conforme D07.
- Nunca use dados reais de clientes em testes. Use dados sintéticos em ambiente isolado e siga a [política de segurança](SECURITY.md) também nas evidências.
- Não faça staging, commits, pushes, criação de branches, Issues, Pull Requests, merges, tags, releases, publicações ou outras alterações externas sem autorização específica para a ação.

## Validação e entrega

Vincule as mudanças à etapa e à Issue, quando existente. Execute as verificações e os testes pertinentes dentro da autorização. Em tarefas documentais, revise conteúdo, links, estrutura, atributos e exposição de informações sensíveis.

Registre o escopo, os arquivos afetados, os procedimentos, os resultados, as evidências sanitizadas, as limitações e as pendências. Distinga revisão estática, testes executados e aceite operacional. Não declare como realizados testes ou conferências ausentes. Confira o estado final do Git, entregue o relatório e aguarde a revisão prevista.

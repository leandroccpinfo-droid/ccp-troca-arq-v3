# Roadmap da versão 3.0.0

O projeto está em planejamento. Cada checkpoint depende de autorização própria. A sequência abaixo não autoriza a execução de etapas posteriores.

| Checkpoint | Objetivo aprovado | Estado |
| --- | --- | --- |
| [CKP-000](checkpoints/CKP-000.md) | Fundação do projeto | Aberto. E.7 concluída quanto à configuração e à validação administrativa. E.8 em execução. |
| CKP-001 | Prova de conceito C# | Planejado |
| CKP-002 | Homologação do inicializador | Planejado |
| CKP-003 | Instalador executável | Planejado |
| CKP-004 | Migração e atualização | Planejado |
| CKP-005 | Homologação integral | Planejado |
| CKP-006 | Publicação definitiva | Planejado |

O primeiro commit e push foram validados em 29/12/2026 na CKP-000-E.6. Na CKP-000-E.7, a proteção da `main` foi configurada e conferida pela API do GitHub.

**CKP-000-E.8 em execução.** A E.8.1 foi concluída e validada. A E.8.2 prepara a documentação para o primeiro Pull Request oficial. Os testes funcionais de bloqueio e merge continuam pendentes.

A CCP autorizou manter o repositório na conta `leandroccpinfo-droid` (D13 resolvida) e publicar os 19 arquivos estruturais. A autorização não abrange a baseline operacional. A D14 permanece pendente quanto à licença e aos direitos sobre o código operacional.

A prova de conceito começará pelo gerenciador encapsulado em ambiente isolado. A auditoria de segurança é obrigatória antes de importar a [baseline](BASELINE.md). A assinatura digital deverá ser avaliada antes da distribuição definitiva. As demais condições constam no [registro de decisões](DECISOES.md).

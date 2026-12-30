# Decisões do projeto

## Diretrizes aprovadas

| ID | Decisão | Aplicação ou limite |
| --- | --- | --- |
| D01 | Adotar C# com .NET Framework 4.8 x64. | Plataforma do inicializador. A tecnologia do instalador segue D05. |
| D02 | Manter Windows PowerShell 5.1 como motor interno. | Preservar a interface de console. |
| D03 | Preservar byte a byte os três scripts operacionais. | Arquivos identificados na [baseline](BASELINE.md). |
| D04 | Desenvolver `CCP_TROCA_ARQ.exe`. | Inicializador do gerenciador. |
| D05 | Desenvolver `CCP_TROCA_ARQ_Setup.exe`. | Instalador único. A escolha da tecnologia está pendente. |
| D06 | Manter `C:\TOOLSCCP\TROCA_LOJAS`. | Destino compartilhado. |
| D07 | Adaptar somente os pontos necessários do instalador operacional. | Preservar os scripts de D03. |
| D08 | Criar manifesto autenticado da distribuição executável. | Implementação futura. |
| D09 | Preservar instalações existentes. | Migrar somente atalhos reconhecidos. |
| D10 | Preservar concorrência, locks, journals e contingência. | Manter os mecanismos do motor homologado. |
| D11 | Avaliar assinatura digital. | Concluir a avaliação antes da distribuição definitiva. |
| D12 | Começar a prova de conceito pelo gerenciador encapsulado. | Usar ambiente isolado. |
| D13 | Manter o repositório na conta `leandroccpinfo-droid`. | Aprovada e resolvida em 29/12/2026 por autorização da CCP. |
| D14 | Prever licença proprietária com código-fonte publicamente disponível. | Condicionada à aprovação institucional e à confirmação dos direitos sobre o código. |
| D15 | Exigir auditoria de segurança. | Obrigatória antes da importação da baseline. |
| D16 | Iniciar histórico Git independente. | Sem fork do projeto anterior. |
| D17 | Preservar integridade e rastreabilidade da baseline 2.3.0. | Documentar origem, versões e hashes de referência. |
| D18 | Proteger o desenvolvimento e controlar a publicação. | Rastrear por Issues, Pull Requests, revisão e testes automatizados. Prever GitHub Actions para build e testes. |

## Versionamento aprovado

| Item | Versão |
| --- | --- |
| Produto | 3.0.0 |
| Inicializador | 3.0.0 |
| Instalador executável | 3.0.0 |
| Motor legado | 2.3.0 FINAL |
| Resolvedor INI-F | 0.1 |

O instalador operacional original é o 1.3.1. O número 3.0.0 identifica a versão planejada do novo instalador executável e do produto.

## D13 — Histórico da decisão institucional

A decisão original previa que a organização CCP seria proprietária do repositório. Em 29/12/2026, o responsável técnico confirmou que a CCP autorizou manter o [repositório público](https://github.com/leandroccpinfo-droid/ccp-troca-arq-v3) na conta `leandroccpinfo-droid`. Essa decisão substitui a previsão anterior e resolve a D13.

A CCP também autorizou expressamente a publicação dos 19 arquivos estruturais do [primeiro commit](checkpoints/CKP-000.md). A autorização não abrange a baseline operacional. A D14 permanece pendente quanto à licença e aos direitos sobre o código operacional.

## Pendências e condições

- **D05** — Escolher entre C# próprio e Inno Setup.
- **D11** — Avaliar a assinatura digital antes da distribuição definitiva. A adoção ainda não foi decidida.
- **D14** — Confirmar os direitos sobre o código e obter aprovação institucional da licença. Não há arquivo `LICENSE` nesta etapa.
- **D15** — Realizar a auditoria de segurança antes de qualquer importação. O registro documental dos hashes não conclui a auditoria.

## D18 — Proteção da branch principal

**Implementação parcial.** Na E.7, a API do GitHub confirmou `protected: true` para a `main`. Na [E.8](checkpoints/CKP-000.md), os nove testes do [PR #1](https://github.com/leandroccpinfo-droid/ccp-troca-arq-v3/pull/1) foram aprovados. O aceite técnico abrange o fluxo Git, a integração autorizada por Pull Request e a resolução obrigatória das conversas de revisão.

Os bloqueios de exclusão, force push e push direto na `main`, assim como a ausência de bypass, tiveram apenas validação administrativa. Permanecem pendentes a automação de build e testes com GitHub Actions e as verificações futuras da D18.

| Configuração do Ruleset | Valor registrado na E.7 |
| --- | --- |
| Nome e ID | [protect-main · 30829367](https://github.com/leandroccpinfo-droid/ccp-troca-arq-v3/rules/30829367) |
| Enforcement | `active` |
| Alvo | `~DEFAULT_BRANCH` (branch padrão atual `main`) |
| Criação | 29/12/2026 às 17:26:11 (UTC−3) |
| Última atualização | 29/12/2026 às 17:27:38 (UTC−3) |
| Bypass actors | Nenhum |
| Current user can bypass | `never` |
| Regras ativas | `deletion`, `non_fast_forward` e `pull_request` |

| Parâmetro de Pull Request | Valor |
| --- | --- |
| `required_approving_review_count` | `0` |
| `required_review_thread_resolution` | `true` |
| `dismiss_stale_reviews_on_push` | `false` |
| `require_code_owner_review` | `false` |
| `require_last_push_approval` | `false` |
| `require_extra_approval_for_unattributed_changes` | `true` |
| `allowed_merge_methods` | `merge`, `squash` e `rebase` |

O Ruleset não exige status checks, assinatura de commits ou histórico linear nesta configuração. O [fluxo de contribuição](../CONTRIBUTING.md) exige revisão técnica e autorização humana antes do merge, mesmo com o mínimo de aprovações definido em zero.

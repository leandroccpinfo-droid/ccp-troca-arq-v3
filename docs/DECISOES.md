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
| D13 | Prever propriedade institucional do repositório pela organização CCP. | Titularidade efetiva divergente, sujeita a confirmação. |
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

## Pendências e condições

- **D05** — Escolher entre C# próprio e Inno Setup.
- **D11** — Avaliar a assinatura digital antes da distribuição definitiva. A adoção ainda não foi decidida.
- **D13** — O [repositório público](https://github.com/leandroccpinfo-droid/ccp-troca-arq-v3) pertence à conta `leandroccpinfo-droid`. Confirmar a titularidade com a instituição diante da previsão original de propriedade pela organização CCP. Nenhuma transferência foi realizada nesta etapa.
- **D14** — Confirmar os direitos sobre o código e obter aprovação institucional da licença. Não há arquivo `LICENSE` nesta etapa.
- **D15** — Realizar a auditoria de segurança antes de qualquer importação. O registro documental dos hashes não conclui a auditoria.

As diretrizes de D18 orientam o desenvolvimento futuro. Este checkpoint não configura proteções remotas nem cria workflows executáveis.

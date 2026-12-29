# Arquitetura proposta para a versão 3.0.0

A modernização concentra-se na distribuição para Windows x64. O operador continuará usando o gerenciador em console. A compatibilidade com AFM-3000 e SGL-3000 deverá ser demonstrada na homologação da nova distribuição.

## Componentes previstos

| Área reservada | Componente | Responsabilidade prevista |
| --- | --- | --- |
| `src/Launcher/` | `CCP_TROCA_ARQ.exe` | Iniciar o gerenciador em Windows PowerShell 5.1, mantendo a interação pelo console. Implementação prevista em C# com .NET Framework 4.8 x64. |
| `src/Engine/` | Motor 2.3.0 FINAL e resolvedor INI-F 0.1 | Preservar os três scripts operacionais identificados na [baseline](BASELINE.md), com seus bytes originais. |
| `src/Setup/` | `CCP_TROCA_ARQ_Setup.exe` | Oferecer uma instalação única e limitar as adaptações do instalador operacional aos pontos necessários à nova distribuição. A escolha entre C# próprio e Inno Setup está pendente. |

## Instalação e execução

1. O instalador deverá manter o destino compartilhado `C:\TOOLSCCP\TROCA_LOJAS` e preservar instalações existentes. Somente atalhos reconhecidos poderão ser migrados.
2. Ao abrir o inicializador, o operador deverá acessar o gerenciador encapsulado com a experiência de console preservada.
3. O motor deverá manter os mecanismos de concorrência, locks, journals e contingência. A proposta exclui a reescrita integral do motor e o desenvolvimento de interface gráfica desktop.

A distribuição executável deverá contar com manifesto autenticado. A avaliação de assinatura digital antes da publicação definitiva permanece uma decisão separada. Consulte as [decisões e pendências](DECISOES.md).

## Validação e automação

A prova de conceito começará pelo gerenciador encapsulado em ambiente isolado. A auditoria de segurança e a autorização de importação devem anteceder a entrada da baseline no repositório. Os testes deverão usar somente dados sintéticos.

Os diretórios `tests/`, `build/` e `assets/` ficam reservados para testes, preparação da distribuição e recursos. O diretório `.github/workflows/` está reservado para automação futura de build e testes com GitHub Actions. Nesta etapa todos os diretórios indicados contêm somente marcadores vazios.

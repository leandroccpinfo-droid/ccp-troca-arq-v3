# Baseline de referência

## Procedência informada pelo responsável técnico

| Referência | Valor |
| --- | --- |
| Repositório de origem | [leandroccpinfo-droid/ccp-troca-arq](https://github.com/leandroccpinfo-droid/ccp-troca-arq) |
| Gerenciador | 2.3.0 FINAL |
| Instalador operacional | 1.3.1 |
| Resolvedor INI-F | 0.1 |
| Tag | [v2.3.0-installer-v1.3.1](https://github.com/leandroccpinfo-droid/ccp-troca-arq/tree/v2.3.0-installer-v1.3.1) |
| Commit de referência informado | `25d272d4a93e728cad67986dd7777b2565e17c19` |
| Aceite da versão anterior | [Issue #5 do projeto de origem](https://github.com/leandroccpinfo-droid/ccp-troca-arq/issues/5) encerrada com aceite operacional em produção em 29/12/2026. |

O repositório da versão 3.0.0 tem histórico Git independente, sem fork. O aceite acima se refere exclusivamente à versão anterior.

## SHA-256 de referência

Os valores foram fornecidos para rastreabilidade documental. **Não houve importação, recálculo dos hashes ou conferência dos arquivos originais no CKP-000-E.5.5.**

| Arquivo | SHA-256 informado |
| --- | --- |
| `CCP_TROCA_LOJAS.ps1` | `AEDB435AF69EB01F2801A508A66DCB0AFA0A2563E0A0000CE192D195E8050EE4` |
| `CCP_TROCA_ARQ_Contexto.ps1` | `6EF7620FBD1A23C34ADDD1D83DC4324BD55A986E9457CAF56086687DBA5AE082` |
| `CCP_TROCA_ARQ_ResolverPasta_INI_F.ps1` | `536FE5D4B1098450E5BBE99FE0D5F2DF10CB2673AE01413E0ECE38EED65EADFC` |
| `Instalar_TROCA_LOJAS.ps1` | `84CFD994ED21BCEE142C2E2EC128B5C1FDBEF5162493E1864208372F98F8951A` |

## Condições para a futura importação

- Concluir a auditoria de segurança antes de importar e obter autorização específica para a etapa. Preservar integralmente o repositório anterior.
- Preservar byte a byte o gerenciador, o script de contexto e o resolvedor INI-F, inclusive codificação, presença ou ausência de BOM e finais de linha.
- Usar o quarto hash como referência do instalador original. Documentar separadamente qualquer adaptação autorizada e limitada ao necessário para a nova distribuição.
- Na etapa autorizada, registrar a procedência, comparar os hashes com as referências e documentar os resultados. Interromper em caso de divergência e submetê-la ao responsável técnico antes de prosseguir.

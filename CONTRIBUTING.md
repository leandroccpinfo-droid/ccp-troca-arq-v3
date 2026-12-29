# Contribuições

A política institucional e a licença ainda estão pendentes. A aceitação de contribuições e os direitos de uso, modificação e redistribuição dependem dessas definições e da confirmação dos direitos sobre o código. A visibilidade pública, por si só, não define essas permissões.

## Fluxo para mudanças autorizadas

A `main` está protegida e recebe alterações exclusivamente por Pull Request. Identifique o problema, a etapa do [roadmap](docs/ROADMAP.md), os critérios de aceite e os riscos. Registre essas informações na Issue correspondente, quando houver. Siga a [política de segurança](SECURITY.md) antes de compartilhar qualquer informação.

1. **Sincronize a `main`.** Confira a árvore de trabalho e atualize a `main` local a partir de `origin/main`, preservando alterações preexistentes.
2. **Crie a branch de trabalho.** Com autorização específica, crie a branch da etapa a partir da `main` sincronizada.
3. **Execute a mudança autorizada.** Trabalhe na branch dedicada e preserve as [decisões](docs/DECISOES.md) e os limites da [baseline](docs/BASELINE.md).
4. **Valide localmente.** Use ambiente isolado e dados sintéticos. Inclua testes automatizados quando aplicáveis e documente como reproduzir os resultados. Para documentação, confira referências, escopo e conteúdo sensível.
5. **Solicite revisão técnica.** Apresente as alterações, as evidências sanitizadas e as pendências para avaliação dos critérios de aceite.
6. **Faça commit e push quando autorizados.** Confirme o escopo dos arquivos antes do staging. Envie apenas a branch de trabalho, com autorização específica para cada ação.
7. **Abra o Pull Request autorizado.** Selecione `main` como destino e vincule a Issue quando houver. Descreva alterações, impacto, evidências, testes pendentes, riscos e eventuais homologações humanas.
8. **Integre somente com autorização humana.** Resolva as conversas de revisão e confirme a revisão técnica e o aceite da versão final antes do merge. O mínimo de zero aprovações no GitHub não dispensa essas exigências.
9. **Sincronize o repositório local.** Após o merge, atualize a `main` local e confira o commit integrado, a correspondência com `origin/main` e o estado da árvore.

A publicação depende de autorização própria. O uso de GitHub Actions para build e testes está previsto para uma etapa futura.

# Contribuições

A política institucional e a licença ainda estão pendentes. A aceitação de contribuições e os direitos de uso, modificação e redistribuição dependem dessas definições e da confirmação dos direitos sobre o código. A visibilidade pública, por si só, não define essas permissões.

## Fluxo previsto para mudanças autorizadas

1. Delimite em uma Issue o problema, a etapa do [roadmap](docs/ROADMAP.md), os critérios de aceite e os riscos. Siga a [política de segurança](SECURITY.md) antes de compartilhar qualquer informação.
2. Com a etapa autorizada, trabalhe em uma branch dedicada à Issue. Preserve as [decisões](docs/DECISOES.md) e os limites da [baseline](docs/BASELINE.md).
3. Valide a mudança em ambiente isolado com dados sintéticos. Inclua testes automatizados quando aplicáveis e documente como reproduzir os resultados. Para documentação, confira referências, escopo e conteúdo sensível.
4. Abra um Pull Request vinculado à Issue. Descreva alterações, impacto, evidências sanitizadas, testes pendentes e riscos. Identifique separadamente qualquer homologação humana exigida.
5. Aguarde revisão técnica e validação dos critérios de aceite antes da integração. A publicação depende de autorização própria.

O uso de GitHub Actions para build e testes está previsto para uma etapa futura.

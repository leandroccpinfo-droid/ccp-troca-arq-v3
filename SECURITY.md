# Segurança no repositório público

Todo conteúdo enviado ao GitHub pode ficar publicamente acessível. Revise também o histórico da mudança, anexos, capturas de tela, saídas de testes, logs e artefatos antes de compartilhar.

## Informações proibidas

- Dados reais de clientes, lojas ou usuários, documentos fiscais, bases AFM ou SGL, cópias de segurança e arquivos de troca de produção.
- Credenciais, senhas, tokens, chaves privadas, certificados privados e configurações que permitam acesso a ambientes.
- Caminhos internos de desenvolvimento, informações de infraestrutura e endereços pessoais de e-mail.

Use somente dados sintéticos em testes, exemplos e evidências. Revise cada arquivo explicitamente, pois o `.gitignore` não garante a ausência de informações sensíveis.

## Suspeita de incidente

Interrompa a divulgação. Não exponha segredos, dados ou detalhes exploráveis em Issues, Pull Requests ou comentários públicos. Solicite ao responsável técnico a indicação de um canal privado autorizado antes de encaminhar detalhes. Não há canal institucional de segurança confirmado neste documento.

## Importação futura

A importação da [baseline](docs/BASELINE.md) exige auditoria prévia de segurança e autorização específica. Se a auditoria identificar conteúdo impróprio para publicação ou divergência de integridade, interrompa a importação e encaminhe a pendência para decisão técnica. Não edite os scripts operacionais para contornar o problema.

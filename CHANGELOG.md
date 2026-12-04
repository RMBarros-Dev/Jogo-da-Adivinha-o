# Changelog

Registro alterações relevantes do jogo e de sua estrutura de testes.

## [Unreleased]

### Engineering governance
- Added blocking dependency audit and documented proposed branch rules and release policy.
- Changed weekly metrics automation to propose a manual-review PR instead of pushing to the default branch.
- Added isolated live API and idempotence validation for metrics.

### Added
- Extração das regras de comparação para uma classe determinística.
- Projeto xUnit e testes para palpites menores, maiores, corretos e limites do número secreto.
- CI .NET com execução de testes.
- Dependabot, CodeQL, política de segurança e governança de contribuição.
- Documentação arquitetural e ADR retrospectivo.

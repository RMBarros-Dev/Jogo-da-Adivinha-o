# Guia de contribuição | Contributing

Este repositório mantém um jogo educacional de console em C# e .NET 10. São bem-vindas correções nas regras da partida, no tratamento de entradas, nos testes e na documentação bilíngue.

## Escolha o canal

- Use as [Issues](https://github.com/RMBarros-Dev/Jogo-da-Adivinha-o/issues) para erros comuns ou sugestões. Indique a versão do .NET (`dotnet --version`), o sistema operacional e o comportamento esperado e observado. Use entradas fictícias.
- Envie um Pull Request para uma correção pronta. Separe mudanças de comportamento de limpeza de código não relacionada.
- Use a [política de segurança](SECURITY.md) para relatos sensíveis e o [código de conduta](CODE_OF_CONDUCT.md) para problemas de convivência. Não publique credenciais ou dados pessoais.

## Execute o jogo e os testes

Use o SDK do .NET 10. Execute da raiz do clone:

```bash
dotnet restore "Jogo da Adivinhação.slnx"
dotnet build "Jogo da Adivinhação.slnx" --configuration Release --no-restore
dotnet test "Jogo da Adivinhação.Tests/Jogo da Adivinhação.Tests.csproj" --configuration Release --no-build
dotnet run --project "Jogo da Adivinhação/Jogo da Adivinhação.csproj" --configuration Release --no-build
```

O jogo roda no terminal e não precisa de configuração `.env` ou banco de dados. Mantenha as regras testáveis e use um `Random` controlado quando necessário. Para mudanças de interação, confira limites de 1 e 100, entradas inválidas sem perda de tentativa, nova partida com `S`/`N` e encerramento no fim da entrada, conforme o caso. Registre mudanças de comportamento no [changelog](CHANGELOG.md).

## Prepare o Pull Request

Descreva o motivo, os arquivos alterados e o que validou ou não conseguiu validar. Ao alterar documentação, revise o [README em inglês](README.md) e o [README em português](README.pt-BR.md) quando afetados. Preserve os marcadores `REPOSITORY_METRICS_START` e `REPOSITORY_METRICS_END` e não edite o bloco de métricas gerado. Contribuições seguem a [licença MIT](LICENSE.txt).

## English summary

Open an Issue for ordinary game or documentation problems. Include your .NET version, OS, expected and observed behavior, and only synthetic sample input. Run the commands above with the .NET 10 SDK. In a PR, explain the change and what you verified. Keep the bilingual READMEs aligned, leave generated metrics alone, and report sensitive matters privately.

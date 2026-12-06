<p align="right"><strong>Idioma:</strong> <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.md">English</a></p>

<p align="center"><img src="assets/brand/banner.svg" alt="Jogo da Adivinhação — identidade visual" width="100%" /></p>
<p align="center"><img src="assets/brand/logo.svg" alt="Logotipo do Jogo da Adivinhação" width="76" /></p>
<h1 align="center">Jogo da Adivinhação</h1>
<p align="center"><strong>Pense. Compare. Descubra.</strong><br/>Jogo de terminal para praticar lógica, validação de entradas e orientação a objetos em C#.</p>
<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%2010-512BD4?logo=dotnet&logoColor=white" alt="C# .NET 10" />
  <img src="https://img.shields.io/badge/Platform-Console-334155" alt="Console" />
  <a href="https://github.com/RMBarros-Dev/Jogo-da-Adivinha-o/actions/workflows/ci.yml"><img src="https://github.com/RMBarros-Dev/Jogo-da-Adivinha-o/actions/workflows/ci.yml/badge.svg?branch=master" alt="Status da CI" /></a>
  <a href="https://github.com/RMBarros-Dev/Jogo-da-Adivinha-o/actions/workflows/codeql.yml"><img src="https://github.com/RMBarros-Dev/Jogo-da-Adivinha-o/actions/workflows/codeql.yml/badge.svg?branch=master" alt="Status do CodeQL" /></a>
</p>

## Índice

- [01 · Contexto e posicionamento](#01--contexto-e-posicionamento)
- [02 · Demonstração local e referências visuais](#02--demonstração-local-e-referências-visuais)
- [03 · Funcionalidades e regras](#03--funcionalidades-e-regras)
- [04 · Arquitetura geral](#04--arquitetura-geral)
- [05 · Tecnologias e conceitos](#05--tecnologias-e-conceitos)
- [06 · Estrutura de diretórios](#06--estrutura-de-diretórios)
- [07 · Pré-requisitos e instalação](#07--pré-requisitos-e-instalação)
- [08 · Configuração de ambiente e dados](#08--configuração-de-ambiente-e-dados)
- [09 · Guia de utilização](#09--guia-de-utilização)
- [10 · Testes e qualidade](#10--testes-e-qualidade)
- [11 · Idiomas e localização](#11--idiomas-e-localização)
- [12 · Implantação e infraestrutura](#12--implantação-e-infraestrutura)
- [13 · Segurança e limitações](#13--segurança-e-limitações)
- [14 · Documentação complementar](#14--documentação-complementar)
- [15 · Contribuição e manutenção](#15--contribuição-e-manutenção)

## 01 · Contexto e posicionamento

### Visão geral

Aplicação de console em .NET na qual a pessoa jogadora tenta descobrir um número inteiro sorteado. O projeto é um exercício educacional voltado à lógica, ao tratamento de entradas e à organização de classes.

### Objetivo e contexto

O objetivo é praticar fundamentos de programação e orientação a objetos em C#, mantendo o escopo deliberadamente pequeno. O repositório não representa um produto de entretenimento com infraestrutura ou serviços online.

## 02 · Demonstração local e referências visuais

A demonstração é local e interativa no terminal. Use o comando da seção de utilização. O banner e o logotipo são peças de identidade visual, não capturas do jogo.

## 03 · Funcionalidades e regras

### Como funciona

A aplicação sorteia um número inteiro entre 1 e 100. A pessoa jogadora tem até cinco tentativas válidas e recebe dicas que indicam se o palpite está acima ou abaixo do número secreto. Ao terminar, pode iniciar uma nova partida. A confirmação para jogar novamente aceita apenas `S` ou `N`, sem diferenciar maiúsculas de minúsculas; entradas inválidas solicitam uma nova resposta.

### Regras da partida

- O número secreto está no intervalo inclusivo de 1 a 100.
- A partida permite cinco tentativas válidas.
- Um palpite correto encerra a partida com vitória.
- As dicas orientam os palpites seguintes.
- É possível iniciar uma nova partida ao final.

### Validação de entradas

Valores que não podem ser interpretados como inteiros ou que estejam fora do intervalo de 1 a 100 são rejeitados sem consumir uma tentativa. Entradas inválidas não devem alterar o estado da partida.

## 04 · Arquitetura geral

### Arquitetura da lógica

A lógica de uma partida é organizada na classe `Partida`, enquanto o ponto de entrada permanece separado. Essa divisão mantém as regras do jogo independentes da interação com o terminal e facilita os testes.

## 05 · Tecnologias e conceitos

### Conceitos praticados

- C# e .NET 10.
- Classes e encapsulamento.
- Métodos e separação da lógica de jogo.
- Condicionais e estruturas de repetição.
- Leitura e validação de entradas no terminal.
- Injeção de uma instância de `Random` para permitir testes determinísticos.

### Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | C# |
| Runtime | .NET 10 |
| Interface | Console |
| Testes | Projeto de testes .NET separado |
| Testabilidade | Instância de `Random` injetável |

## 06 · Estrutura de diretórios

### Estrutura do repositório

```text
Jogo-da-Adivinha-o/
├── Jogo da Adivinhação/
│   ├── Jogo da Adivinhação.csproj
│   ├── Partida.cs
│   └── Program.cs
├── Jogo da Adivinhação.Tests/
│   ├── Jogo da Adivinhação.Tests.csproj
│   └── RegrasDaPartidaTests.cs
├── assets/brand/
│   ├── banner.svg
│   ├── logo.svg
│   └── project-mark.svg
├── Jogo da Adivinhação.slnx
└── LICENSE.txt
```

## 07 · Pré-requisitos e instalação

### Requisitos

- SDK do .NET 10.
- Terminal ou IDE compatível com projetos .NET.
- Git para clonar o repositório.

### Instalação

Clone o repositório e acesse a pasta:

```bash
git clone https://github.com/RMBarros-Dev/Jogo-da-Adivinha-o.git
cd Jogo-da-Adivinha-o
```

## 08 · Configuração de ambiente e dados

O jogo não precisa de configuração por `.env` ou de banco de dados para rodar. Não inclua credenciais no repositório.

## 09 · Guia de utilização

### Execução

```bash
dotnet run --project "Jogo da Adivinhação/Jogo da Adivinhação.csproj"
```

Também é possível abrir `Jogo da Adivinhação.slnx` em uma IDE compatível com .NET.

## 10 · Testes e qualidade

### Testes automatizados

O repositório contém um projeto de testes separado em `Jogo da Adivinhação.Tests/`. Execute os testes a partir da raiz:

```bash
dotnet test
```

### Aleatoriedade determinística

A lógica do jogo pode receber uma instância de `Random`. Nos testes, é possível fornecer um gerador previsível para verificar cenários de vitória, derrota e dicas sem depender de valores aleatórios imprevisíveis.

### Qualidade e manutenção

Mantenha as regras testáveis e a interação com o terminal separada do estado da partida. Ao alterar a implementação, valide os limites do intervalo, entradas inválidas e o comportamento de reiniciar o jogo.

## 11 · Idiomas e localização

A documentação possui versões em português e inglês. Isso não implica que a interface de terminal tenha suporte a múltiplos idiomas.

## 12 · Implantação e infraestrutura

O jogo roda localmente. Ele não depende de serviço web nem de ambiente de produção hospedado.

## 13 · Segurança e limitações

### Limitações e evolução

Este é um exercício de aprendizagem. Não inclui contas, rede, persistência, multiplayer ou infraestrutura online. Melhorias futuras devem permanecer proporcionais ao objetivo didático do projeto.

## 14 · Documentação complementar

### Documentação e licença

- [Organização de arquivos](docs/project-structure.md).
- [Identidade visual](docs/brand/README.md).
- [Banner SVG](assets/brand/banner.svg) e [logotipo SVG](assets/brand/logo.svg).
- [Projeto .NET](Jogo%20da%20Adivinha%C3%A7%C3%A3o/Jogo%20da%20Adivinha%C3%A7%C3%A3o.csproj).

Consulte [LICENSE.txt](LICENSE.txt) para os termos da licença.

## 15 · Contribuição e manutenção

Ao propor uma alteração, descreva o objetivo, os arquivos afetados e a validação realizada. Inclua testes para mudanças de comportamento e não envie tokens, credenciais ou dados pessoais.

### Metodologia de desenvolvimento

O exercício favorece mudanças pequenas e incrementais: preservar o comportamento esperado, rejeitar entradas inválidas, isolar as regras da partida e acrescentar testes conforme a lógica evolui.

## Métricas de Engenharia

<div align="center">
  <img src="https://img.shields.io/github/stars/RMBarros-Dev/Jogo-da-Adivinha-o?style=flat-square&label=stars" alt="Estrelas no GitHub" />
  <img src="https://img.shields.io/github/forks/RMBarros-Dev/Jogo-da-Adivinha-o?style=flat-square&label=forks" alt="Forks no GitHub" />
  <img src="https://img.shields.io/github/issues/RMBarros-Dev/Jogo-da-Adivinha-o?style=flat-square&label=issues%20abertas" alt="Issues abertas" />
  <img src="https://img.shields.io/badge/runtime-.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10" />
</div>

<!-- REPOSITORY_METRICS_START -->
### Distribuição de linguagens (GitHub Linguist)

![Distribuição de linguagens do repositório](assets/metrics/repository-languages.svg)

| Linguagem | Bytes de código | Participação |
|---|---:|---:|
| C# | 7,445 | 100.00% |

_Total de bytes de código contabilizados: 7,445. Atualizado em: 2026-12-04 05:12 UTC._

<!-- REPOSITORY_METRICS_END -->

### Verificação técnica

| Dimensão | Evidência implementada | Limite da medição |
|---|---|---|
| Runtime / linguagem | C# com .NET 10 | Confirmado pela documentação e referência ao projeto. |
| Arquitetura | Ponto de entrada do console separado das regras da classe Partida | Aplicação educacional pequena; não se declara camada de serviços ou persistência. |
| Testes automatizados | Projeto .NET de testes separado; injeção determinística de Random | Executar com dotnet test; percentual de cobertura não publicado. |
| CI | [Workflow de CI](.github/workflows/ci.yml) | Resultado atual indicado pelo badge acima. |
| Análise estática de segurança | [Workflow CodeQL](.github/workflows/codeql.yml) | Execução do workflow não equivale a certificação de segurança. |
| Persistência / implantação | Sem armazenamento persistente ou implantação de produção | Não aplicável a este exercício de console. |

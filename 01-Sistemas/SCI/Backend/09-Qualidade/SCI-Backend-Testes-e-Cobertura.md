---
type: quality
aliases:
  - "SCI Backend — testes e cobertura"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
sources:
  - tests/SCI.Integration.Tests
  - tests/SCI.Tests.Helpers
  - tests/SCI.Application.Tests
  - SCI.sln
  - tests/SCI.Api.Tests
---
# SCI Backend — testes e cobertura

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Registrar o que existe de testes automatizados e o que não existe.

## Evidências
- Listagem de `tests/*`, contagem de `[Fact]`/`[Theory]`, `SCI.sln`, `*.csproj` de testes. **Testes não foram executados.**

## Informações confirmadas
- ✅ Projetos de teste com `.csproj`: `SCI.Integration.Tests` (xUnit, Shouldly, `Microsoft.AspNetCore.Mvc.Testing`, coverlet; referencia `SCI.Api`, CQRS, Data, Projections e `SCI.Tests.Helpers`) e `SCI.Tests.Helpers`. Ambos estão na solução.
- ✅ Total: **17** métodos `[Fact]`/`[Theory]` versionados em `266ff56c`, mais 1 em arquivo não versionado (eram 11 contando o não versionado em `29989114` e 7 em `8e3c8648`).
  - Integração (`tests/SCI.Integration.Tests`): `FluxoCriarUnidadeTests`, `FluxoAtualizarUnidadeTests`, `FluxoDesabilitarUnidadeTests`, `FluxoAtualizarRevisoesTests` (comandos de unidade), `ProcessoAdmissibilidadeQueryTests`, `RevisorPipQueryTests` (consultas) e **`DataSecurity/SecurityIdTests`** (7, desde `266ff56c`: token determinístico para o mesmo id, tokens distintos para ids distintos, mesma chave em instâncias diferentes, serialização JSON, concorrência, adulteração e chave diferente). Os testes de `SecurityId` são unitários de fato (sem banco), embora estejam no projeto de integração.
  - Unitário (`tests/SCI.Application.Tests/UseCases`): `DesvincularDiligenciaMatrizHandlerTests` (1; arquivo ainda não versionado), `CriarDenunciaHandlerTests` (1) e `TratarDemandaHandlerTests` (1 `Theory` com 5 casos), os dois últimos versionados desde `29989114`.
  - API: `tests/SCI.Api.Tests/Controllers/DenunciaControllerTests.cs` (2).
- ⚠️ `SCI.Application.Tests` e `SCI.Api.Tests` **não têm `.csproj`** e não estão na solução: os testes novos estão versionados, mas não são executáveis como estão (🔶 `TratarDemandaHandlerTests` referencia `SCI.Domain.Tests.Stubs`, que também não tem projeto).
- ✅ As pastas `SCI.BCadastro.Client.Tests`, `SCI.Domain.Tests`, `SCI.GED.Tests`, `SCI.Infrastructure.Integration.Tests`, `SCI.Infrastructure.Projections.Tests` e `SCI.ParticipaDF.Client.Tests` não têm `.cs` nem `.csproj` (apenas artefatos de build).
- ✅ A API expõe `public partial class Program` para os testes de integração (`WebApplicationFactory`).

## Inferências e limitações
- 🔶 Cobertura estimada **muito baixa** para a lógica de domínio (regras de admissibilidade, PIP, assinatura e encaminhamento sem teste). As funcionalidades de `266ff56c` — duplicidade de demandas, diligência com vários envolvidos, autenticação interna e `denuncia-recepcionada` — **não têm teste** versionado.
- ❓ Não verifiquei se os testes de integração precisam de banco/RabbitMQ (`appsettings.Tests.json` não lido) nem se passam.
- Há ainda testes no `Legacy/` (`APITests`), não analisados.

## Relacionamentos
- [[01-Sistemas/SCI/Backend/09-Qualidade/SCI-Backend-Debitos-Tecnicos|Débitos técnicos]] · [[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Unidade-e-Configuracao|Unidade e configuração]]

## Pendências e próximo passo
- Executar a suíte localmente e registrar o resultado; decidir o destino de `SCI.Application.Tests`.

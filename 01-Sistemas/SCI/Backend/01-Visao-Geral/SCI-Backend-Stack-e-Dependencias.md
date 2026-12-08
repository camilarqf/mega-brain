---
type: reference
aliases:
  - "SCI Backend — stack e dependências"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
sources:
  - Directory.Packages.props
  - global.json
  - SCI.sln
  - src/SCI.Api/SCI.Api.csproj
  - src/SCI.Api/Program.cs
  - .docker/Dockerfile
  - SCI.S3.Client
  - src/SCI.Api/appsettings.json
---
# SCI Backend — stack e dependências

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Registrar linguagem, framework, bibliotecas e projetos da solução.

## Evidências
- `src/SCI.Api/SCI.Api.csproj` e `src/SCI.Domain/*.csproj`: `TargetFramework` = `net10.0`. `global.json`: SDK `10.0.203`. `Directory.Packages.props`: gerenciamento central de versões.
- `src/SCI.Api/Program.cs`: composição da aplicação.

## Informações confirmadas
- ✅ **Plataforma**: C#, ASP.NET Core, .NET 10 (EF Core SQL Server `10.0.5`).
- ✅ **Padrões e bibliotecas** (versões de `Directory.Packages.props`): MediatR `12.5.0`, FluentValidation `11.11.0`, Dapper `2.1.72` (leitura), Swashbuckle `10.2.3`, Serilog (`Serilog.AspNetCore 10.0.0`, sink Grafana Loki), OpenTelemetry com exportador Prometheus, Polly (políticas de HTTP nos clientes), `Microsoft.FeatureManagement`, `QRCoder` (QR Code nos documentos), `CGDF.DotNet.SDK.PubSub 5.2.246` (RabbitMQ), `Minio 4.0.7` (cliente S3).
- ✅ **Persistência**: SQL Server; dois `DbContext` (`DefaultDbContext`, `EventStoreDbContext`) mais leitura via Dapper — [[01-Sistemas/SCI/Backend/02-Dominio/SCI-Backend-Banco-e-Migrations|Banco e migrations]].
- ✅ **Solução** (`SCI.sln`): `SCI.Api`, `SCI.Application`, `SCI.Domain`, `SCI.Infrastructure.{CQRS,Data,Projections,Services}`, `SCI.IntegrationServices`, `SCI.GED`, `SCI.Templates`, `SCI.DefaultHttpClient`, clientes `SCI.ParticipaDF.Client`, `SCI.BCadastro.Client`, `SCI.HtmlToPdf.Client`, `SCI.S3.Client` (novo; pasta na raiz do repositório, copiada no `Dockerfile`); testes `SCI.Integration.Tests` e `SCI.Tests.Helpers`. Detalhe de camadas: [[01-Sistemas/SCI/Backend/01-Visao-Geral/SCI-Backend-Arquitetura-CQRS-e-Event-Sourcing|Arquitetura]].
- ✅ **Health e métricas**: `GET /health` (SQL Server, RabbitMQ, armazenamento compartilhado, logger) e endpoint de scraping Prometheus.
- ✅ **Contêiner e deploy**: `.docker/Dockerfile`, `.docker/inject-docker-secrets-entrypoint.sh`, `.jenkins-pipelines/{deployment.params,prod.env,sandbox.env,staging.env,treinamento.env}.yml` (conteúdo dos `.env.yml` **não lido**).
- ✅ **Ambiente de Treinamento** (desde `266ff56c`): `appsettings.Treinamento.json` e uma região `Treinamento` em `deployment.params.yml` (cluster de produção, 2 réplicas, volume próprio, segredos próprios para banco, RabbitMQ, S3, `SecurityId`, JWT e BCadastro; só nomes registrados).
- ✅ **Encerramento gracioso** (desde `266ff56c`): `HostOptions.ShutdownTimeout` de 30 s e espera de 2 s em `ApplicationStopping` para drenar o tráfego do proxy reverso.
- ✅ **Feature flags** (`FeatureManagement`): `Support.GenerateDatabase` e `Pip.Criar`, ambas `false` em `appsettings.json`; `Support.UseInternalAuthentication` (desde `266ff56c`) ligada em Development, Homolog e Treinamento e desligada em Production ([[01-Sistemas/SCI/Backend/08-Seguranca/SCI-Backend-Seguranca-e-Autorizacao|Segurança]]).
- ✅ **Seções de configuração** (somente nomes de chaves): `ConnectionStrings`, `DefaultDatabaseSettings`, `ReadModelDatabaseSettings`, `JwtSettings`, `HtmlToPdfClientSettings`, `ParticipaDFClientSettings`, `BCadastroClientSettings`, `S3ClientSettings`, `GEDSettings`, `FeatureManagement`, `RabbitMqPubSubSettings`, `DataSecuritySettings`, `LoggerSettings`.

## Inferências e limitações
- ⚠️ **Conflito de documentação**: o `LEVANTAMENTO_TECNICO.md` (não versionado) cita .NET 8 e EF Core 8.0.8; o código atual usa .NET 10 e EF Core 10.0.5. Prevalece o código.
- Existem dois projetos de cliente HTML→PDF: `src/SCI.HtmlToPdf.Client` (na solução e usado em `Program.cs`) e `src/SCI.HtmlToPdfClient` (fora da solução). ✅ Os dois arquivos `Services/HtmlToPdfApiClient.cs` são idênticos (diff vazio): duplicata, sem uso encontrado do segundo.
- `Legacy/` tem outra solução (`backend_cgdf.sln`), não analisada.
- Valores de configuração e `appsettings*.json` não foram reproduzidos.

## Relacionamentos
- [[01-Sistemas/SCI/Backend/09-Qualidade/SCI-Backend-Debitos-Tecnicos|Débitos técnicos]] · [[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracoes-Externas|Integrações externas]]

## Pendências e próximo passo
- Confirmar o papel de `src/SCI.HtmlToPdfClient` e de `Legacy/`.

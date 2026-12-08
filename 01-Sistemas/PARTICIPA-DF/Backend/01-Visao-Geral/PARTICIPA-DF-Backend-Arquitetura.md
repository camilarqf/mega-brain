---
type: architecture
aliases:
  - "Arquitetura do backend"
system: PARTICIPA-DF
repository: participa-df-backend
status: confirmado
coverage: parcial
analyzed_commit: ff967e8211b0ef5867f0a965e362697c19272797
created: 2026-10-18
updated: 2026-12-08
sources:
  - src/OuvDF.Api/Program.cs
  - src/OuvDF.Api/Startup.cs
  - src/OuvDF.Api/Controllers/OuvDFBaseController.cs
  - src/OuvDF.Api/Filters
  - src/OuvDF.Api/Middlewares
  - src/OuvDF.Shared/JobManager
  - src/OuvDF.IntegrationServices/Consumers
  - src/OuvDF.S3.Client
  - src/OuvDF.Shared/Infra/Services/Logging/Extensions/SerilogExtensions.cs
  - src/OuvDF.Templates/Views
---

# Arquitetura do backend

Voltar: [[01-Sistemas/PARTICIPA-DF/Backend/PARTICIPA-DF-Backend-Index|Índice do Backend]] · Relacionado: [[01-Sistemas/PARTICIPA-DF/Backend/01-Visao-Geral/PARTICIPA-DF-Backend-Stack-e-Dependencias|Stack]], [[01-Sistemas/PARTICIPA-DF/Backend/05-Fluxos/PARTICIPA-DF-Backend-Workflows-e-Consumidores|Workflows-e-Consumidores]], [[01-Sistemas/PARTICIPA-DF/Backend/03-Modulos/PARTICIPA-DF-Backend-Jobs-Agendados|Jobs-Agendados]]

## Objetivo
Descrever a estrutura em camadas e os padrões do backend: host, serviços de domínio, mediação de comandos e persistência.

## Evidências
`src/OuvDF.Api/Startup.cs` (`ConfigureServices` e `Configure`), `Program.cs`, `Controllers/OuvDFBaseController.cs`, `Filters/`, `Middlewares/`, estrutura de pastas dos projetos. Commit `4901ad5`.

## Informações confirmadas

### Estrutura
```mermaid
flowchart TD
    A[OuvDF.Api<br/>host, controllers, filtros] --> O[OuvDF.ServicoOuvidoria]
    A --> S[OuvDF.ServicoInformacaoCidadao]
    A --> H[OuvDF.Shared]
    O --> H
    S --> H
    O --> T[OuvDF.Templates]
    S --> T
    O --> I[OuvDF.Iza.Client]
    H --> M[OuvDF.MailService.Client]
    A --> P[OuvDF.PeoplesCheck.Client]
    A --> N[OuvDF.IntegrationServices<br/>consumidores de eventos]
    N --> O
    N --> B[OuvDF.S3.Client]
    O --> B
    A --> B
```
*Atualizado em 2026-10-23 (`820666c`): `IntegrationServices` passou a depender de `ServicoOuvidoria` (antes era o contrário) e a existir como projeto de consumidores; `S3.Client` é novo. Versão anterior do diagrama (commit `4901ad5`): `ServicoOuvidoria` → `IntegrationServices`, sem `S3.Client`.*
- ✅ Cada serviço (`ServicoOuvidoria`, `ServicoInformacaoCidadao`) e o `Shared` repetem as pastas `Domain/` (Commands, Entities, Enums, Events), `Infra/` (Queries, Config/Maps; `Repositories` e `Services` quando existem), `Config/Settings` e `Jobs/`.
- ✅ A `OuvDF.Api` contém só o host: controllers por área (`Controllers/ServicoOuvidoria`, `ServicoInformacaoCidadao`, `Shared`), filtros, middlewares, health checks e templates HTML de e-mail.

### Mediação por comandos (estilo CQRS)
- ✅ Controllers enviam objetos de comando/consulta pelo MediatR; `OuvDFBaseController.ProcessCommand` devolve `400` com `Notifications` (Flunt) se `!command.IsValid`, senão `200` com `command.Response`.
- ✅ Consultas também são comandos: ex.: `ConsultarManifestacoesVencidas` com `ConsultarManifestacoesVencidasHandler : CommandHandler<…>` em `Infra/Queries`.
- ✅ MediatR registra handlers dos 4 assemblies: Api, `OuvDF.Shared`, `OuvDF.ServicoOuvidoria`, `OuvDF.ServicoInformacaoCidadao`. Os consumidores de `OuvDF.IntegrationServices` não são handlers MediatR: são `IIntegrationEventHandler<T>` do SDK PubSub e enviam comandos pelo `IMediator`.
- ✅ Casos de uso longos são **workflows** de passos (`PipelineBehaviorWorkflow`, `AddStep<...>`): ver [[01-Sistemas/PARTICIPA-DF/Backend/05-Fluxos/PARTICIPA-DF-Backend-Workflows-e-Consumidores|Workflows-e-Consumidores]].
- ✅ Políticas via `AddPolicyManagement` (hoje uma: `IsSolicitacaoZeladoria`).

### Persistência
- ✅ NHibernate + FluentNHibernate; `ISessionFactory` singleton, com mapeamentos nos namespaces `OuvDF.Shared.Infra.Config.Maps`, `OuvDF.ServicoInformacaoCidadao.Infra.Config.Maps` e `OuvDF.ServicoOuvidoria.Infra.Config.Maps`.
- ✅ Cache distribuído em SQL Server (tabela `TB_DISTRIBUTED_CACHE`, esquema `dbo`, limpeza a cada 5 min).
- ✅ O filtro de resultado `DisposeConnection` fecha e descarta a `ISession` após cada resposta (registrado em `AddMvc`).

### Pipeline HTTP (`Configure`)
`UseRouting` → `UseGlobalExceptionHandler` → `UseCors("CorsPolicy")` → `UseAuthentication` → `UseAuthorization` → `UseRequestLocalization` (pt-BR) → endpoints: `MapControllers`, `/healthcheck` e o hub SignalR `/notification-auth`.

### Filtros e tratamento de erro
| Componente | Função verificada | Uso verificado |
|---|---|---|
| `ValidateCommandFilter` | registrado como filtro global em `AddMvc` | classe fora do repositório (SDK, 🔶) |
| `DisposeConnection` | fecha a sessão NHibernate | global em `AddMvc` ✅ |
| `LogAudit` | grava `GravarLogAuditoria` com payload, operação, rota e usuário | atributo em ações (ex.: `PedidoController`, `FeriadoController`) ✅ |
| `ValidateTokenFilter` | recusa (`401`) token presente em `TokenCancelado` | sem uso em `OuvDF.Api` fora de `Filters/` (🔶) |
| `ExceptionHandlingFilter` | loga com código de rastreio e mascara campos sensíveis (senhas, relato) | sem uso em `OuvDF.Api` fora de `Filters/` (🔶) |
| ~~`ExceptionHandlingMiddleware`~~ | `500` com código de rastreio | ✅ **removido** em 2026-11 (`76698a85`); não estava no pipeline. O tratamento ativo é `UseGlobalExceptionHandler` (`Middlewares/ExceptionHandlerExtensions.cs`) |

### Recursos transversais
- ✅ Logs: Serilog com Console e Grafana Loki; rótulos `appName` e `environment` vêm de `LoggerSettings`. Desde 2026-11 (`76698a85`) a configuração fica em `OuvDF.Shared` (`ConfigureSerilogGrafanaWrapper`, chamado por `Program.cs`), com filtros na seção `Serilog` do `appsettings.json` (detalhes em [[01-Sistemas/PARTICIPA-DF/Backend/07-Integracoes/PARTICIPA-DF-Backend-Integracoes-Externas|Integrações externas]]). Também foram removidas as classes sem uso `Config/Logging/SerilogConfiguration` e `SerilogExtensions` da Api.
- ✅ Templates de PDF (`OuvDF.Templates/Views`): desde `02ac29a4` horários em 24h (`HH:mm:ss`) nos PDFs de manifestação e pedido; `6b51ba4c` formatou a data de abertura e os valores de atributos de data/data-hora.
- ✅ Health checks: SQL Server, `LocalStorage` (Degraded), `SharedStorage` (Unhealthy), `MailService` (Degraded), `RabbitMQ` (Degraded).
- ✅ Tempo da aplicação: `IApplicationDateTime` singleton, configurável por `ApplicationDateTime`; `Startup` registra aviso se difere de `DateTime.Now`.
- ✅ Eventos de integração: `ConfigurePubSub` com consumidores de fila.
- ✅ Jobs: contrato `IJob` (`Name`, `Execute`) e `AddJob<T>`; execução por endpoint ([[01-Sistemas/PARTICIPA-DF/Backend/03-Modulos/PARTICIPA-DF-Backend-Jobs-Agendados|Jobs-Agendados]]).
- ✅ JSON: Newtonsoft com `DefaultContractResolver`, cultura pt-BR, ignorando nulos.

## Inferências e limitações
- 🔶 CORS: a política lê `CorsOrigins`, divide em lista, mas aplica `AllowAnyOrigin` (a lista `origins` não é usada). Vai para débitos técnicos (lote 8).
- ❓ Autenticação: `UseCgdfSecurity(securityKey)` e `AddJwtSecurity` vêm do SDK; o fluxo detalhado fica para o lote 2.
- Camadas não seguem estritamente arquitetura hexagonal; não há decisão arquitetural registrada (`decision`) por falta de evidência.

## Relacionamentos
- [[01-Sistemas/PARTICIPA-DF/Backend/01-Visao-Geral/PARTICIPA-DF-Backend-Perfis-e-Ambientes|Perfis-e-Ambientes]] · [[01-Sistemas/PARTICIPA-DF/Backend/01-Visao-Geral/PARTICIPA-DF-Backend-Glossario|Glossário]]

## Pendências e próximo passo
- Lote 2: segurança (JWT, `[Authorize]`, perfis) e usuários.
- Confirmar quais filtros de erro estão realmente ativos (buscar usos fora de `OuvDF.Api`). ✅ Parcialmente resolvido em 2026-12-08: `ExceptionHandlingMiddleware` foi removido; restam `ValidateTokenFilter` e `ExceptionHandlingFilter` (busca em `src` no `ff967e8` não acha uso fora da própria classe).

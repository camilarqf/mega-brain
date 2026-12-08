---
type: flow
aliases:
  - "Workflows e consumidores de eventos"
system: PARTICIPA-DF
repository: participa-df-backend
status: confirmado
coverage: parcial
analyzed_commit: ff967e8211b0ef5867f0a965e362697c19272797
created: 2026-10-18
updated: 2026-12-08
tags:
  - mensageria
sources:
  - src/OuvDF.Api/Startup.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/RegistrarManifestacao/RegistrarManifestacaoWorkflow.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/ReclassificarManifestacao/ReclassificarManifestacaoWorkflow.cs
  - src/OuvDF.ServicoInformacaoCidadao/Domain/Commands/VincularPedidoSei/VincularPedidoSeiWorkflow.cs
  - src/OuvDF.IntegrationServices/Consumers
  - src/OuvDF.ServicoOuvidoria/Domain/EventHandlers/ManifestacaoTramitadaEventHandler.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/ExportarDadosDenuncia
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/ReclassificarManifestacao/Steps/CriarTramite.cs
---

# Workflows e consumidores de eventos

Voltar: [[01-Sistemas/PARTICIPA-DF/Backend/PARTICIPA-DF-Backend-Index|Índice do Backend]] · Relacionado: [[01-Sistemas/PARTICIPA-DF/Backend/01-Visao-Geral/PARTICIPA-DF-Backend-Arquitetura|Arquitetura]], [[01-Sistemas/PARTICIPA-DF/Backend/03-Modulos/PARTICIPA-DF-Backend-Jobs-Agendados|Jobs-Agendados]]

## Objetivo
Servir de índice dos casos de uso orquestrados por passos (workflows) e dos eventos de mensageria consumidos. O detalhe de cada fluxo de negócio fica nos lotes 4 e 5.

## Evidências
Registros `AddWorkFlow<…>` e `ConfigurePubSub(...).AddConsumer<…>` em `Startup.ConfigureServices`; classes dos workflows e dos consumidores em `sources`. Commit `4901ad5`; seção de consumidores atualizada até `820666c` (2026-10-23) e `ff967e8` (2026-12-08).

## Informações confirmadas

### Workflows registrados (12)
| Workflow | Módulo | Passos |
|---|---|---|
| `RegistrarManifestacaoWorkflow` | Ouvidoria | ✅ Validar → RecuperarDadosIA → RecuperarDadosBd → BloquearSolicitacaoZeladoria → ValidarIdentificacao → CriarManifestacao → AtualizarPrazos → AdicionarArquivos → AdicionarAtributosComplementares → RecuperarDadosLocalFatoBd → GravarManifestacao → GravarMetadadosManifestacao → NotificarManifestante → GravarArquivos → Finalizar |
| `RegistrarManifestacaoOperadorWorkflow` | Ouvidoria | ❓ passos não lidos |
| `RegistrarManifestacaoIntegradaWorkflow` | Ouvidoria | ❓ passos não lidos |
| `ReclassificarManifestacaoWorkflow` | Ouvidoria | ✅ Validar → RecuperarDadosBd → ValidarPermissao → RecuperarDadosReclassificacaoParcial → RecuperarDadosReclassificacaoIntegral → CriarReclassificacao → AdicionarAtributosComplementares → CriarTramite → PersistirDadosBd → NotificarManifestante |
| `ConsultarModeloAssuntoIAWorkflow` | Ouvidoria | ❓ passos não lidos |
| `ConsultarPorTermoWorkflowSO` | Ouvidoria | ❓ passos não lidos |
| `ExportarManifestacoesCsvCaixaEntradaWorkFlow` | Ouvidoria | ❓ passos não lidos |
| `RegistrarPedidoAutorWorkflow` | SIC | ❓ passos não lidos |
| `RegistrarPedidoOperadorWorkflow` | SIC | ❓ passos não lidos |
| `VincularPedidoSeiWorkflow` | SIC | ✅ Setup → RecuperarDadosBd → CriarProcessoSei → GerarPedidoPDFSei → CriarDocumento → NotificarSolicitante |
| `ConsultarPorTermoWorkflowSIC` | SIC | ❓ passos não lidos |
| `ExportarPedidosCsvCaixaEntradaWorkFlow` | SIC | ❓ passos não lidos |

- ✅ Existe também a classe `ExportarPedidosCaixaEntradaWorkFlow` (pasta `Pdf`) **sem** `AddWorkFlow` em `Startup` (🔶 workflow não ativo ou registrado de outra forma).
- ✅ `VincularPedidoSeiRequest` tem um `IRequestExceptionHandler` registrado (`ExceptionHandler`).

### Consumidores de eventos (RabbitMQ via `CGDF.DotNet.SDK.PubSub`)
*Atualizado em 2026-10-23 (`820666c`); a versão do commit `4901ad5` está em "Histórico".*

| Fila / tópico | Consumidor (`OuvDF.IntegrationServices/Consumers`) | Efeito |
|---|---|---|
| `denuncia-criada` | `DenunciaCriadaConsumer` | ✅ envia `ExportarDadosDenuncia` (PDF do relatório e anexos no bucket S3) e, se houver resultado, publica `denuncia-registrada` |
| `denuncia-aceita` | `DenunciaAceitaConsumer` | ✅ envia `RemoverBloqueioExterno` (justificativa "Denúncia aceita no SCI (identificador da demanda)", desde `8ea9bad8`) e remove os objetos do prefixo `{DenunciaId}/` |
| `denuncia-recusada` | `DenunciaRecusadaConsumer` | ✅ envia `RemoverBloqueioExterno` com o `MotivoRecusa` e remove os objetos do prefixo `{DenunciaId}/` |

- ✅ Configuração de consumo: `RabbitMqPubSubSettings.ConsumerSettings` (`MaxProcessingAttempts`, `PrefetchCount`); health check `RabbitMQ`.
- 🔶 `Id` da denúncia é tratado como `Id` de manifestação (`Manifestacao = new CommandID<long>(DenunciaId)`).
- ✅ O produtor de `denuncia-criada` é o `ManifestacaoTramitadaEventHandler` (evento de domínio `ManifestacaoTramitadaEvent`). Desde 2026-11 dispara para qualquer destino que saia da COACI, e o passo `CriarTramite` da reclassificação também publica os eventos de domínio (`7a76a698`); regra completa em [[01-Sistemas/PARTICIPA-DF/Backend/07-Integracoes/PARTICIPA-DF-Backend-Integracoes-Externas|Integrações externas]].
- ✅ Em `ff967e8` não há consumidor de `denuncia-recepcionada` (tentativas `da906a53` e `649dbf53` revertidas).

```mermaid
flowchart LR
    T[ManifestacaoTramitadaEventHandler<br/>sai da COACI] -- denuncia-criada --> K[DenunciaCriadaConsumer]
    K --> E[ExportarDadosDenuncia]
    E --> S[(Bucket S3)]
    K -- denuncia-registrada --> X[SCI 🔶]
    X -- denuncia-aceita --> A[DenunciaAceitaConsumer]
    X -- denuncia-recusada --> Z[DenunciaRecusadaConsumer]
    A --> R[RemoverBloqueioExterno]
    Z --> R
    A -- apaga prefixo --> S
    Z -- apaga prefixo --> S
    R --> M[(Manifestação)]
```
Detalhes do S3 e do contrato: [[01-Sistemas/PARTICIPA-DF/Backend/07-Integracoes/PARTICIPA-DF-Backend-Integracoes-Externas|Integrações externas]].

## Inferências e limitações
- 🔶 Quem publica `denuncia-aceita` e `denuncia-recusada` não está no código; provavelmente o `SCI` (ver [[Mapa-de-Integracoes|Mapa]]).
- 🔶 Desbloqueio antes da limpeza do bucket e sem tratamento de erro nos consumidores (débito novo).
- 🔶 Nenhum código do repositório envia `AplicarBloqueioExterno`; no fluxo acima a manifestação não é bloqueada ao enviar `denuncia-registrada` (ver [[01-Sistemas/PARTICIPA-DF/Backend/03-Modulos/PARTICIPA-DF-Backend-Modulo-Atribuicao-e-Bloqueio-Externo|Atribuicao-e-Bloqueio-Externo]]).
- 🔶 Pelo nome, `BloquearSolicitacaoZeladoria` impede o registro de certas solicitações; regra não lida.

## Relacionamentos
- [[01-Sistemas/PARTICIPA-DF/Backend/01-Visao-Geral/PARTICIPA-DF-Backend-Glossario|Glossário]]

## Pendências e próximo passo
- Lotes 4 e 5: ler os passos dos workflows marcados ❓ e criar notas de fluxo.
- ✅ Resolvido em 2026-10-23 (`820666c`): `DenunciaRecusadaConsumer` lido e integração registrada.

## Histórico
### 2026-12-08: justificativa do aceite (commit `820666c`)
- `DenunciaAceitaConsumer` usava "Denúncia aceita pela COACI ({IdentificadorProcessual})"; o produtor só disparava para destino do tipo unidade de ouvidoria.

### 2026-10-23: consumidores do commit `4901ad5`
- `DenunciaAceitaConsumer` ficava em `OuvDF.ServicoOuvidoria/Domain/EventHandlers` e só enviava `RemoverBloqueioExterno`; `DenunciaRecusadaConsumer` constava como "não lido"; não havia `DenunciaCriadaConsumer` nem armazenamento de objetos.

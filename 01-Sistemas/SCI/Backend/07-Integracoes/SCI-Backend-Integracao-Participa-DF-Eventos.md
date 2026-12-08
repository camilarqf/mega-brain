---
type: integration
aliases:
  - "Integração SCI ⇄ PARTICIPA-DF por eventos (RabbitMQ)"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
consumer: SCI
provider: RabbitMQ
tags:
  - mensageria
sources:
  - src/SCI.Api/Program.cs
  - src/SCI.IntegrationServices/EventConsumers/DenunciaRegistradaConsumer.cs
  - src/SCI.IntegrationServices/EventConsumers/DemandaCriadaPorDenunciaConsumer.cs
  - src/SCI.Application/UseCases/GestaoIntegracao
  - src/SCI.Application/IntegrationEvents
  - src/SCI.Application/EventHandlers/DenunciaAceitaEventHandler.cs
  - src/SCI.Application/EventHandlers/DenunciaRecusadaEventHandler.cs
  - src/SCI.Api/HealthChecks/RabbitMqHealthCheck.cs
---
# Integração SCI ⇄ PARTICIPA-DF por eventos (RabbitMQ)

Voltar: [[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracoes-Externas|Integrações externas do SCI Backend]]

## Visão geral
| Consumidor | Provedor | Tecnologia | Contrato | Direção |
|---|---|---|---|---|
| `SCI` | `RabbitMQ` (broker) | `CGDF.DotNet.SDK.PubSub` | canal `denuncia-registrada` → `DenunciaRegistrada` | entrada (consome) |
| `SCI` | `RabbitMQ` (broker) | idem | canais `denuncia-aceita` → `DenunciaAceita` e `denuncia-recusada` → `DenunciaRecusada` | saída (publica) |
| `SCI` | `RabbitMQ` (broker) | idem | canal `denuncia-recepcionada` → `DenunciaRecepcionada` (desde `266ff56c`) | saída (publica); consumidor ❓ |
| `SCI` | `RabbitMQ` (broker) | idem | canal `demanda-criada-por-denuncia` → `DemandaCriadaPorDenuncia` | **interno**: o SCI publica e consome o próprio evento (cópia de anexos) |

Contraparte 🔶: `PARTICIPA-DF` (publica `denuncia-registrada`; consome `denuncia-aceita` e `denuncia-recusada`). Quem consome `denuncia-recepcionada` não está identificado: o cofre do `PARTICIPA-DF` (analisado antes de `266ff56c`) não registra esse canal.

## Evidências
- `Program.cs`: `ConfigurePubSub(...).AddConsumer<DenunciaRegistradaConsumer, DenunciaRegistrada>("denuncia-registrada").AddConsumer<DemandaCriadaPorDenunciaConsumer, DemandaCriadaPorDenuncia>("demanda-criada-por-denuncia")`. O canal de `DenunciaRegistrada` chegou a ser registrado como `denuncia-criada` e foi corrigido para `denuncia-registrada` em `c1daff1b` (2026-10-23).
- `IntegrationEvents/{DenunciaRegistrada,DenunciaAceita,DenunciaRecusada}.cs`: `Producer = "sci"`, `EventVersion = 1`, `ChannelName` do canal; `CorrelationId` e `EventId` novos por publicação.
- Configuração `RabbitMqPubSubSettings`: `ConnectionStringName`, `ClientProvidedName`, `ExchangeName`, `ConsumerSettings` (valores não lidos).

## Informações confirmadas
- ✅ **Payloads**: `DenunciaRegistrada` {`DenunciaId` (long), `UnidadeOrigemId`, `UnidadeDestinoId`, `ProtocoloRelacionado?`, `Identificada`, `ArquivoReferencia` (relatório da manifestação), `Anexos[]` (nomes de arquivo)}; `DemandaCriadaPorDenuncia` {`DemandaId`, `DenunciaId`, `Usuario`}; `DenunciaAceita` {`DenunciaId`, `Usuario`, `IdentificadorProcessual`, `IdentificadorDemanda?`}; `DenunciaRecepcionada` {`DenunciaOrigemId` (id no `PARTICIPA-DF`), `DenunciaDestinoId` (id da denúncia criada no SCI)}; `DenunciaRecusada` {`DenunciaId`, `Usuario?`, `IdentificadorProcessual?`, `MotivoRecusa`}.
- ✅ **Consumo** (`DenunciaRegistradaConsumer`): idempotência por `DenunciaId` (ignora duplicata); resolve a unidade pelo vínculo `PARTICIPA_DF`; sem vínculo → publica `denuncia-recusada` com motivo fixo; com vínculo → `CriarDenunciaCommand`, com `ArquivoReferencia` + `Anexos` reduzidos aos nomes de arquivo (sem diretório).
- ✅ **Consumo de `demanda-criada-por-denuncia`** (`DemandaCriadaPorDenunciaConsumer`): carrega demanda e denúncia, baixa cada anexo no S3 ([[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracao-S3-Anexos-de-Denuncia|integração S3]]) e o anexa à demanda; anexo com o mesmo nome já copiado e não excluído é ignorado.
- ✅ **Publicação** (vigente em `266ff56c`):
  - `denuncia-recepcionada`: pelo `DenunciaRegistradaConsumer`, logo depois de `CriarDenunciaCommand` (commit `d211f385`).
  - `denuncia-recusada`: pelo `DenunciaRecusadaEventHandler` ao recusar, ou pelo consumidor quando a unidade não tem vínculo.
  - `demanda-criada-por-denuncia`: pelo `CriarDemandaPorDenunciaHandler`, depois de gravar a demanda (acionado pelo `DenunciaAceitaEventHandler`).
  - `denuncia-aceita`: **pelo `DemandaCriadaPorDenunciaConsumer`, depois de copiar os anexos e gravar**, com o identificador da demanda (commits `26cc02ca`, `ec4d5620`).
- Histórico: até `29989114`, `denuncia-aceita` era publicado pelo `DenunciaAceitaEventHandler` no aceite, antes da criação da demanda e da cópia dos anexos.
- ✅ **Correspondência com o outro lado**: o [[01-Sistemas/PARTICIPA-DF/Backend/07-Integracoes/PARTICIPA-DF-Backend-Integracoes-Externas|backend do PARTICIPA-DF]] documenta (commit `4901ad5`) os mesmos três canais com os papéis inversos. O SCI é, portanto, a contraparte antes não identificada ("COACI/sistema correcional").
- ✅ **Health check**: `RabbitMqHealthCheck` verifica a conexão/canal no `/health`.

## Falhas e dependências
- 🔶 Se `CriarDenunciaCommand` lançar exceção no consumidor, o comportamento de reentrega depende do SDK (`ConsumerSettings` não lidos).
- ✅ Recusa por ausência de vínculo é a única falha de negócio tratada explicitamente.
- Dependência: broker RabbitMQ acessível; unidade com vínculo `PARTICIPA_DF` cadastrado.

## Inferências e limitações
- ✅ **Resolvido do lado do SCI em 2026-12-08 (`266ff56c`)**: o SCI agora publica `denuncia-aceita` só **depois** de copiar os anexos, então a remoção dos objetos pelo `PARTICIPA-DF` ao receber o aceite (segundo o cofre; não relida no código) não concorre mais com a cópia. Antes (`29989114`), a cópia acontecia depois do aviso.
- 🔶 Se a cópia falhar (por exemplo, download truncado), `denuncia-aceita` não é publicado até a reentrega bem-sucedida de `demanda-criada-por-denuncia`.
- 🔶 A correspondência foi confirmada por nomes de canal e payload nos dois repositórios; o código do `PARTICIPA-DF` não foi relido nesta análise (apenas a documentação do cofre).
- ❓ Nome do exchange e da fila (valores de configuração).

## Relacionamentos
- [[Mapa-de-Integracoes|Mapa de integrações]] · [[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Denuncia-e-Demanda|Denúncia e Demanda]] · [[01-Sistemas/SCI/Backend/05-Fluxos/SCI-Backend-Fluxo-Denuncia-ate-Admissibilidade|Fluxo]]

## Pendências e próximo passo
- Confirmar com o time o comportamento de reentrega/DLQ.
- Identificar o consumidor de `denuncia-recepcionada` (provavelmente o `PARTICIPA-DF`; reanalisar o repositório dele) e o uso de `IdentificadorDemanda`.

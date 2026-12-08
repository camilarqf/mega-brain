---
type: module
aliases:
  - "SCI Backend — módulo Denúncia e Demanda"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
sources:
  - src/SCI.Domain/GestaoAdmissibilidade/Entities/Denuncia.cs
  - src/SCI.Domain/GestaoAdmissibilidade/Entities/Demanda.cs
  - src/SCI.Application/UseCases/GestaoIntegracao
  - src/SCI.Application/UseCases/CriarDemanda
  - src/SCI.Application/UseCases/TratarDemanda
  - src/SCI.Application/EventHandlers/DemandaTratadaEventHandler.cs
  - src/SCI.IntegrationServices/EventConsumers/DenunciaRegistradaConsumer.cs
  - src/SCI.IntegrationServices/EventConsumers/DemandaCriadaPorDenunciaConsumer.cs
  - src/SCI.Application/EventHandlers/DenunciaAceitaEventHandler.cs
  - src/SCI.Domain/GestaoAdmissibilidade/Rules
  - src/SCI.Domain/Organizacional/Rules/UnidadeAptaParaCriarDemanda.cs
  - src/SCI.Infrastructure.Projections/Queries/Denuncia
  - src/SCI.Api/Controllers/DenunciaController.cs
  - src/SCI.Api/Controllers/DemandaController.cs
  - src/SCI.Application/UseCases/GestaoAdmissibilidade/RelacionarDemanda
  - src/SCI.Application/UseCases/GestaoAdmissibilidade/RemoverDuplicidadeDemanda
  - src/SCI.Domain/GestaoAdmissibilidade/Entities/DemandaRelacionamento.cs
  - src/SCI.Infrastructure.Projections/Queries/Demanda
  - src/SCI.Application/IntegrationEvents
---
# SCI Backend — módulo Denúncia e Demanda

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Documentar a entrada de trabalho no SCI: denúncias recebidas e demandas tratadas.

## Evidências
- Arquivos em `sources`. Símbolos: `Denuncia.Criar/Numerar/Aceitar/Recusar`, `Demanda.Criar/Tratar`, `CriarDenunciaHandler`, `AceitarDenunciaHandler`, `RecusarDenunciaHandler`, `TratarDemandaHandler`, `DemandaTratadaEventHandler`, `Demanda.ConcluirPorDuplicidade/CancelarRelacionamento`, `RelacionarDemandaHandler`, `RemoverDuplicidadeDemandaHandler`, `DenunciaRegistradaConsumer.PublicarDenunciaRecepcionadaAsync`, `DemandaCriadaPorDenunciaConsumer.PublicarDenunciaAceita`.

## Informações confirmadas
### Denúncia
- ✅ Nasce do consumo do evento `denuncia-registrada` ([[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracao-Participa-DF-Eventos|integração]]): `CriarDenunciaHandler` cria `Denuncia` com origem `ParticipaDf`, numera com sequencial + número do vínculo `PARTICIPA_DF` da unidade destino (`Identificador = <prefixo> <vínculo>.<sequencial:D5>/<ano>`) e grava os **anexos** (`AnexoDenuncia`, só o nome do arquivo; o relatório `ArquivoReferencia` e os `Anexos` do evento são reduzidos a `Path.GetFileName`).
- ✅ **Regra**: se já existe denúncia com o mesmo identificador externo, o evento é ignorado (log de aviso).
- ✅ Depois de criar a denúncia, o consumidor publica `denuncia-recepcionada` com `DenunciaOrigemId` (id externo) e `DenunciaDestinoId` (id no SCI) — desde `266ff56c` (commit `d211f385`).
- ✅ **Regra**: se a unidade destino não tem vínculo habilitado no SCI, o consumidor publica `denuncia-recusada` com o motivo "A unidade referenciada na denúncia não está habilitada no SCI" e não cria a denúncia.
- ✅ **Sem status na entidade** (desde `29989114`): a denúncia tem `Analise` (`AnaliseDenuncia`: `Status` Aceita/Recusada, `MotivoRecusa?`, `Usuario`). Sem análise = pendente; nas consultas o filtro trata o id `0` como "pendente".
- ✅ `POST /denuncia/aceitar` e `/recusar` (perfil **ApoioCorrecional**; o `UserIdentity` atual vai no comando):
  - Aceitar exige `DenunciaAptaParaAceite` ("A denúncia já foi analisada." se `Analise` já existe) e `UnidadeAptaParaCriarDemanda` ("Não é possível criar demanda: A unidade não possui configuração de processo ativa." se não há configuração de `ProcessoAdmissibilidade`); `Aceitar(usuario)` cria a análise e dispara `DenunciaAceita`.
  - Recusar chama `Recusar(motivo, usuario)`, que cria a análise recusada e dispara `DenunciaRecusada`. O `RecusarDenunciaHandler` **não** aplica `DenunciaAptaParaAceite` (nem outra regra de "já analisada"), pelo código lido.
- ✅ **Aceite gera demanda**: `DenunciaAceitaEventHandler` envia `CriarDemandaPorDenunciaCommand(denunciaId, usuario)`. O `CriarDemandaPorDenunciaHandler` usa `Demanda.Criar(denuncia, unidade)` (status `CR`, `TipoDemandante` conforme `Identificada`, origem = unidade da denúncia, vínculo à denúncia), numera pelo vínculo padrão da unidade, grava e publica `demanda-criada-por-denuncia` (agora com `Usuario`).
- ✅ **Cópia dos anexos e aviso de aceite**: `DemandaCriadaPorDenunciaConsumer` baixa cada anexo da denúncia no S3 ([[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracao-S3-Anexos-de-Denuncia|integração S3]]), grava no armazenamento do SCI e adiciona `AnexoDemanda` (ignora o que já foi copiado, por nome e não excluído). Depois do `SaveChanges`, **publica `denuncia-aceita`** com `IdentificadorDemanda` (identificador processual da demanda criada) — desde `266ff56c` (commits `26cc02ca`, `ec4d5620`).
- ✅ Consultas: `GET /denuncia/get-all` (filtros por identificador, protocolo, status, período; sempre limitado à unidade do usuário), `GET /denuncia/{id}` (detalhe com status, motivo de recusa e anexos), `GET /denuncia/{denunciaId}/download?nomeArquivo=` (baixa o anexo direto do S3).

### Demanda
- ✅ Criação manual e atualização por ApoioCorrecional/Administrador (`POST/PUT /demanda`), com anexos (`adicionar-anexo`, `remover-anexo`), assunto, descrição, tipo de demandante, período e tipo de agente envolvido; estado inicial manual `AA`.
- ✅ **Demanda vinda de denúncia** nasce `CR` (Criada), com `DocumentoOrigem`, `OrigemDenuncia`, `Assunto` e `Descricao` nulos (agora opcionais no domínio e no banco). Ao atualizar, `ConcluirCadastroSeCompleta` passa `CR → AA` quando `PossuiDadosObrigatorios` (documento de origem, origem da denúncia, assunto, descrição, demandante e tipo de agente definidos).
- ✅ **Tratamento** (`POST /demanda/tratar`, AutoridadeCorrecional): `Demanda.Tratar(relatorId, tipoTratamento)` define o status final — `CPA` (processo de admissibilidade), `CM` (MPTCE) ou `CPAM` (ambos). Regra `DemandaAptaParaTratamento`: só `AA` ou `EA` ("A demanda não está disponível para ser distribuída."); logo, uma demanda em `CR` **não** pode ser tratada até ser completada.
- ✅ Listagem (`GET /demanda/get-all`): o filtro de status aceita **vários** status (`StatusIds`); a view traz `protocoloRelacionadoDenuncia` e usa `LEFT JOIN` em assunto e origem (demandas sem esses campos aparecem).
- ✅ **Relacionamento por duplicidade** (desde `266ff56c`, merge `feature/relacionar-demandas-duplicadas`, ref. 1505):
  - `POST /demanda/relacionar` (**ApoioCorrecional**) recebe `Demanda`, `DemandaRelacionada` (a original), `TipoRelacionamento` (hoje só `Duplicidade = 1`) e `Justificativa` (obrigatória, até 500 caracteres). `Demanda.ConcluirPorDuplicidade` cria um `DemandaRelacionamento`, muda o status para **`CD`** ("Concluída - Duplicidade"), preenche `DataConclusao` e registra o evento `DemandaRelacionada`.
  - Regra `DemandaAptaParaRelacionamento`: as duas demandas são da unidade do usuário; a demanda está em `AA`; não é a própria original; a original não está em `CD`; a demanda **não pode já ser original** de outras duplicadas (evita cadeias).
  - `POST /demanda/remover-duplicidade` (**ApoioCorrecional**, **AutoridadeCorrecional**) recebe as duas demandas e uma `Justificativa` (10 a 500 caracteres). Regra `DemandaAptaParaRemoverDuplicidade`: unidade do usuário, status `CD` e relacionamento ativo com a original informada. `CancelarRelacionamento` cria `CancelamentoDemandaRelacionamento`, marca `DataExclusao` no relacionamento, volta a demanda para `AA`, limpa `DataConclusao` e registra `RelacionamentoDemandaCancelado`.
  - No banco, um índice único filtrado (`DT_EXCLUSAO IS NULL`) garante **no máximo um relacionamento ativo por demanda**; uma original pode ter várias duplicadas.
  - `GET /demanda/{id}/candidatas-relacionamento?identificador=&envolvido=` (**ApoioCorrecional**): até 20 demandas da mesma unidade, excluindo `CD` e `CR`. O `identificador` aceita o identificador da demanda, do processo de admissibilidade ou do PIP; o `envolvido` busca **no texto da descrição** da demanda (sem diferenciar maiúsculas e acentos). A ordenação prioriza originais que já têm duplicadas, o mesmo assunto e o período de ocorrência coincidente.
  - `GET /demanda/{id}` passou a trazer anexos, documentos vinculados, relacionamentos e duplicadas (SQLs próprios em `QueryById/SqlFiles`).
- ✅ Efeito do tratamento: `DemandaTratada` aciona `DemandaTratadaEventHandler`, que cria o processo de admissibilidade (`IProcessoAdmissibilidadeFactory.CriarProcessoAdmissibilidade`) para `CPA` e `CPAM`; para `CM` nada é criado no SCI.
- ✅ O processo nasce `AD` (sem relator) ou `AC` (com relator) — [[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Processo-de-Admissibilidade|Processo de Admissibilidade]].

## Histórico
- **Até `29989114` (2026-10-23)**: `DenunciaAceitaEventHandler` publicava `denuncia-aceita` **antes** de criar a demanda e sem `IdentificadorDemanda`; não existia `denuncia-recepcionada` nem relacionamento de demandas. IDs eram inteiros na API (agora `SecurityId`; ver [[01-Sistemas/SCI/Backend/08-Seguranca/SCI-Backend-Seguranca-e-Autorizacao|Segurança]]).
- **Até `8e3c8648` (2026-10-18)**: aceitar/recusar eram do perfil AutoridadeCorrecional e só mudavam `Denuncia.Status` (`AC`/`RE`) e `MotivoRecusa`; não existia ligação denúncia → demanda (o usuário não sabia se estava concluída); `Tratar` bloqueava só `CPA`/`CM`/`CPAM` por `if` no handler. Substituído pelas regras acima em `29989114` (merge de `release/integracao-sci-participa`).

## Inferências e limitações
- 🔶 A integração com o MPTCE não existe no código (apenas o status).
- 🔶 O aceite envia o comando de criar a demanda **dentro do handler do evento de domínio**, depois do `SaveChanges` do aceite: se a criação falhar, a denúncia fica aceita sem demanda (nenhuma compensação vista). O handler do aceite checa `UnidadeAptaParaCriarDemanda` antes para reduzir esse caso.
- 🔶 Como `denuncia-aceita` agora só sai depois da cópia dos anexos, uma falha nessa cópia (por exemplo, download truncado, que passou a lançar exceção) impede o aviso ao `PARTICIPA-DF` até a reentrega do evento.
- 🔶 A busca por "envolvido" nas candidatas usa o texto livre da descrição, não a entidade `Envolvido`.
- ❓ A demanda concluída por duplicidade não gera evento de integração nem processo; não há notificação ao `PARTICIPA-DF` no código.
- 🔶 `DemandaCriadaPorDenunciaConsumer` não trata falha de download do S3; o comportamento de reentrega depende do SDK. Anexos já copiados não são duplicados na repetição.
- ❓ Motivo da troca de perfil (Autoridade → Apoio) em aceitar/recusar não consta no código.
- Cobertura parcial: handlers de criar/atualizar demanda lidos por nome; testes novos apenas listados (ver [[01-Sistemas/SCI/Backend/09-Qualidade/SCI-Backend-Testes-e-Cobertura|Testes]]).

## Relacionamentos
- [[01-Sistemas/SCI/Backend/05-Fluxos/SCI-Backend-Fluxo-Denuncia-ate-Admissibilidade|Fluxo denúncia → admissibilidade]] · [[01-Sistemas/SCI/Backend/02-Dominio/SCI-Backend-Enums-e-Estados|Enums e estados]] · [[01-Sistemas/SCI/Backend/06-API/SCI-Backend-Catalogo-de-Endpoints|Endpoints]]

## Pendências e próximo passo
- ✅ Resolvida em 2026-10-23 (`29989114`): a conversão denúncia aceita → demanda existe no código (ver [[01-Sistemas/SCI/Backend/99-Controle/SCI-Backend-Pendencias|Pendências]]). Falta confirmar com o time o motivo da troca de perfil e o tratamento de falha na criação da demanda.

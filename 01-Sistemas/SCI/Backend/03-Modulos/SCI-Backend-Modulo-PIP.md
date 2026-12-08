---
type: module
aliases:
  - "SCI Backend — módulo PIP (Processo Investigativo Preliminar)"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
sources:
  - src/SCI.Domain/GestaoPIP/Entities/PIP.cs
  - src/SCI.Domain/GestaoPIP/Rules
  - src/SCI.Application/UseCases/GestaoPip
  - src/SCI.Application/UseCases/AssinarMinuta
  - src/SCI.Application/UseCases/CriarDiligencia
  - src/SCI.Application/UseCases/AtualizarDiligencia
  - src/SCI.Domain/GestaoPIP/Entities/Diligencia.cs
  - src/SCI.Application/EventHandlers/MinutaAssinadaPorAutoridadeEventHandler.cs
  - src/SCI.Application/EventHandlers/ProcessoAdmissibilidadeConcluidoEventHandler.cs
  - src/SCI.Api/Controllers/PipController.cs
  - src/SCI.Api/Controllers/DiligenciaController.cs
  - src/SCI.Domain/GestaoProcessual/Entities
  - src/SCI.Infrastructure.Projections/Queries/Pip
---
# SCI Backend — módulo PIP (Processo Investigativo Preliminar)

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Documentar o PIP: criação, ato de instauração (minuta), diligências, análise, revisões, relatório e finalização.

## Evidências
- `PIP` (herda `Processo`), regras `GestaoPIP/Rules/*`, handlers em `UseCases/GestaoPip/*`, `PipController`, `DiligenciaController`.

## Informações confirmadas
### Criação
- ✅ Automática, ao concluir um processo de admissibilidade cuja análise aprovada recomenda `PIP` ou `IPF` para algum envolvido e cuja unidade tem configuração de PIP — [[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Processo-de-Admissibilidade|Admissibilidade]]. Estado inicial: `AguardandoDesignacaoInvestigadores`.
- ✅ `PipFeatures.Criar` (`Pip.Criar`) existe como constante e flag `false` em `appsettings.json`, mas **não encontrei uso** dela (nenhum `IFeatureManager` nem `FeatureGate`).

### Ato de instauração
| Passo | Efeito | Regra |
|---|---|---|
| Designar relatoria (`POST /pip/designar-relatoria`, GestorPip) | `ACM` (aguardando conclusão da minuta) | só em `AguardandoDesignacaoInvestigadores` ("O status atual do PIP não permite designação de relatoria"); ao menos um relator |
| Redistribuir relatoria | evento `RelatoriaPipRedistribuida` | GestorPip/Apoio/Autoridade, com justificativa |
| Atualizar minuta (ApoioCorrecional) | `ADA` (aguardando despacho da autoridade); atualiza `AtoCompetenciaAutoridade` | |
| Assinar minuta | assinatura da AutoridadeCorrecional; evento `MinutaAssinadaPorAutoridade` | |
| Handler da minuta assinada | `ARS` (aguardando registro no SEI) | `MinutaAptaParaEnviarSei`: tem assinatura da autoridade e estado `ADA` |
| Atualizar dados do SEI | grava `NumeroProcessoSei` e `DataDodf`; vai para `EC` (em cadastro) | |
| Concluir ato de instauração (AutoridadeCorrecional) | evento `AtoInstauracaoConcluido` | |

### Cadastro, análise e revisão
- ✅ Cadastro: atualizar (`PUT atualizar-cadastro`; desde `266ff56c` aplica a regra `EnvolvidosComDiligenciaNaoPodemSerRemovidos` — "Este envolvido possui diligência vinculada e não pode ser removido." — comparando os envolvidos já gravados de cada fato com os informados e com `IDiligenciaRepository.ObterEnvolvidosComDiligenciaAsync`), concluir (`EC` → `EA`, evento `CadastroProcessoInvestigativoPreliminarConcluido`, que cria a `AnalisePip`), reabrir (`EC`). Perfil InvestigadorPip.
- ✅ `AnalisePip` com itens por envolvido elegível, notas (AssessorAutoridade), conclusão e revisão: `TipoRevisaoPip` = Preliminar (RevisorPip, `ERR`), Técnica (GestorPip, `ERG`), Final (AutoridadeCorrecional, `ERA`).
- ✅ **Diligências**: criar, atualizar, listar por PIP, vincular/desvincular da "matriz" (`DiligenciaAptaParaVinculoMatriz` / `DesvinculoMatriz`, `DiligenciaComDadosBasicosValidos`); endpoints exigem só autenticação.
- ✅ **Vários envolvidos por diligência** (desde `266ff56c`, commit `701ebbfe`): o request troca `Envolvido` por `Envolvidos` (lista de `SecurityId`); `Participantes` passou a ser opcional (nomes com `Trim` na criação). Regra `EnvolvidosPertencemAoPipNaAtualizacao`, aplicada ao criar e ao atualizar: ao menos um envolvido ("Selecione pelo menos um envolvido.") e todos pertencentes aos fatos do PIP ("Envolvido não encontrado no PIP informado."). Repetições são descartadas. Persistência em `TB_DILIGENCIA_ENVOLVIDO` ([[01-Sistemas/SCI/Backend/02-Dominio/SCI-Backend-Banco-e-Migrations|Banco]]).
- ✅ As consultas de diligência (por id, por PIP e a do relatório) passaram a devolver a lista de envolvidos; o relatório do PIP lista vários envolvidos por diligência ([[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Documentos-e-Assinaturas|Documentos]]).
- ✅ Caixas de entrada do PIP (Apoio, Assessor, Autoridade, Gestor, Revisor): o filtro `Relator` passou a ser `SecurityId?` (commit `40462bec`, ref. 1633); os ids das views também viraram `SecurityId`.

### Relatório e finalização
- ✅ Fim da revisão: `FinalizarRevisaoPip` aprova a análise e o PIP vai a `AAI` (assinatura do investigador).
- ✅ Assinatura em cadeia (`OrquestrarAssinatura`): `AAI` (investigador) → `AAR` (revisor) → `AAG` (gestor) → `AAA` (autoridade), conforme as revisões ativas da configuração; depois `AF`. Só o perfil do estado atual assina ("Usuário não é o próximo revisor a assinar"); para o investigador, valida que ele pertence à relatoria ativa e que todos os relatores assinem (`PossuiInvestigadorPendenteParaAssinar`).
- ✅ Concluir (InvestigadorPip) → `PC`; finalizar (Apoio/Autoridade) → `FES` e evento `ProcessoInvestigativoPreliminarFinalizado`.

### Atualizações de 2026-10-23 (`29989114`)
- ✅ `POST /pip/assinar-relatorio` passou a enviar o `UserIdentity` completo no comando; `AssinarRelatorioHandler` o repassa a `GerarConteudoRelatorioPipQuery` ao gerar o relatório (commit `34c8799c`, "passar id da unidade ao assinar o relatório").
- ✅ A consulta de PIP por id (`get_by_id.sql`) passou a retornar o número do processo SEI (`80f0a2da`).
- ✅ A clonagem de `Fato` agora preserva o vínculo envolvido ↔ evidência e o anexo da evidência; `EnvolvidoNaoIdentificado` ganhou construtor de cópia (leitura do diff).

## Histórico
- **Até `29989114`**: a diligência tinha um único `Envolvido` (FK `TB_DILIGENCIA.ID_ENVOLVIDO`), `Participantes` obrigatório, e o cadastro do PIP podia remover envolvidos com diligência.

## Inferências e limitações
- 🔶 A regra de remoção considera só envolvidos já persistidos (`IsNew == false`) e compara por fato: mover um envolvido com diligência de um fato para outro conta como remoção.
- 🔶 O papel da "matriz" de diligências (vínculo) não está explicado no código; ver entidade `Diligencia.Vinculada`.
- 🔶 Regras `UsuarioPodeConcluirProcessoInvestigativo` e `UsuarioPodeConcluirRevisao` lidas só por nome.
- Visões por perfil (`visao-*`) são consultas SQL não detalhadas.

## Relacionamentos
- [[01-Sistemas/SCI/Backend/05-Fluxos/SCI-Backend-Fluxo-Ciclo-do-PIP|Ciclo do PIP]] · [[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Documentos-e-Assinaturas|Documentos e assinaturas]] · [[01-Sistemas/SCI/Backend/02-Dominio/SCI-Backend-Enums-e-Estados|Estados]]

## Pendências e próximo passo
- Ler as regras de usuário (conclusão) e as consultas das visões; confirmar o significado de "matriz".

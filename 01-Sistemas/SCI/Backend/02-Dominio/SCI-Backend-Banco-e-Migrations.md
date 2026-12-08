---
type: persistence
aliases:
  - "SCI Backend — banco de dados e criação do esquema"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
sources:
  - src/SCI.Infrastructure.Data/Contexts
  - src/SCI.Infrastructure.Data/Support/DatabaseOperation.cs
  - src/SCI.Infrastructure.Data/Support/SqlScripts
  - src/SCI.Infrastructure.Data/_SharedKernel
  - src/SCI.Api/Controllers/SupportController.cs
  - src/SCI.Infrastructure.Projections
  - src/SCI.Infrastructure.Projections/Queries/Denuncia
  - src/SCI.Infrastructure.Projections/Queries/Demanda
---
# SCI Backend — banco de dados e criação do esquema

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Descrever os contextos EF, as tabelas, a leitura por Dapper e o mecanismo de criação do banco (sem migrations EF).

## Evidências
- `src/SCI.Infrastructure.Data/Extensions/ServiceCollectionsExtensions.cs`, `Support/DatabaseOperation.cs`, `Support/SqlScripts/*.sql` (nomes lidos; conteúdo dos seeds **não lido**).

## Informações confirmadas
- ✅ **SQL Server**, dois contextos EF: `DefaultDbContext` (60 arquivos em `Contexts/Default/Mappings` em `29989114`; eram 58 em `8e3c8648`) e `EventStoreDbContext` (tabela `TB_EVENTO`, mapping `EventMapping`). Ambos usam `EnableRetryOnFailure` e, se `PoolSize > 0`, `AddDbContextPool`.
- ✅ **Tabelas mapeadas** (`ToTable`), por grupo: processos (`TB_PROCESSO`, `TB_PROCESSO_ADMISSIBILIDADE`, `TB_PROCESSO_INVESTIGATIVO_PRELIMINAR`), entrada (`TB_DENUNCIA`, `TB_ANALISE_DENUNCIA` com FK de usuário, `TB_ANEXO_DENUNCIA`, `TB_DEMANDA` com `ID_DENUNCIA` opcional, `TB_ORIGEM_DENUNCIA`, anexos), análise (`TB_ANALISE_*`, `TB_ITEM_ANALISE_*` e tabelas de associação com tipificação, recomendação e elemento faltante, `TB_NOTA_*`, `TB_REVISAO_*`), fatos (`TB_FATO`, `TB_ENVOLVIDO*`, `TB_EVIDENCIA`, `TB_AGENTE_PUBLICO`, `TB_ENTE_PRIVADO`, `TB_CONTRATO_FIRMADO`), PIP (`TB_DILIGENCIA`, `TB_PARTICIPANTE`, `TB_VIGENCIA_PUNITIVA`, `TB_RELATORIA*`, `TB_DISTRIBUICAO`), documentos (`TB_DOCUMENTO_ASSINADO`, `TB_CONTEUDO_DOCUMENTO_ASSINADO`, `TB_ASSINATURA`, `TB_DOCUMENTO_INVALIDO`, `TB_DOCUMENTO_VINCULADO`), organizacional (`TB_UNIDADE`, `TB_UNIDADE_VINCULADA`, `TB_CONFIGURACAO_PROCESSO`, `TB_CONFIGURACAO_REVISAO_PROCESSO`, `TB_CARGO`, `TB_SERVIDOR`, `TB_SITUACAO_FUNCIONAL`, `TB_PESSOA*`, `TB_ENDERECO`), identidade (`TB_USUARIO`, `TB_PERFIL`, `TB_PERMISSAO`) e tabelas de status/tipo (`TB_STATUS_*`, `TB_TIPO_*`).
- ✅ **Mudança de esquema em `29989114`** (sem migration): `TB_DENUNCIA` perdeu `ID_STATUS_DENUNCIA` e `TX_MOTIVO_RECUSA` (este passou para `TB_ANALISE_DENUNCIA`); `TB_STATUS_DENUNCIA` virou `TB_STATUS_ANALISE_DENUNCIA` (ids 1–3: Desconhecido, Aceita, Recusada; antes 0–3 com "Aguardando análise"); colunas de `TB_DEMANDA` de assunto, origem de denúncia, documento de origem e tipo de documento passaram a aceitar nulo. Ambientes existentes dependem de script manual (não está no repositório).
- ✅ **Mudanças de esquema em `266ff56c`** (sem migration EF):
  - Tabelas novas `TB_DEMANDA_RELACIONAMENTO` (FKs `ID_DEMANDA`, `ID_DEMANDA_RELACIONADA`, `ID_TIPO_RELACIONAMENTO_DEMANDA`; `TX_JUSTIFICATIVA` até 500; **índice único em `ID_DEMANDA` filtrado por `DT_EXCLUSAO IS NULL`**), `TB_CANCELAMENTO_DEMANDA_RELACIONAMENTO` (1:1 com o relacionamento) e `TB_TIPO_RELACIONAMENTO_DEMANDA` (seed `26-Insert-TB_TIPO_RELACIONAMENTO_DEMANDA.sql`: `Duplicidade`). O seed `12` ganhou o status 7 `Concluída - Duplicidade`.
  - `TB_DILIGENCIA_ENVOLVIDO` (PK composta `ID_DILIGENCIA` + `ID_ENVOLVIDO`; cascata a partir da diligência, restrição a partir do envolvido) substitui a FK `TB_DILIGENCIA.ID_ENVOLVIDO`. O script `26-Create-TB_DILIGENCIA_ENVOLVIDO.sql` é **para execução manual** nos ambientes existentes: cria a tabela se não existir, copia os vínculos antigos e torna `ID_ENVOLVIDO` anulável (mantida para rollback). É idempotente; num banco recém-criado pelo `GenerateDatabase` não faz nada, porque a coluna antiga não existe.
  - Seeds alterados: `05` (usuários de teste gerados em série, todos com os 11 perfis na unidade `01`; sem dados pessoais reais registrados aqui) e `06` (revisão textual dos detalhamentos de recomendação).
- ✅ **Conversores de valor**: `CPFConverter`, `CNPJConverter`, `EmailConverter`, `BlobConverter`. `EntityLifeCicleMapping` mapeia as datas de criação, atualização, conclusão e exclusão (exclusão lógica por `DataExclusao`).
- ✅ **Sem migrations EF.** O esquema é gerado por `Database.GenerateCreateScript()` dos dois contextos.
- ✅ **`DatabaseOperation.GenerateDatabase`** (chamada por `POST /support/generate-database`): se `CreateDatabase` (padrão `true`) executa `00-Remove-All-Tables.sql` (remove **todas** as FKs e tabelas do schema `dbo`), cria o esquema e depois roda em ordem alfabética os scripts `*.sql` (exceto o `00`, e os de `IgnoredFiles`). Scripts presentes: `01` a `25` (o `25` agora é `25-Insert-TB_STATUS_ANALISE_DENUNCIA.sql`; o antigo `25-Insert-TB_STATUS_DENUNCIA.sql` foi removido e o `12` ganhou o status `Criada`; inserções de domínio: assuntos, tipos, condutas, unidades, usuários, recomendações, tipificações, status, fluxos de configuração) e `26` (dois versionados desde `266ff56c`: `26-Create-TB_DILIGENCIA_ENVOLVIDO.sql` e `26-Insert-TB_TIPO_RELACIONAMENTO_DEMANDA.sql`; um terceiro `26`, da tabela de identidade da POC, segue não versionado e fora do escopo).
- ✅ **Proteção do endpoint**: `[FeatureGate(SupportFeatures.GenerateDatabase)]`, flag `Support.GenerateDatabase` = `false` em `appsettings.json`; o controller é `[AllowAnonymous]`.
- ✅ **Leitura (read model)**: `ReadModelConnection` com `ReadModelDatabaseSettings.ConnectionStringName`; consultas SQL em `Queries/<Área>/…` embutidas como recurso, executadas pelo `Processor`.
- ✅ **Auditoria**: `TB_EVENTO` registra cada evento de domínio ([[01-Sistemas/SCI/Backend/01-Visao-Geral/SCI-Backend-Arquitetura-CQRS-e-Event-Sourcing|Arquitetura]]).

## Inferências e limitações
- 🔶 Como não há migrations, a evolução do esquema em ambientes existentes depende de scripts manuais; o processo não está no repositório. Os valores de `.jenkins-pipelines/*.env.yml` não foram lidos para verificar a flag por ambiente.
- Conteúdo dos seeds (`01`–`25`) não lido por conter potencialmente dados de pessoas (`05-Insert-TB_USUARIO.sql`, `10-Insert-TB_SERVIDOR.sql`).
- Cardinalidades e índices únicos dos mappings não detalhados (cobertura parcial), exceto os das tabelas novas de `266ff56c`.
- 🔶 Três scripts com o prefixo `26` convivem na pasta (dois versionados e um local da POC); a ordem alfabética define a execução.
- 🔶 O read model passou a ler `TB_DEMANDA_RELACIONAMENTO` (consultas de demanda por id e de candidatas) e `TB_DILIGENCIA_ENVOLVIDO` (diligências e relatório do PIP).

## Relacionamentos
- [[01-Sistemas/SCI/Backend/02-Dominio/SCI-Backend-Modelo-de-Dominio|Modelo de domínio]] · [[01-Sistemas/SCI/Backend/09-Qualidade/SCI-Backend-Debitos-Tecnicos|Débitos técnicos]] · [[01-Sistemas/SCI/Backend/08-Seguranca/SCI-Backend-Seguranca-e-Autorizacao|Segurança]]

## Pendências e próximo passo
- Usuário informou (2026-10-19) que o endpoint só funciona em dev e local; confirmar o mecanismo no código/pipeline.

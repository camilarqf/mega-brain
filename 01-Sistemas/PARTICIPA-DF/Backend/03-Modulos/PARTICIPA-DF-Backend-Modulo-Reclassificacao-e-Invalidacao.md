---
type: module
aliases:
  - "Reclassificação e invalidação"
  - "Reclassificacao-e-Invalidacao"
system: PARTICIPA-DF
repository: participa-df-backend
status: confirmado
coverage: parcial
analyzed_commit: ff967e8211b0ef5867f0a965e362697c19272797
created: 2026-10-18
updated: 2026-12-08
sources:
  - src/OuvDF.Api/Controllers/ServicoOuvidoria/ReclassificacaoController.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/ReclassificarManifestacao
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/RegistrarReclassificacaoSeccional
  - src/OuvDF.ServicoOuvidoria/Domain/Commands/InvalidarManifestacao
  - src/OuvDF.ServicoOuvidoria/Domain/Entities/Manifestacao.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Entities/Reclassificacao.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Entities/TipoReclassificacao.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Enums/TipoReclassificacaoEnum.cs
  - src/OuvDF.ServicoOuvidoria/Domain/Entities/AtributoComplementar.cs
  - src/OuvDF.ServicoOuvidoria/Infra/Config/Maps/ReclassificacaoMap.cs
  - src/OuvDF.ServicoOuvidoria/Infra/Config/Maps/TipoReclassificacaoMap.cs
  - src/OuvDF.ServicoOuvidoria/Infra/Queries/ConsultarManifestacaoDetalhadaUnidade
---

# Reclassificação e invalidação

Voltar: [[01-Sistemas/PARTICIPA-DF/Backend/PARTICIPA-DF-Backend-Index|Índice do Backend]] · Relacionado: [[01-Sistemas/PARTICIPA-DF/Backend/03-Modulos/PARTICIPA-DF-Backend-Modulo-Manifestacao|Manifestacao]], [[01-Sistemas/PARTICIPA-DF/Backend/05-Fluxos/PARTICIPA-DF-Backend-Fluxo-Tramitacao-e-Resposta|Fluxo-Tramitacao-e-Resposta]]

## Objetivo
Documentar a mudança de classificação/assunto de uma manifestação (integral, parcial e seccional) e a invalidação.

## Evidências
Workflow `ReclassificarManifestacaoWorkflow` (passos `ValidarPermissao`, `RecuperarDadosReclassificacaoParcial`, `CriarReclassificacao`, `CriarTramite` lidos), `RegistrarReclassificacaoSeccionalHandler`, `InvalidarManifestacaoHandler`; commit `4901ad5`. Passos `Validar`, `RecuperarDadosBd`, `RecuperarDadosReclassificacaoIntegral`, `AdicionarAtributosComplementares`, `PersistirDadosBd`, `NotificarManifestante` só pelo nome.
Atualizado em 2026-12-08 (`820666c..ff967e8`): relidos `CriarReclassificacao`, `CriarTramite`, `RegistrarReclassificacaoSeccionalHandler`, as entidades `Reclassificacao`, `TipoReclassificacao` e `AtributoComplementar`, os mapas e a resposta do detalhe na unidade. Commits: `3f1d0294`/`2c8d08aa` (tipo), `3cee3efe` (assunto × classificação), `746daf57` (seccional), `7a76a698` (eventos).

## Informações confirmadas

### Reclassificação (`POST …/reclassificacao/registrar-reclassificacao`, papel `OperadorSO`)
Passos: Validar → RecuperarDadosBd → **ValidarPermissao** → RecuperarDadosReclassificacaoParcial → RecuperarDadosReclassificacaoIntegral → **CriarReclassificacao** → AdicionarAtributosComplementares → **CriarTramite** → PersistirDadosBd → NotificarManifestante.
1. ✅ Precisa de `RCL_INT` (reclassificação integral, funcionalidade `ReclassificarManifestacao`) **ou** `RCL_PAR` (parcial, funcionalidade `ReclassificarAssunto`); sem nenhuma, erro "Reclassificação não disponível para esta manifestação".
2. ✅ **Parcial** (sem permissão integral): mantém a classificação atual; muda só o assunto; a unidade destino é a de tramitação inicial da classificação ou, se nula, a do assunto.
3. ✅ **Integral**: dados vêm da classificação/assunto informados (passo lido só pelo nome).
4. ✅ Exige mudança: se classificação e assunto são os mesmos, "Para reclassificar a manifestação é necessário alteração do assunto e/ou classificação".
5. ✅ Cria `Reclassificacao` com o resultado serializado da manifestação original (classificação, assunto, atributos complementares), a motivação e o **tipo** `Integral` (`TipoReclassificacaoEnum.Integral`, desde `3f1d0294`); `AddReclassificacao` troca classificação e assunto da manifestação.
6. ✅ Se a unidade destino é diferente da atual, cria um `Tramite` com ação `Responder`, remove o operador corrente e desmarca "visualizada"; se for a mesma, não tramita. Desde `7a76a698` o passo **publica os eventos de domínio** da manifestação (`IMediator.Publish`) e os limpa; com isso o `ManifestacaoTramitadaEventHandler` roda também no trâmite da reclassificação e pode publicar `denuncia-criada` ([[01-Sistemas/PARTICIPA-DF/Backend/07-Integracoes/PARTICIPA-DF-Backend-Integracoes-Externas|Integrações externas]]).
7. ✅ O protocolo recebe novo prefixo conforme a classificação (`AlterarPrefixoDoProtocolo`).

### Regras comuns da entidade `Reclassificacao` (desde 2026-11)
1. ✅ O construtor exige `TipoReclassificacao` não nulo ("Tipo da reclassificação não pode ser nulo").
2. ✅ O assunto precisa estar configurado para a classificação de destino (`Assunto.Classificacoes` contém a classificação); caso contrário, erro `assunto_nao_permite_classificacao`: "O assunto {assunto} não está configurado para a classificação {classificação}" (`3cee3efe`). Vale para a reclassificação integral/parcial e para a seccional.
3. ✅ Tipos (`TipoReclassificacaoEnum`, tabela `TB_TIPO_RECLASSIFICACAO`): 1 `Integral`, 2 `Seccional`. A resposta do detalhe da manifestação na unidade (`ReclassificacaoManifestacaoUnidadeResponse`) passou a trazer `TipoReclassificacao` (descrição).

### Reclassificação seccional (`…/registrar-reclassificacao-seccional`)
1. ✅ Exige `RCL_SEC` (funcionalidade `ReclassificacaoSeccional`).
*Atualizado em 2026-12-08 (`746daf57`, `3f1d0294`); a regra anterior está em "Histórico".*
2. ✅ `assuntoEhDiferenteDoOriginal` compara **diferença** (`command.Assunto.Id != manifestacao.Assunto.Id`). Quando o assunto muda: se o novo assunto tem formulário ativo e não vieram atributos complementares, erro "O assunto selecionado requer o preenchimento dos atributos complementares"; os atributos recebidos são construídos e **validados antes** de gravar (notificações entram no comando).
3. ✅ A `Reclassificacao` (tipo `Seccional`) também é criada e validada antes de gravar (inclui a regra assunto × classificação).
4. ✅ Define se há trâmite e o destino por `DefinirTramitePorReclassificacao`, grava a reclassificação e, **só quando o assunto muda**, remove os atributos complementares antigos e grava os novos (antes, os atributos recebidos eram gravados sempre).
5. ✅ Atributos complementares opcionais: em `AtributoComplementar`, resposta vazia é aceita para formato `Data` (valor nulo, sem validar a data) e `Verdadeiro_ou_Falso` (falso).

### Invalidação (`POST …/manifestacao/invalidar`, papel `OperadorSO`)
1. ✅ Exige a funcionalidade `InvalidarManifestacao`.
2. ✅ Cria `Invalidacao` (motivação, operador, manifestação) e leva a situação para `Invalida` (`AtualizarSituacao`, sem validar a origem).
3. ✅ A ação `NVL_MNF` (consulta de permissão) exige operador corrente, na unidade, não inválida e não bloqueada.

## Inferências e limitações
- ✅ Resolvido em 2026-12-08 (corrigido em `746daf57`, merge `3a11f2af`): a comparação invertida em `RegistrarReclassificacaoSeccionalHandler` (ver "Histórico").
- 🔶 A reclassificação **parcial** (`RCL_PAR`) passa pelo mesmo passo `CriarReclassificacao` e é gravada com o tipo `Integral`: o tipo não distingue integral de parcial.
- 🔶 `ID_TIPO_RECLASSIFICACAO` é obrigatória no mapa (`Not.Nullable`) e não há script de banco no repositório: as linhas antigas de `Reclassificacao` dependem de uma carga feita fora do código (❓).
- 🔶 A regra assunto × classificação vale também na reclassificação parcial (classificação mantida): um assunto que não esteja ligado à classificação atual passa a ser recusado.
- 🔶 `ValidarPermissao` (reclassificação integral/parcial) envia as consultas de permissão ao mediador **sem `await`** e lê `Response` na sequência; só funciona se o handler for síncrono.
- 🔶 `InvalidarManifestacaoHandler` exige só a funcionalidade e **não** consulta `NVL_MNF`: um operador com `InvalidarManifestacao` poderia invalidar manifestação de outra unidade ou já inválida (a consulta de ações esconde o botão, mas o comando não repete a regra).
- 🔶 Nenhum e-mail ao manifestante em `InvalidarManifestacao`; em `ReclassificarManifestacao` há o passo `NotificarManifestante` (conteúdo ❓).
- ❓ Regras de `DefinirTramitePorReclassificacao` e do passo integral.

## Relacionamentos
- [[01-Sistemas/PARTICIPA-DF/Backend/08-Seguranca/PARTICIPA-DF-Backend-Seguranca-e-Autorizacao|Seguranca-e-Autorizacao]]

## Pendências e próximo passo
- ✅ Resolvido em 2026-12-08 (`746daf57`): regra da reclassificação seccional (comparação invertida) corrigida no código.
- Confirmar com o time se a reclassificação parcial deveria ter tipo próprio e como as linhas antigas receberam `ID_TIPO_RECLASSIFICACAO`.
- Ler os passos pendentes da reclassificação.

## Histórico
### 2026-12-08: reclassificação seccional (regra do commit `4901ad5`)
- Regra anterior: `assuntoEhDiferenteDoOriginal` era calculada com **igualdade** (`command.Assunto.Id == manifestacao.Assunto.Id`); o teste de formulário e a remoção dos atributos antigos aconteciam quando o assunto **não** mudava, e os atributos recebidos eram gravados sempre. Registrado como 🔴 (débito B1). Não havia tipo de reclassificação nem a regra assunto × classificação; `CriarTramite` não publicava eventos de domínio.

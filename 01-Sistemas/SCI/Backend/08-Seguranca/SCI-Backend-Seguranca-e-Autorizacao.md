---
type: security
aliases:
  - "SCI Backend — segurança e autorização"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
tags:
  - autenticacao
sources:
  - src/SCI.Api/Program.cs
  - src/SCI.Api/Identity
  - src/SCI.Api/Controllers/SecurityController.cs
  - src/SCI.Application/UseCases/AutenticarUsuario/AutenticarUsuarioHandler.cs
  - src/SCI.Infrastructure.Services/Auth
  - src/SCI.Api/Extensions/CorsPolicyExtensions.cs
  - src/SCI.Api/Controllers/DenunciaController.cs
  - src/SCI.Application/FeatureManagement/SupportFeatures.cs
  - src/SCI.Domain/Organizacional/ValueObjects/CPF.cs
  - src/SCI.Infrastructure.Services/DataSecurity
  - src/SCI.Api/Identity/AuthorizationPolicies/DemandaPolicies.cs
---
# SCI Backend — segurança e autorização

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Registrar autenticação, perfis, políticas e controles de segurança. Sem segredos nem valores sensíveis.

## Evidências
- `Program.cs` (JWT Bearer), `Identity/AuthorizationPolicies/*.cs`, `AutenticarUsuarioHandler`, `TokenService`, `ClaimsServices`, `CurrentUserIdentity`.

## Informações confirmadas
### Autenticação
- ✅ JWT Bearer próprio (HMAC-SHA256, chave simétrica de `JwtSettings`); valida emissor, audiência, validade e assinatura. Emissão por `TokenService.CreateToken`; validade = `ExpirationDays` dias.
- ✅ Claims do token: id do usuário, id da unidade, id do perfil, nome e `ClaimTypes.Role` = nome do `PerfilEnum` da **permissão atual**.
- ✅ A senha **não** fica no SCI: `AutenticarUsuarioHandler` valida CPF + senha no `PARTICIPA-DF` ([[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracao-Participa-DF-Autenticacao|integração]]) e só então exige que o usuário exista (por CPF) e tenha `PermissaoAtual` (desde `266ff56c`; antes a checagem vinha primeiro).
- ✅ **Autenticação interna por feature flag** (desde `266ff56c`, commit `d505c413`): com `Support.UseInternalAuthentication` ligada, o handler tenta antes uma conta interna com **credencial trivial derivada do próprio login** (mecanismo exato não reproduzido) e, se falhar, cai no `PARTICIPA-DF`. Pelos `appsettings`, a flag está **ligada** em Development, Homolog e Treinamento e **desligada** em Production. Tentativas falhas são registradas em log (`LogWarning`) com o CPF formatado.
- ✅ O value object `CPF` passou a aceitar uma faixa fixa de CPFs de teste (prefixo zerado) em **todos os ambientes**; o seed `05-Insert-TB_USUARIO.sql` cria usuários de teste nessa faixa com todos os perfis na unidade `01` (sem dados reais).
- ✅ A resposta de `POST /security/auth` devolve o `Id` do usuário como `SecurityId`.
- ✅ Fluxo completo: [[01-Sistemas/SCI/Backend/05-Fluxos/SCI-Backend-Fluxo-Autenticacao|Fluxo de autenticação]].
- ✅ `CurrentUserIdentity` relê o usuário no banco a cada chamada (`GetOrThrowAsync`) e usa o perfil/unidade da permissão atual; o CPF é mascarado ao compor o `UserIdentity`.

### Autorização
- ✅ Política nova `enc.ConsultarEncaminhamentoRecebidoPorProcesso` (10 perfis). `GET /denuncia/{id}` e `GET /denuncia/{denunciaId}/download` exigem só autenticação.
- ✅ Políticas novas de demanda (`266ff56c`): `demanda.RelacionarDemandaPolicy` (**ApoioCorrecional**) e `demanda.RemoverDuplicidadeDemandaPolicy` (**ApoioCorrecional**, **AutoridadeCorrecional**); a regra de domínio também exige que as demandas sejam da unidade do usuário ([[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Denuncia-e-Demanda|Denúncia e demanda]]).
- ✅ Todos os controllers usam `[Authorize]`, exceto `SecurityController` e `SupportController` (`[AllowAnonymous]`) e `RevisaoAdmissibilidadeController`/`RevisaoPipController`/`PerfilController`, que não têm `[Authorize]` na classe mas protegem cada rota com política.
- ✅ Políticas por papel (`RequireRole(nameof(PerfilEnum.X))`) em 11 classes de `AuthorizationPolicies`. Resumo:
  - **Administrador**: quase todas as políticas de gestão, e as exclusivas de unidade, usuário, perfil, permissão, assunto e suporte.
  - **AutoridadeCorrecional**: tratar demanda, distribuir/redistribuir, invalidar nota técnica, concluir ato de instauração do PIP, aceitar/devolver encaminhamento.
  - **AnalistaAdmissibilidade**: cadastro, análise, conclusão e encaminhamento do processo de admissibilidade.
  - **GestorAdmissibilidade**, **RevisorJad**: revisões e assinatura da nota técnica; **GestorPip**, **RevisorPip**, **InvestigadorPip**: o mesmo para o PIP.
  - **ApoioCorrecional**: aceitar/recusar denúncia (desde `29989114`; antes AutoridadeCorrecional), criar/atualizar demanda, atualizar minuta e SEI, enviar encaminhamento, finalizar PIP.
  - **AssessorAutoridade**: criar/atualizar/concluir notas de admissibilidade e do PIP.
- ✅ Perfis: [[01-Sistemas/SCI/Backend/02-Dominio/SCI-Backend-Enums-e-Estados|11 valores de `PerfilEnum`]]. O usuário pode ter várias `Permissoes` (perfil + unidade) e alterna a atual por `POST /usuario/alternar-permissao` (regra: a permissão escolhida deve pertencer ao usuário).
- ✅ A assinatura de documentos valida o perfil no domínio: `NotaTecnicaAptaParaAssinatura` e `OrquestrarAssinatura` ("Usuário não é o próximo revisor a assinar"); `RelatorioAptoParaAssinatura`.
- ✅ Trilha de auditoria: cada evento de domínio guarda CPF mascarado, unidade, perfil, IP (`X-Forwarded-For` quando presente) e user-agent em `TB_EVENTO`.

### Outros controles
- ✅ CORS padrão: qualquer origem, método e cabeçalho.
- ✅ Download de arquivo validado por `DownloadRequest` (FluentValidation); armazenamento em diretório configurado (`StorageServiceSettings.Path`).
- ✅ `SecurityId`: cifra AES-GCM de identificadores (chave de 256 bits em `DataSecuritySettings`). **Em uso na API desde `266ff56c`** (release `implementar-securityId-processos`): IDs de rotas, query strings, bodies e respostas de Demanda, Denúncia, Processo de Admissibilidade, Análise de Admissibilidade, Análise do PIP, Encaminhamento, PIP, Diligência, Arquivo, caixas de entrada e usuário passaram a ser tokens opacos (Base64Url), convertidos por `SecurityIdModelBinderProvider` (aceita também `SecurityId?`) e `SecurityIdJsonConverter`. Continuam com `int`: Assunto, Permissão, Unidade, Usuário (rotas) e os cadastros de apoio.
- ✅ O token é **determinístico**: o nonce passou a ser derivado por HMAC-SHA256 (chave obtida por HKDF da chave principal) em vez de aleatório (commit `c4b9dba1`), então o mesmo id gera sempre o mesmo token com a mesma chave. Adulteração ou chave diferente → `InvalidSciOperationException` (coberto por `SecurityIdTests`).
- ✅ Segredos/credenciais vêm de seções de configuração; `.docker/inject-docker-secrets-entrypoint.sh` sugere injeção de segredos no contêiner (conteúdo não lido).

## Inferências e limitações
- ⚠️ Riscos de segurança (fatos e recomendações separados) estão em [[01-Sistemas/SCI/Backend/09-Qualidade/SCI-Backend-Debitos-Tecnicos|Débitos técnicos]]: autenticação interna com credencial trivial fora de Produção, CPFs de teste aceitos pelo domínio, endpoint anônimo de recriação do banco, rota de exclusão de unidade sem política, segredos em `appsettings` versionados.
- ~~🔶 `SecurityId` não é usado em requests/responses da API (apenas registrado).~~ ✅ **Resolvido** em 2026-12-08 (commit `266ff56c`): adotado nos DTOs, ver acima.
- ~~Bypass de senha por lista fixa de CPFs~~ **removido** do handler em `d505c413`; substituído pela autenticação interna por flag.
- 🔶 O token determinístico evita IDs diferentes para o mesmo recurso, mas permite correlacionar o mesmo id entre respostas; não protege contra acesso indevido (a autorização continua nas políticas).
- Valores reais de chave JWT, chave do `SecurityId`, tempo de expiração, credencial interna e CPFs **não são reproduzidos aqui**.
- A POC de SSO (não commitada) está fora do escopo.

## Relacionamentos
- [[01-Sistemas/SCI/Backend/06-API/SCI-Backend-Catalogo-de-Endpoints|Catálogo de endpoints]] · [[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Identidade-e-Permissoes|Identidade e permissões]]

## Pendências e próximo passo
- Confirmar o prazo de validade do token por ambiente e a política de rotação da chave (sem registrar valores).

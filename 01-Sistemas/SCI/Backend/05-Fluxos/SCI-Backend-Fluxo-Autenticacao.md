---
type: flow
aliases:
  - "SCI Backend — fluxo de autenticação"
system: SCI
component: Backend
repository: sci-backend
status: confirmado
coverage: completa
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
updated: 2026-12-08
tags:
  - autenticacao
sources:
  - src/SCI.Api/Controllers/SecurityController.cs
  - src/SCI.Application/UseCases/AutenticarUsuario/AutenticarUsuarioHandler.cs
  - src/SCI.Infrastructure.Services/Auth/TokenService.cs
  - src/SCI.ParticipaDF.Client/Services/ParticipaDFClient.cs
  - src/SCI.Api/Requests/Usuario/AutenticarUsuarioRequest.cs
  - src/SCI.Application/FeatureManagement/SupportFeatures.cs
---
# SCI Backend — fluxo de autenticação

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]]

## Objetivo
Passo a passo do login por CPF e senha (sem a POC de SSO, fora do escopo).

## Evidências
- `AutenticarUsuarioHandler.Handle`, `ParticipaDFClient.Authenticate`, `TokenService.CreateToken`.

## Informações confirmadas
Versão vigente (commit `266ff56c`, refatoração `d505c413`):
1. `POST /security/auth` (anônimo) recebe CPF e senha. O `SecurityController` lê a flag `Support.UseInternalAuthentication` e a repassa ao comando (`PermitirAutenticacaoInterna`).
2. Busca o usuário por CPF (pode não existir).
3. **Se a flag está ligada**: tenta a autenticação interna, que aceita uma credencial trivial derivada do próprio login (mecanismo não reproduzido) desde que o usuário exista e tenha `PermissaoAtual`. Sucesso → vai ao passo 6. Falha → registra `LogWarning` e segue ao passo 4.
4. Valida a credencial no `PARTICIPA-DF` (`POST` com login = CPF formatado e senha; [[01-Sistemas/SCI/Backend/07-Integracoes/SCI-Backend-Integracao-Participa-DF-Autenticacao|integração]]).
5. Depois do sucesso no provedor, exige usuário cadastrado com `PermissaoAtual`; senão → "Login ou Senha inválido". Qualquer exceção (do cliente ou dessa checagem) é registrada em log e vira `AuthenticationFailedException` com a mensagem.
6. Emite o JWT do SCI com id, unidade, perfil, nome e role da permissão atual.
7. Resposta: id (como `SecurityId`), CPF formatado, descrição do perfil, descrição e sigla da unidade e o token.
8. Troca de perfil/unidade: `POST /usuario/alternar-permissao` gera novo token ([[01-Sistemas/SCI/Backend/03-Modulos/SCI-Backend-Modulo-Identidade-e-Permissoes|Identidade]]).
9. `GET /security/is-auth` informa se a requisição está autenticada.

### Histórico
Versão até `29989114` (registrada em 2026-10-19, commit `8e3c8648`):
1. Busca o usuário por CPF; se não existe → "Usuário não encontrado."; sem `PermissaoAtual` → "Usuário sem permissão de acesso.".
2. Valida a credencial no `PARTICIPA-DF`.
3. Exceção de bypass: lista fixa de CPFs com senha fixa dispensava a chamada ao `PARTICIPA-DF` (removida em `d505c413`).
4. Resposta com `Id` inteiro.

## Inferências e limitações
- 🔶 `AuthenticationFailedException` é tratada por `HandleAuthenticationFailedException`; o código HTTP devolvido não foi conferido.
- Prazo do token vem de `JwtSettings.ExpirationDays` (valor não registrado).
- 🔶 Com a nova ordem, a mensagem de falha deixou de distinguir "usuário não encontrado" de "senha inválida", o que reduz a enumeração de usuários; quando a flag está ligada, porém, a conta interna é aceita sem consultar o provedor.
- 🔶 Se `GetByCpfAsync` retorna `null` e a flag está ligada, o handler passa `usuario!` adiante; a checagem `IsUsuarioCredenciado` trata o nulo, então não há exceção.

## Relacionamentos
- [[01-Sistemas/SCI/Backend/08-Seguranca/SCI-Backend-Seguranca-e-Autorizacao|Segurança e autorização]]

## Pendências e próximo passo
- Conferir o código HTTP da falha de autenticação.

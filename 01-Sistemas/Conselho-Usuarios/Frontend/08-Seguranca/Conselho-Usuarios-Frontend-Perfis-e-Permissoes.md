---
type: security
aliases:
  - "Perfis e permissões — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
tags:
  - autenticacao
  - dados-pessoais
sources:
  - src/app/core/auth/papel.ts
  - src/app/core/auth/permissoes.ts
  - src/app/core/auth/permissoes.spec.ts
  - src/app/core/auth/auth.api.ts
  - src/app/core/auth/auth.store.ts
  - src/app/core/config/features.ts
  - src/app/core/layout/app-header.ts
  - src/app/core/layout/dev-toolbar.ts
  - src/app/shared/ui/sign-in.ts
  - src/app/shared/ui/restricted-access.ts
  - src/app/features/conta/conta.routes.ts
  - src/app/features/conta/pages/entrar-page.ts
  - src/app/features/forum/topico.api.ts
---
# Perfis e permissões — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Descrever como o frontend identifica o usuário, quais perfis existem, o que cada um pode fazer e onde isso é verificado.

## Evidências
- Arquivos de `sources` no commit `4bd3610`; usos de `auth.can(...)` obtidos com `grep -rn "can('" src/app`.

## Informações confirmadas

### Não há autenticação real
- ✅ O login é **simulado**: `AuthApi.login()` devolve sempre o usuário fictício do perfil `USUARIO`; `AuthApi.simulatedUser(papel)` devolve um dos quatro usuários fictícios. Nenhuma chamada a provedor de identidade.
- ✅ A tela `/entrar` (`EntrarPage`) descreve o fluxo gov.br (dados compartilhados: nome, CPF, e-mail e nível da conta) e mostra o aviso "Integração pendente"; o botão "Simular retorno do gov.br" chama `auth.login()`.
- ✅ Não há interceptor HTTP, token, cabeçalho `Authorization`, `withCredentials` nem guarda de rota (`canActivate`). As chamadas a `api/` saem sem identificação do usuário.
- ✅ Com `FEATURES.devToolbar` ligado (padrão), a barra "Ver como" troca o perfil a qualquer momento e o guarda em `sessionStorage` (chave `conselho.papelSimulado`), restaurado ao recarregar.

### Perfis (`Papel`)
| Papel | Rótulo na tela | Observação |
|---|---|---|
| (nenhum) | Visitante | não autenticado |
| `USUARIO` | Cidadão | todo login entra assim (texto da tela `/entrar`) |
| `CONSELHEIRO` | Conselheiro | designado pela administração |
| `MODERADOR` | Ouvidor | subtítulo do cabeçalho muda para "Ouvidoria-Geral do DF" |
| `ADMINISTRADOR` | Administrador | — |

`UsuarioAtual` tem `id`, `nome`, `cpfMascarado`, `nivelGovBr`, `papel` e `designacao`.

### Matriz de permissões (`permissoes(papel, mvp)`)
| Permissão | Visitante | Cidadão | Conselheiro | Ouvidor | Administrador |
|---|---|---|---|---|---|
| `participar` | ❌ | ✅ | ✅ | ✅ | ✅ |
| `criar` | ❌ | ❌ | ✅ | ✅ | ✅ |
| `moderar` | ❌ | ❌ | ❌ | ✅ | ✅ |
| `designarPapeis` | ❌ | ❌ | ❌ | ✅ | ✅ |
| `administrar` | ❌ | ❌ | ❌ | ❌ | ✅ |
| `relatorios` | ❌ | ❌ | ❌ | ✅ se `mvp = false` | ✅ se `mvp = false` |

- ✅ Coberta por `permissoes.spec.ts` (visitante só lê; cidadão participa; conselheiro cria e não modera; ouvidor modera e designa e não administra; relatórios fora do MVP).

### Onde as permissões são aplicadas
| Permissão | Tela / ação |
|---|---|
| `participar` | votar em enquete (`EnqueteStore`), responder tópico (`topico-page`), cards de início e enquetes |
| `criar` | criar tópico e enquete; aba de tópicos não publicados; tela de atualizar tópico (pré-filtro) |
| `moderar` | ações de moderação no fórum e nas enquetes (ex.: excluir) |
| `designarPapeis` | menu "Papéis"/"Administração" e a tela `/administracao`; mudar papel de contas (ouvidor não mexe em outro ouvidor) |
| `administrar` | rótulo "Administração", seções exclusivas, excluir cadastro, atribuir papel `MODERADOR` |
| `relatorios` | menu e tela `/relatorios` (no modo MVP a tela mostra outra mensagem) |

- ✅ Telas restritas mostram `RestrictedAccess` ("Esta área é para …", perfil atual e link para `/entrar`) em vez de bloquear a rota.
- ✅ **Permissões por tópico vêm do backend**: o detalhe do tópico (`GET api/topicos/{id}`) traz `podeAtualizar` e `podePublicar`, usados pela página do tópico e pela edição (`topico.api.ts`).

## Inferências e limitações
- 🔶 Como o front não envia identidade, as permissões por tópico refletem o usuário simulado do **backend**, não o perfil escolhido na barra "Ver como". As duas simulações podem divergir.
- 🔶 A proteção no front é só de interface; a autorização efetiva depende do backend (não analisado).
- ❓ Provedor e fluxo da autenticação real (gov.br via OIDC? Keycloak da casa?) não definidos no código.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Arquitetura|Arquitetura]] (token `FEATURES`)

## Pendências e próximo passo
- Pendências 3 e 4 do [[01-Sistemas/Conselho-Usuarios/Frontend/99-Controle/Conselho-Usuarios-Frontend-Pendencias|controle]].

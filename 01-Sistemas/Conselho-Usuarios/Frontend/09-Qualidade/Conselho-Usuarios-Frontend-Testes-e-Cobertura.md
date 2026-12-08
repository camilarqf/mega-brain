---
type: quality
aliases:
  - "Testes e cobertura — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - angular.json
  - tsconfig.spec.json
  - src/app/app.spec.ts
  - src/app/pages.smoke.spec.ts
  - src/app/core/auth/permissoes.spec.ts
  - src/app/features/enquetes/enquete.rules.spec.ts
  - src/app/features/forum/forum.rules.spec.ts
  - src/app/features/forum/forum.store.spec.ts
  - src/app/shared/ui/avatar.spec.ts
  - src/app/shared/ui/sign-in.spec.ts
---
# Testes e cobertura — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Registrar a estratégia de testes, o que está coberto e o estado da suíte no commit analisado.

## Evidências
- Arquivos de `sources` no commit `4bd3610`.
- Execuções em 2026-12-08: `npx tsc -p tsconfig.spec.json --noEmit` → **19 erros** (4 em `forum.rules.spec.ts`, 15 em `forum.store.spec.ts`); `npx ng test --watch=false` → **falha na compilação** (plugin `angular-compiler`), nenhum teste executado.

## Informações confirmadas

### Ferramentas
- ✅ Vitest 4 + jsdom pelo builder `@angular/build:unit-test` (`npm test`); tipos `vitest/globals` (`tsconfig.spec.json`). Não há configuração de cobertura nem testes end-to-end.

### Suíte (8 arquivos, 41 casos)
| Arquivo | Casos | Cobre |
|---|---|---|
| `app.spec.ts` | 3 | shell: cria a aplicação, nome no cabeçalho, "Entrar" para visitante |
| `pages.smoke.spec.ts` | 12 | renderização das telas principais por perfil (início, fórum, tópico, criar tópico, enquetes, conta, candidatura, relatórios, administração) |
| `core/auth/permissoes.spec.ts` | 5 | matriz de permissões por perfil e modo MVP |
| `features/enquetes/enquete.rules.spec.ts` | 4 | resultados/líder, textos de prazo, opções vazias |
| `features/forum/forum.rules.spec.ts` | 9 | validação de tópico e resposta, encerramento, filtro de tópicos |
| `features/forum/forum.store.spec.ts` | 5 | rascunhos, publicação pelo autor, paginação, criação, resposta institucional |
| `shared/ui/avatar.spec.ts` | 3 | inicial, acento, ícone sem nome |
| `shared/ui/sign-in.spec.ts` | 4 | texto gov.br, logo, tecla Espaço |

### Estado na branch analisada
- ✅ `forum.rules.spec.ts` e `forum.store.spec.ts` usam membros removidos pela integração com o backend (`filtrarTopicos`, `autorId`, `load`, `items`, `find`, `canPublish`, `publicar`, `publicados`, `paginaAtual`, `filtrados`, `responder`): **não compilam** e impedem a execução de toda a suíte.
- 🔶 `sign-in.spec.ts` ainda espera a variante com logo (`appSignIn="logo"`, `.cu-signin__logo`), removida nesta branch; deve falhar quando a suíte voltar a rodar.
- 🔶 `pages.smoke.spec.ts` espera 8 tópicos e respostas do fórum vindos dos dados fictícios; com o fórum agora em HTTP, provavelmente precisará de `HttpClient` de teste.

## Inferências e limitações
- 🔶 Na `release/topicos-forum` (fórum em memória) a suíte devia compilar; a quebra veio com a integração.
- ❓ Cobertura percentual não medida.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/09-Qualidade/Conselho-Usuarios-Frontend-Debitos-Tecnicos|Débitos técnicos]] · [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Forum|Regras do fórum]]

## Pendências e próximo passo
- Reavaliar após a correção dos testes na `feature/integracaoInicial` (skill `atualizar-documentacao`).

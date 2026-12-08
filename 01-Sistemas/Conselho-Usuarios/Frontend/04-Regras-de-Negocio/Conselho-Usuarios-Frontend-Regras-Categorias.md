---
type: business-rule
aliases:
  - "Regras de categorias temáticas — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/categorias/categoria.rules.ts
  - src/app/features/categorias/categoria.store.ts
  - src/app/features/administracao/sections/categorias-section.ts
---
# Regras de categorias temáticas — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · Módulo: [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Categorias|Categorias]]

## Objetivo
Regras de cadastro e uso das categorias temáticas.

## Evidências
- `categoria.rules.ts` (`validarNovaCategoria`), `categoria.store.ts` e `categorias-section.ts`, commit `4bd3610`.

## Informações confirmadas
| # | Condição | Efeito |
|---|---|---|
| C1 | nome da nova categoria com menos de 3 caracteres (sem espaços nas pontas) | "Use pelo menos 3 caracteres." |
| C2 | já existe categoria com o mesmo nome, sem diferenciar maiúsculas | "Já existe uma categoria com esse nome." |
| C3 | categoria cadastrada | entra como **ativa** |
| C4 | categoria desativada | some das opções de criação de tópico (e enquete, pelo texto da tela); o que já foi publicado continua no ar |
| C5 | desativar a categoria que está filtrando o fórum | o filtro do fórum é limpo |
| C6 | gerenciar categorias | só Administrador (aba "Categorias") |

- ✅ Tópicos só aceitam categorias ativas (regra F3 em [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Forum|Regras do fórum]]).

## Inferências e limitações
- 🔶 C1–C5 rodam só sobre a lista em memória; o backend ainda não recebe cadastro nem ativação (ver o módulo).
- ❓ Não há regra de exclusão de categoria.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Administracao|Módulo Administração]]

## Pendências e próximo passo
- Pendência 5 do controle.

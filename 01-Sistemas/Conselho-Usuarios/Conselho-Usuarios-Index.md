---
type: index
aliases:
  - "Conselho de Usuários — índice do sistema"
system: Conselho-Usuarios
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
---
# Conselho de Usuários — índice do sistema

## Objetivo
Ponto de entrada do sistema de negócio **Conselho-Usuarios** ("Interface web do sistema Conselho de Usuários da Controladoria-Geral do Distrito Federal", segundo o `README.md` do frontend). Frontend e backend estão em análise (ver [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Repositorios|Repositórios]]).

## Evidências
- Cadastro: [[Catalogo-de-Sistemas|Catálogo de sistemas]] (ID `Conselho-Usuarios`, cadastrado em 2026-12-08 com aprovação do usuário).
- Documentação técnica do frontend: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] (commit `4bd3610`, branch `feature/integracaoInicial`, ainda não mergeada).
- Documentação técnica do backend: [[01-Sistemas/Conselho-Usuarios/Backend/Conselho-Usuarios-Backend-Index|Índice do Backend]] (commit `6f721d3`, branch `release/topicos-forum`).

## Informações confirmadas
- ✅ SPA Angular 21 com as áreas: início, fórum (tópicos), enquetes, relatórios, administração (candidaturas, contas, categorias temáticas, termos) e conta (entrar, minha conta, candidatura a conselheiro). Fonte: `src/app/app.routes.ts`.
- ✅ Perfis de uso no frontend: Cidadão (`USUARIO`), Conselheiro, Ouvidor (`MODERADOR`) e Administrador. Fonte: `src/app/core/auth/papel.ts`.
- ✅ No commit analisado, só o fórum e a listagem de categorias temáticas chamam o backend (`api/topicos`, `api/categorias-tematicas`); as demais áreas usam dados em memória.
- ✅ Backend: API REST Java 25 / Spring Boot 4.1, monólito modular (Spring Modulith) com DDD, CQRS e trilha de auditoria; no commit `6f721d3` só tem casos de uso de tópicos do fórum e listagem de categorias. Fonte: `README.md` e `package-info.java` do backend.

## Inferências e limitações
- 🔶 O objetivo de negócio (participação de cidadãos em conselhos de usuários de serviços públicos do DF, com fórum, enquetes e designação de conselheiros) foi deduzido das telas e dos dados fictícios; não há documento de negócio no repositório.
- ❓ Dono do sistema não identificado.

## Componentes
| Componente | Estado | Entrada |
|---|---|---|
| `conselho-usuarios-frontend` | analisado (lotes 1 a 6, leitura estática + checagem de tipos e execução dos testes, cobertura parcial) | [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] |
| `conselho-usuarios-backend` | em análise (lote 1 de 6, leitura estática, cobertura parcial) | [[01-Sistemas/Conselho-Usuarios/Backend/Conselho-Usuarios-Backend-Index|Índice do Backend]] |

## Relacionamentos
- [[Mapa-de-Integracoes|Mapa de integrações]] (integração Frontend → Backend: [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|nota canônica]])

## Pendências e próximo passo
- Ver [[01-Sistemas/Conselho-Usuarios/Frontend/99-Controle/Conselho-Usuarios-Frontend-Pendencias|Pendências do Frontend]]. Ver também [[01-Sistemas/Conselho-Usuarios/Backend/99-Controle/Conselho-Usuarios-Backend-Pendencias|Pendências do Backend]]. Próximos passos: frontend concluído (responder as pendências e reavaliar após o merge da `feature/integracaoInicial`); lote 2 do backend (domínio e persistência).

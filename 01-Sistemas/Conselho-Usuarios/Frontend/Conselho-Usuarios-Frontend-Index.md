---
type: index
aliases:
  - "Conselho-Usuarios — Frontend (índice)"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
---
# Conselho-Usuarios — Frontend (índice)

Sistema: [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Index|Conselho-Usuarios]] · [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Repositorios|Repositórios]]

> MOC do **conselho-usuarios-frontend** (commit `4bd3610`, branch `feature/integracaoInicial`, ainda não mergeada). Legenda: ✅ confirmado no código · 🔶 inferência · ❓ não identificado.

## O que é
✅ SPA Angular 21 (standalone, zoneless, signals) com PrimeNG 21, organizada em `core/`, `shared/` e uma pasta por funcionalidade em `features/`. Só o fórum e a listagem de categorias falam com o backend (`api/topicos`, `api/categorias-tematicas`); o resto usa dados fictícios em memória. Não há autenticação real: o usuário é simulado por uma barra de desenvolvimento.
Evidência: `package.json`, `README.md`, `src/app/app.routes.ts`, `src/app/app.config.ts`, `src/app/features/*/*.api.ts`.

## Mapa

### 01 — Visão geral
- [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Stack-e-Dependencias|Stack-e-Dependencias]] · [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Arquitetura|Arquitetura]] · [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Build-Deploy-e-Ambientes|Build-Deploy-e-Ambientes]]

### 03 — Módulos de tela
| Módulo | Fonte de dados |
|---|---|
| [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Fórum]] | API (`api/topicos`) |
| [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Categorias|Categorias]] | API (listagem) + memória (cadastro e ativação) |
| [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Enquetes|Enquetes]] | memória |
| [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Administracao|Administração]] | memória |
| [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Conta|Conta]] | memória (usuário simulado) |
| [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Inicio-e-Relatorios|Início e Relatórios]] | agregam fórum (API) e enquetes (memória); relatórios com números fixos |

### 04 — Regras de negócio
- [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Forum|Regras-Forum]] · [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Enquetes|Regras-Enquetes]] · [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Categorias|Regras-Categorias]] · [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Candidaturas-e-Papeis|Regras-Candidaturas-e-Papeis]]

### 07 — Integrações
- [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|Integracao-API-Backend]] · [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Catalogo-de-Chamadas-a-API|Catalogo-de-Chamadas-a-API]]

### 08 — Segurança
- [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis-e-Permissoes]]

### 09 — Qualidade
- [[01-Sistemas/Conselho-Usuarios/Frontend/09-Qualidade/Conselho-Usuarios-Frontend-Testes-e-Cobertura|Testes-e-Cobertura]] · [[01-Sistemas/Conselho-Usuarios/Frontend/09-Qualidade/Conselho-Usuarios-Frontend-Debitos-Tecnicos|Debitos-Tecnicos]]

### 99 — Controle
- [[01-Sistemas/Conselho-Usuarios/Frontend/99-Controle/Conselho-Usuarios-Frontend-Registro-de-Analise|Registro-de-Analise]] · [[01-Sistemas/Conselho-Usuarios/Frontend/99-Controle/Conselho-Usuarios-Frontend-Pendencias|Pendencias]]

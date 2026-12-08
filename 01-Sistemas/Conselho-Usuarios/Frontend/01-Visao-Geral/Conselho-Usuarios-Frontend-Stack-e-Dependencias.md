---
type: reference
aliases:
  - "Stack e dependências — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - package.json
  - .nvmrc
  - angular.json
  - README.md
---
# Stack e dependências — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Registrar linguagem, framework, bibliotecas e ferramentas do frontend.

## Evidências
- `package.json`, `.nvmrc`, `angular.json` e seção "Tecnologias" do `README.md`, commit `4bd3610`.

## Informações confirmadas
| Item | Versão | Uso |
|---|---|---|
| Angular (`core`, `common`, `router`, `forms`, `platform-browser`, `cdk`) | `~21.2.0` | Framework (standalone, zoneless, signals; Signal Forms) |
| PrimeNG + `@primeuix/themes` | `~21.1.10` / `^2.0.3` | Única biblioteca de componentes visuais; tema `ConselhoPreset` |
| RxJS | `~7.8.0` | Usado pontualmente (`firstValueFrom` nas chamadas HTTP, eventos do router) |
| TypeScript | `~5.9.2` | Linguagem |
| Node.js | `24.22.2` (`.nvmrc`) | Build; npm `11.19.1` (`packageManager`) |
| `@angular/build` (builder `application` e `unit-test`) | `~21.2.0` | Build e testes |
| Vitest + jsdom | `^4.0.8` / `^27.0.0` | Testes unitários |
| Prettier | `^3.8.1` | Formatação (`.prettierrc`) |
| Nginx (imagem `nginx:alpine`) | — | Servidor em produção (ver [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Build-Deploy-e-Ambientes|Build, deploy e ambientes]]) |

- ✅ Orçamentos de build de produção: inicial com aviso em 500 kB e erro em 1 MB; estilo por componente com aviso em 4 kB e erro em 8 kB (`angular.json`).
- ✅ Fonte própria Rawline (pesos 600 e 900) em `src/styles/fonts/`, licença OFL.

## Inferências e limitações
- ✅ Decisão documentada no `README.md`: **não atualizar o PrimeNG para a 22** (passou a ter licença comercial); por isso o projeto fica no Angular 21 LTS.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Arquitetura|Arquitetura]]

## Pendências e próximo passo
- Nenhuma.

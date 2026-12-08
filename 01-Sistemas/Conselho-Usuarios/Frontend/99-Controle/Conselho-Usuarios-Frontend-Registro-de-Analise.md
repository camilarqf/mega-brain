---
type: analysis-log
aliases:
  - "Registro de análise — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
commit_data: 2026-12-02
branch: feature/integracaoInicial
---
# Registro de análise — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · [[01-Sistemas/Conselho-Usuarios/Frontend/99-Controle/Conselho-Usuarios-Frontend-Pendencias|Pendências]]

## Objetivo
Controlar os lotes da análise (retomável por outra sessão).

## Evidências
- Repositório `conselho-usuarios-frontend`, commit `4bd361086a85e6e96a9186fa797198dbc902c044` (2026-12-02, "Integração inicial frontend"), branch `feature/integracaoInicial`, 5 commits. Árvore de trabalho limpa.
- Leitura estática, mais `npx tsc -p tsconfig.app.json --noEmit` (sem erros) e `npx tsc -p tsconfig.spec.json --noEmit` (falha; ver lote 6).
- Decisões do usuário (2026-12-08): ID `Conselho-Usuarios`; publicação "validar antes"; documentar a `feature/integracaoInicial` (não mergeada); plano de 6 lotes, um por vez.

## Informações confirmadas
| Lote | Escopo | Notas | Estado |
|---|---|---|---|
| 1 | cadastro, índices, stack, arquitetura, build/deploy, controle | [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Index|Index do sistema]], [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Repositorios|Repositórios]], [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Index do Frontend]], [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Stack-e-Dependencias|Stack]], [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Arquitetura|Arquitetura]], [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Build-Deploy-e-Ambientes|Build/deploy]] | concluído |
| 2 | segurança: perfis, permissões, flags | [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]] | concluído |
| 3 | módulos de tela | [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Fórum]], [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Categorias|Categorias]], [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Enquetes|Enquetes]], [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Administracao|Administração]], [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Conta|Conta]], [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Inicio-e-Relatorios|Início e Relatórios]] | concluído |
| 4 | regras de negócio | [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Forum|Fórum]], [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Enquetes|Enquetes]], [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Categorias|Categorias]], [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Candidaturas-e-Papeis|Candidaturas e papéis]] | concluído |
| 5 | integração com o backend | [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|Integração]], [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Catalogo-de-Chamadas-a-API|Catálogo de chamadas]]; `Mapa-de-Integracoes` (1 linha) | concluído |
| 6 | qualidade | [[01-Sistemas/Conselho-Usuarios/Frontend/09-Qualidade/Conselho-Usuarios-Frontend-Testes-e-Cobertura|Testes e cobertura]], [[01-Sistemas/Conselho-Usuarios/Frontend/09-Qualidade/Conselho-Usuarios-Frontend-Debitos-Tecnicos|Débitos técnicos]] | concluído |

**Alterações em notas existentes (2026-12-08)**: `Catalogo-de-Sistemas` (1 linha nova, ID `Conselho-Usuarios`); `Mapa-de-Integracoes` (1 linha nova, lote 5).

**Cobertura do lote 1**: lidos integralmente `package.json`, `.nvmrc`, `angular.json` (build/serve/test), `README.md`, `.docker/Dockerfile`, `.docker/nginx.conf`, `.jenkins-pipelines/*.yml`, `proxy.conf.json`, `src/main.ts`, `src/app/app.ts`, `app.html`, `app.config.ts`, `app.routes.ts`, `core/config/*`, `core/auth/papel.ts`, `core/layout/dev-toolbar.ts`, `features/forum/index.ts`, `features/categorias/index.ts`.

**Cobertura do lote 2**: lidos integralmente `core/auth/{auth.api,auth.store,papel,permissoes,permissoes.spec}.ts`, `core/layout/app-header.ts`, `core/layout/dev-toolbar.ts`, `shared/ui/sign-in.ts`, `shared/ui/restricted-access.ts`, `features/conta/conta.routes.ts`, `features/conta/pages/entrar-page.ts`; usos de `auth.can(...)` e busca por guardas/interceptores em `src/app`.

**Cobertura do lote 3**: lidos integralmente `forum/{forum.routes,forum.store,topico.api,models,index}.ts`, `forum/pages/*.ts`, `forum/ui/topico-form.*`, `categorias/*`, `administracao/{administracao-page,models,index}.ts`, `administracao/sections/categorias-section.ts`, `conta/**`, `inicio/inicio-page.ts`, `relatorios/relatorios-page.ts`, `shared/data/orgaos.ts`. **Só por trechos/assinaturas**: `enquetes/*` (store, api, models, routes), `administracao/data/*`, HTML de `enquetes/pages`, `administracao/sections/{contas,candidaturas,termos}-section`, `inicio-page.html`, `relatorios-page.html`.

**Cobertura do lote 4**: lidos integralmente `forum/forum.rules.ts`, `enquetes/enquete.rules.ts`, `categorias/categoria.rules.ts`, `administracao/candidatura.rules.ts`, `administracao/data/{conta,candidatura}.store.ts`, `administracao/data/candidatura.api.ts`, `shared/utils/validation.ts` e os trechos de `enquetes/{enquete.store,enquete.api}.ts` com votação, criação e remoção. Os testes `*.rules.spec.ts` ficam para o lote 6.

**Cobertura do lote 5**: lidos integralmente `forum/topico.api.ts`, `categorias/categoria.api.ts` e `errosDoBackend` (`forum.store.ts`); coleções Postman locais `postman/conselho-topicos` e `postman/conselho-tratamento-erros` (fora do repositório; autorizadas pelo usuário em 2026-12-08), usadas só como evidência do lado do backend.

**Cobertura do lote 6**: lidos os 8 `*.spec.ts` (casos e asserções principais); executados `npx tsc -p tsconfig.spec.json --noEmit` (19 erros) e `npx ng test --watch=false` (falha na compilação; nenhum teste rodou).

**Cobertura geral**: parcial. Não lidos em detalhe: HTML das telas de enquetes e das seções de contas, candidaturas e termos; `core/{confirm,notification,preferences,theme}`; `shared/ui/*` (exceto `sign-in`, `restricted-access`); estilos (`src/styles/`).

## Inferências e limitações
- A branch analisada está em revisão (Merge Request) e pode mudar antes do merge; reavaliar com `atualizar-documentacao`.

## Relacionamentos
- [[Catalogo-de-Sistemas|Catálogo]] · [[Mapa-de-Integracoes|Mapa de integrações]]

## Pendências e próximo passo
- Análise do frontend **concluída** (lotes 1 a 6). Próximo passo exato: (1) responder as pendências 1 a 11 do controle, começando pela 10 (contrato de erro); (2) após o merge da `feature/integracaoInicial`, rodar `git diff 4bd361086a85e6e96a9186fa797198dbc902c044..HEAD --stat` e usar a skill `atualizar-documentacao`; (3) quando o backend estiver documentado, comparar o [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Catalogo-de-Chamadas-a-API|catálogo de chamadas]] com os endpoints do backend e integrar os fluxos ponta a ponta.

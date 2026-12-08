---
type: architecture
aliases:
  - "Arquitetura — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - README.md
  - src/main.ts
  - src/app/app.ts
  - src/app/app.html
  - src/app/app.config.ts
  - src/app/app.routes.ts
  - src/app/core/config/features.ts
  - src/app/core/config/today.ts
  - src/app/features/forum/index.ts
  - src/app/features/categorias/index.ts
---
# Arquitetura — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Descrever a organização do código, as camadas de cada funcionalidade e o fluxo de dados.

## Evidências
- Seções "Estrutura do projeto" e "Padrões de código" do `README.md`; `src/main.ts` (`bootstrapApplication(App, appConfig)`); `src/app/app.config.ts`; `src/app/app.routes.ts`; árvore `src/app/` no commit `4bd3610`.

## Informações confirmadas

### Camadas de pastas
| Pasta | Conteúdo | Regra |
|---|---|---|
| `core/` | instanciado uma vez: `auth/` (usuário, papel, permissões), `config/` (`FEATURES`, `TODAY`), `confirm/`, `layout/` (barra do GDF, cabeçalho, trilha, rodapé, barra de dev), `notification/`, `preferences/` (tema, contraste, tamanho do texto), `theme/` | — |
| `shared/` | `ui/` (ícone, badge, aviso, estado vazio, campo rotulado, filtros, busca, login), `utils/` (datas, textos, validação), `data/` (órgãos) | sem regra de negócio; não importa `features` |
| `features/<feature>/` | `inicio`, `forum`, `enquetes`, `categorias`, `administracao`, `conta`, `relatorios` | uma feature só importa outra pelo `index.ts` |

### Camadas dentro de uma feature
| Arquivo | Papel |
|---|---|
| `<x>.api.ts` | acesso a dados: `HttpClient` (fórum, categorias) ou dados em memória (demais) |
| `<x>.store.ts` | estado em signals e ações; as telas usam a store, não a API |
| `<x>.rules.ts` | regras de negócio em funções puras |
| `models.ts` | tipos da feature |
| `pages/` | telas de rota, ligam store ↔ ui |
| `ui/` | componentes de apresentação (input/output), sem injetar stores |
| `index.ts` | interface pública (ex.: fórum exporta `ForumStore`, `Topico`, `TopicoCard`; categorias exporta `CategoriaStore`, `CategoriaTematica`) |

### Inicialização e shell
- ✅ `appConfig`: `provideHttpClient(withFetch())`, router com `withComponentInputBinding()` (parâmetros de rota viram `input()`) e rolagem ao topo, `LOCALE_ID` `pt-BR`, PrimeNG com `ConselhoPreset` e modo escuro por `[data-theme="dark"]`, traduções do PrimeNG e `MessageService` (toasts).
- ✅ Shell (`app.html`): barra de dev (se `FEATURES.devToolbar`), barra do GDF, cabeçalho, trilha, `<main id="main">` com `router-outlet`, rodapé, diálogo de confirmação e toast. A cada navegação o foco vai para `#main` (acessibilidade).
- ✅ Rotas raiz com carga sob demanda: `''` (início), `forum`, `enquetes`, `relatorios`, `administracao` e as rotas de `conta` (na raiz); `**` redireciona para `''`. Títulos com sufixo " · Conselho de Usuário" e `data.breadcrumb` para a trilha.

### Configuração global
- ✅ `FEATURES` (token): `mvp` (padrão `false`) e `devToolbar` (padrão `true`). `mvp` restringe permissões (ex.: relatórios); detalhes no lote 2.
- ✅ `TODAY` (token): data de hoje em ISO, injetável para as regras de datas (permite fixar a data em testes).

## Inferências e limitações
- 🔶 O padrão `api → store → pages/ui` foi desenhado para trocar a fonte de dados (memória → HTTP) sem mexer nas telas; o fórum e as categorias são os primeiros a migrar.
- ❓ No commit analisado, a `ForumStore` não segue a interface `items()`/`load()` descrita no `README.md` (usa `carregar`, `pageItems`, `abrir`); detalhes no módulo do fórum (lote 3) e nos débitos (lote 6).

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Stack-e-Dependencias|Stack e dependências]] · [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Build-Deploy-e-Ambientes|Build, deploy e ambientes]]

## Pendências e próximo passo
- Lote 3: uma nota de módulo por feature.

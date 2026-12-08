---
type: module
aliases:
  - "Módulo Categorias temáticas — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/categorias/categoria.api.ts
  - src/app/features/categorias/categoria.store.ts
  - src/app/features/categorias/categoria.rules.ts
  - src/app/features/categorias/models.ts
  - src/app/features/categorias/index.ts
  - src/app/features/administracao/sections/categorias-section.ts
---
# Módulo Categorias temáticas — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Categorias temáticas usadas para classificar tópicos (e enquetes). Feature sem rota própria: a gestão fica na aba "Categorias" da administração. **Fonte de dados: mista** — listagem pela API, cadastro e ativação em memória.

## Evidências
- Arquivos de `sources` no commit `4bd3610`.

## Informações confirmadas
- ✅ Modelo `CategoriaTematica`: `id`, `descricao`, `ativa`.
- ✅ `CategoriaApi.list()` → `GET api/categorias-tematicas` (resposta com `id` numérico e `descricao`); todas chegam como `ativa: true`.
- ✅ `CategoriaApi.create()` e `setAtiva()` **só alteram a lista em memória** (ids `c-100`, `c-101`…); nada é enviado ao backend.
- ✅ `CategoriaStore`: `items`, `ativas` (descrições), `ativasComId`, `load()` (carrega uma vez por sessão), `create(descricao)`, `alternarAtiva(id)`.
- ✅ Aba "Categorias" (só `administrar`): tabela com situação Ativa/Inativa, botão Ativar/Desativar e formulário "Nova categoria". Ao desativar a categoria que está filtrando o fórum, o filtro do fórum é limpo.
- ✅ Texto da tela: "Só as categorias ativas aparecem para quem cria tópicos e enquetes. Desativar não apaga nem esconde o que já foi publicado."

## Inferências e limitações
- 🔶 Como `list()` sobrescreve os dados e força `ativa: true`, desativar/cadastrar não sobrevive a um novo carregamento; a migração do cadastro para a API está incompleta.
- ❓ Se `GET api/categorias-tematicas` devolve só as ativas ou todas.

## Relacionamentos
- Usado por [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Módulo Fórum]] e exibido em [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Administracao|Módulo Administração]].

## Pendências e próximo passo
- Regras: [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Categorias|Regras de categorias]].

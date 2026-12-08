---
type: module
aliases:
  - "Módulo Fórum — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/forum/forum.routes.ts
  - src/app/features/forum/forum.store.ts
  - src/app/features/forum/topico.api.ts
  - src/app/features/forum/models.ts
  - src/app/features/forum/index.ts
  - src/app/features/forum/pages/forum-list-page.ts
  - src/app/features/forum/pages/forum-list-page.html
  - src/app/features/forum/pages/topico-page.ts
  - src/app/features/forum/pages/topico-page.html
  - src/app/features/forum/pages/criar-topico-page.ts
  - src/app/features/forum/pages/criar-topico-page.html
  - src/app/features/forum/pages/atualizar-topico-page.ts
  - src/app/features/forum/pages/atualizar-topico-page.html
  - src/app/features/forum/ui/topico-card.ts
  - src/app/features/forum/ui/topico-form.ts
  - src/app/features/forum/ui/topico-form.html
---
# Módulo Fórum — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Telas de tópicos do fórum: listar, ver, criar e atualizar. **Fonte de dados: API do backend** (`api/topicos`).

## Evidências
- Arquivos de `sources` no commit `4bd3610` (branch `feature/integracaoInicial`).

## Informações confirmadas

### Rotas (`/forum/...`)
| Rota | Tela | Acesso na interface |
|---|---|---|
| `/forum` | `ForumListPage` — lista paginada | todos; aba "não publicados" só com `criar` |
| `/forum/novo` | `CriarTopicoPage` | `criar` (senão `RestrictedAccess`) |
| `/forum/:id/atualizar` | `AtualizarTopicoPage` | `criar` + `podeAtualizar` do backend |
| `/forum/:id` | `TopicoPage` — detalhe | todos |

A rota `:id/atualizar` é declarada antes de `:id`.

### Store (`ForumStore`)
- ✅ Estado: lista da página (`pageItems`), recentes (`recentes`, 3 tópicos publicados), filtros (`categoria`, `busca`, `situacao` = publicados/não publicados, `pagina`), `totalItens`, `totalPublicados`, `carregando`, `erro`, `vazio`.
- ✅ `carregar()` busca a página no backend com os filtros atuais; descarta respostas atrasadas (contador `ultimaRequisicao`). Busca por texto com espera de 300 ms; 8 tópicos por página (`TOPICOS_POR_PAGINA`).
- ✅ `carregarRecentes()` alimenta a página inicial e o total de publicados dos relatórios.
- ✅ `abrir(id)` carrega o detalhe (com `podeAtualizar`/`podePublicar`) e as categorias; `obter(id)` carrega os dados para edição.
- ✅ `create(novo)` exige `criar`, valida e faz `POST`; `atualizar(id, dados)` exige `podeAtualizar`, valida e faz `PUT`. Erros do backend são tratados por `errosDoBackend`, que espera `campos`; o backend devolve `errors[]`, então hoje só o `detail` aparece (ver [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|Integração]]).
- ✅ Nome da categoria exibido é resolvido pelo id usando a `CategoriaStore`.

### Telas
- ✅ **Lista**: abas Publicados / Não publicados, filtro por categoria (chips das categorias ativas), busca, paginação PrimeNG, estados vazio/carregando/erro.
- ✅ **Criar**: formulário compartilhado `TopicoForm` (título, descrição, categoria, data de encerramento opcional) e botão "Salvar"; após salvar, vai para a aba de não publicados com a mensagem "Tópico salvo como Não publicado.".
- ✅ **Atualizar**: mesmo formulário; bloqueado quando o tópico já foi publicado ou quando o backend nega `podeAtualizar`.
- ✅ **Detalhe**: mostra título, descrição, categoria, datas e situação; botão "Atualizar" se `podeAtualizar`.

## Inferências e limitações
- ✅ **Ainda sem implementação** (mostram "Esta ação ainda não está disponível."): publicar, responder, excluir tópico e excluir resposta (`topico-page.ts`). São entregas futuras.
- ✅ Autor, órgão, curtidas, tags e respostas não vêm do backend; o front preenche vazio (`paraTopico` em `forum.store.ts`).
- 🔶 A visibilidade de tópicos não publicados para outros perfis depende do backend; o front não bloqueia o acesso direto por `/forum/:id`.

## Relacionamentos
- Usa [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Categorias|Módulo Categorias]].
- Usado por [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Inicio-e-Relatorios|Início e Relatórios]].
- Permissões: [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]].

## Pendências e próximo passo
- Regras: [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Forum|Regras do fórum]]. Contrato: [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Catalogo-de-Chamadas-a-API|Catálogo de chamadas]].

---
type: technical-debt
aliases:
  - "Débitos técnicos — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/forum/forum.store.ts
  - src/app/features/forum/topico.api.ts
  - src/app/features/forum/models.ts
  - src/app/features/forum/pages/atualizar-topico-page.ts
  - src/app/features/forum/pages/topico-page.ts
  - src/app/features/categorias/categoria.api.ts
  - src/app/features/categorias/categoria.store.ts
  - src/app/features/relatorios/relatorios-page.ts
  - src/app/features/enquetes/enquete.store.ts
  - src/app/core/layout/app-header.ts
  - src/app/core/auth/auth.api.ts
  - src/app/shared/utils/validation.ts
---
# Débitos técnicos — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Reunir riscos e melhorias encontrados nos lotes 1 a 6, separados dos fatos descritos nas demais notas. Prioridade sugerida pela análise, não pelo time.

## Evidências
- Arquivos de `sources` no commit `4bd3610` (branch `feature/integracaoInicial`, em revisão); coleções Postman locais para os itens de contrato.

## Informações confirmadas

### Alta
| # | Débito | Onde | Impacto |
|---|---|---|---|
| D1 | Suíte de testes não compila | `forum.rules.spec.ts`, `forum.store.spec.ts` (e `sign-in.spec.ts` desatualizado) | nenhum teste roda; ver [[01-Sistemas/Conselho-Usuarios/Frontend/09-Qualidade/Conselho-Usuarios-Frontend-Testes-e-Cobertura|Testes]] |
| D2 | Contrato de erro divergente: front lê `campos`, backend devolve `errors[]` | `errosDoBackend` em `forum.store.ts` | erros de validação do backend aparecem só como mensagem genérica |
| D3 | Categorias metade API, metade memória; `list()` força `ativa: true` | `categoria.api.ts` | cadastro e desativação se perdem; categoria inativa pode aparecer no formulário |
| D4 | Sem autenticação; usuário simulado do front independente do usuário simulado do backend | `auth.api.ts`; permissões `podeAtualizar`/`podePublicar` | telas e permissões do backend podem divergir durante testes |

### Média
| # | Débito | Onde |
|---|---|---|
| D5 | `CategoriaStore.load()` marca como carregado antes do `await`; falha deixa a lista vazia até recarregar a página | `categoria.store.ts` |
| D6 | Erros engolidos em `carregarRecentes()` e `abrir()` (aparecem como "0 tópicos" ou "Tópico não encontrado") | `forum.store.ts` |
| D7 | Tela de atualizar fica presa em "Carregando o tópico…" se as categorias falharem | `atualizar-topico-page.ts` |
| D8 | Relatórios: total de tópicos ignora o órgão selecionado; demais números fixos no código | `relatorios-page.ts` |
| D9 | Limite do título diferente: 100 no front, 200 no backend | `forum.rules.ts` × backend |
| D10 | Ações futuras (responder, excluir, publicar) exibidas na tela com aviso de indisponível | `topico-page.ts` |
| D11 | Remover enquete sem checagem de permissão na store (só a tela filtra) | `enquete.store.ts` |

### Baixa (manutenção)
| # | Débito | Onde |
|---|---|---|
| D12 | `ForumStore` não segue a interface `items()`/`load()` do `README.md`; nomes misturam português e inglês (`carregar`, `obter`, `abrir`, `pageItems`, `create`) | `forum.store.ts`, `topico.api.ts` |
| D13 | Duplicações: fluxo de `create`/`atualizar`; `obter`/`obterDetalhe` com o mesmo `GET`; `ativas`/`ativasComId` | `forum.store.ts`, `topico.api.ts`, `categoria.store.ts` |
| D14 | Três formatos do mesmo tópico (`Topico`, `TopicoResumo`/`TopicoDetalhe`, `TopicoEdicao`); `paraTopico` preenche autor, órgão, curtidas, tags e respostas com vazio | `models.ts`, `forum.store.ts` |
| D15 | Botão "Entrar" do cabeçalho recria à mão o componente `SignIn` (perde comportamento e muda o texto) | `app-header.ts` |
| D16 | `paraRequisicao` sem tipo de retorno; filtro de linguagem ofensiva com lista fixa e curta | `topico.api.ts`, `validation.ts` |

## Inferências e limitações
- 🔶 Vários itens (D1, D5–D7, D12–D15) foram introduzidos pela integração da `feature/integracaoInicial` e podem ser corrigidos antes do merge; reavaliar após o merge.
- 🔶 A prioridade é sugestão da análise.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|Integração com o backend]] · [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]] · [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Módulo Fórum]]

## Pendências e próximo passo
- Revisar com o time a prioridade de D1 a D4.

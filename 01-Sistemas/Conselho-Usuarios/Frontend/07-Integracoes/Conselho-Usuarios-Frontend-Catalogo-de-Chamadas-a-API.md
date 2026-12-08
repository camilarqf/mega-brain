---
type: integration
aliases:
  - "Catálogo de chamadas à API — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
consumer: Conselho-Usuarios
provider: Conselho-Usuarios
sources:
  - src/app/features/forum/topico.api.ts
  - src/app/features/categorias/categoria.api.ts
---
# Catálogo de chamadas à API — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · Integração: [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|Frontend → Backend]]

## Objetivo
Listar cada chamada que o frontend faz ao backend, com os campos enviados e lidos (lado consumidor).

## Evidências
- `topico.api.ts` e `categoria.api.ts`, commit `4bd3610`. Status esperados conferidos nas coleções Postman locais.

## Informações confirmadas
| # | Método e caminho | Função no front | Envia | Lê | Sucesso (Postman) |
|---|---|---|---|---|---|
| 1 | `GET api/categorias-tematicas` | `CategoriaApi.list` | — | lista de `{ id, descricao }` | 200 |
| 2 | `GET api/topicos` | `TopicoApi.listar` | query `situacao` (`PUBLICADO`/`NAO_PUBLICADO`), `pagina` (base 0), `tamanho`, opcionais `categoria` e `busca` | `{ itens: TopicoResponse[], totalItens }` | 200 |
| 3 | `GET api/topicos/{id}` | `TopicoApi.obter` (edição) e `obterDetalhe` (página) | — | `TopicoResponse` + `podeAtualizar`, `podePublicar` | 200 |
| 4 | `POST api/topicos` | `TopicoApi.create` | `{ categoria: number, titulo, descricao, encerramento: ISO | null }` | `{ id: number }` | 201 |
| 5 | `PUT api/topicos/{id}` | `TopicoApi.atualizar` | mesmo corpo do `POST` | — | 204 |

`TopicoResponse` lido pelo front: `id` (number), `categoria` (number, id), `titulo`, `descricao`, `situacao`, `encerramento` (instante ou `null`), `criadoEm` (instante).

## Inferências e limitações
- ✅ Existe no backend `POST api/topicos/{id}/publicar` (204; 409 `TOPICO_NAO_PUBLICAVEL`), segundo as coleções Postman, mas **o frontend ainda não chama** (publicação é entrega futura).
- ❓ O `TopicoResponse` não traz autor nem data de última atualização; se o backend os tem, não foi verificado.
- ❓ Cadastro e ativação de categorias não têm chamada (ficam em memória no front).

## Relacionamentos
- [[Mapa-de-Integracoes|Mapa de integrações]] · [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Módulo Fórum]]

## Pendências e próximo passo
- Comparar com o catálogo de endpoints do backend quando ele for documentado.

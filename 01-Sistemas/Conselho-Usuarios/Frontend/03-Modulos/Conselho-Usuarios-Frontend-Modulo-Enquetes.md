---
type: module
aliases:
  - "Módulo Enquetes — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/enquetes/enquetes.routes.ts
  - src/app/features/enquetes/enquete.store.ts
  - src/app/features/enquetes/enquete.api.ts
  - src/app/features/enquetes/models.ts
---
# Módulo Enquetes — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Enquetes de opinião sobre serviços públicos: listar, votar, criar e remover. **Fonte de dados: memória** (4 enquetes fictícias em `enquete.api.ts`); nada é enviado ao backend.

## Evidências
- Arquivos de `sources` no commit `4bd3610`. Templates das telas lidos só por trechos.

## Informações confirmadas
| Rota | Tela | Acesso na interface |
|---|---|---|
| `/enquetes` | `EnqueteListPage` | todos; votar com `participar`; criar com `criar`; moderar com `moderar` |
| `/enquetes/nova` | `CriarEnquetePage` | `criar` |

- ✅ Modelo `Enquete`: título, descrição, pergunta, órgão, categoria, situação (`ATIVA`, `ENCERRANDO`, `ENCERRADA`), data final, opções com votos, `minhaResposta` e `retorno` do órgão (data, responsável, decisão, justificativa).
- ✅ `EnqueteStore`: `load()`, `votar(id, opcao)` (exige `participar`), `create(nova)` (exige `criar`), `remove(id)`; filtros Todas/Ativas/Encerrando/Encerradas e busca; `abertas`, `filtradas`, `totalParticipacoes`; `showRetornos()` (usado pela página inicial para mostrar um exemplo de retorno do órgão).

## Inferências e limitações
- 🔶 O "retorno do órgão" indica que o órgão responde formalmente ao resultado da enquete; não há tela para registrar esse retorno.
- ❓ Comportamento detalhado das telas (HTML) não lido nesta análise.

## Relacionamentos
- Usado por [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Inicio-e-Relatorios|Início e Relatórios]].

## Pendências e próximo passo
- Regras: [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Enquetes|Regras de enquetes]].

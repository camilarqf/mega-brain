---
type: business-rule
aliases:
  - "Regras do fórum — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/forum/forum.rules.ts
  - src/app/features/forum/forum.store.ts
  - src/app/shared/utils/validation.ts
---
# Regras do fórum — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · Módulo: [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Fórum]]

## Objetivo
Regras de tópicos aplicadas no frontend (validação antes de enviar ao backend e classificação de estado).

## Evidências
- `forum.rules.ts` (`validarTopico`, `validarResposta`, `ehRascunho`, `estaEncerrado`, `respondidoPelaOuvidoria`, `LIMITES`) e `forum.store.ts` (`create`, `atualizar`, `validar`), commit `4bd3610`.

## Informações confirmadas

### Validação de tópico (`validarTopico`) — vale para criar e atualizar
| # | Condição | Efeito (mensagem) |
|---|---|---|
| F1 | título com menos de 5 ou mais de 100 caracteres (sem espaços nas pontas) | erro no título |
| F2 | descrição com menos de 20 ou mais de 2.000 caracteres | erro na descrição |
| F3 | categoria vazia ou que não esteja entre as **ativas** | "Escolha uma categoria temática." |
| F4 | data de encerramento informada e **menor ou igual a hoje** | "A data de encerramento precisa ser depois de hoje (dd/mm/aaaa)." |
| F5 | descrição válida em tamanho, mas título ou descrição com termo da lista de linguagem ofensiva | "A descrição tem linguagem ofensiva. Revise antes de salvar." |

- ✅ A data de encerramento é **opcional** (F4 só se aplica quando preenchida).
- ✅ Com qualquer erro, nada é enviado ao backend.
- 🔶 Erros de validação devolvidos pelo backend não aparecem por campo hoje (divergência de contrato; ver [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Integracao-API-Backend|Integração]]). O backend aceita título de até 200 caracteres.

### Permissões nas ações
| # | Ação | Condição |
|---|---|---|
| F6 | criar tópico | usuário com permissão `criar` (Conselheiro, Ouvidor, Administrador) |
| F7 | atualizar tópico | backend informa `podeAtualizar` no detalhe do tópico |
| F8 | ver aba "não publicados" | permissão `criar` |

### Estados
- ✅ Situações: `NAO_PUBLICADO` (rascunho) e `PUBLICADO`. Tópico novo é sempre salvo como Não publicado no fluxo atual.
- ✅ `estaEncerrado`: há data de encerramento e ela é anterior a hoje.
- ✅ `respondidoPelaOuvidoria`: existe resposta marcada como institucional.

### Respostas (`validarResposta`, ainda sem uso na tela)
- ✅ 2 a 2.000 caracteres e sem linguagem ofensiva.

## Inferências e limitações
- 🔶 A verificação de linguagem ofensiva é uma lista curta e fixa de termos (expressão regular em `validation.ts`); parece provisória.
- ❓ Na edição, um rascunho cuja categoria foi desativada ou cuja data de encerramento já passou não pode ser salvo sem alterar esses campos; não está claro se é intencional.
- 🔶 A regra definitiva (inclusive quem pode editar e a associação com o autor) fica no backend, não analisado.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]] · [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Categorias|Regras de categorias]]

## Pendências e próximo passo
- Pendência 7 do controle (edição de rascunho com categoria inativa ou data vencida).

---
type: module
aliases:
  - "Módulo Conta — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
tags:
  - autenticacao
  - dados-pessoais
sources:
  - src/app/features/conta/conta.routes.ts
  - src/app/features/conta/pages/entrar-page.ts
  - src/app/features/conta/pages/conta-page.ts
  - src/app/features/conta/pages/candidatura-page.ts
  - src/app/features/conta/pages/candidatura-page.html
---
# Módulo Conta — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Entrada (login simulado), dados da conta do usuário e candidatura a conselheiro. **Fonte de dados: memória** (usuário simulado e `CandidaturaStore`).

## Evidências
- Arquivos de `sources` no commit `4bd3610`.

## Informações confirmadas
| Rota | Tela | Comportamento |
|---|---|---|
| `/entrar` | `EntrarPage` | explica o login gov.br e os dados compartilhados; botão "Simular retorno do gov.br"; se já autenticado, vai para `/conta` |
| `/conta` | `ContaPage` | mostra nome, CPF mascarado, nível gov.br e papel (com a designação); botão "Sair"; para cidadão fora do MVP, convite ou situação da candidatura |
| `/candidatura` | `CandidaturaPage` | formulário de candidatura (órgão, motivação, disponibilidade, aceite do termo); só cidadão autenticado sem papel; fora do MVP |

- ✅ Os órgãos da candidatura vêm da lista fixa `shared/data/orgaos.ts`, sem a "Ouvidoria-Geral do DF".
- ✅ Com candidatura já enviada, a tela redireciona para `/conta`, que mostra "Em análise desde …" com o selo "Proposta · fluxo a definir".
- ✅ Texto da conta: "Nome, CPF e nível vêm do gov.br. Para corrigir, atualize no próprio gov.br."

## Inferências e limitações
- 🔶 O fluxo de candidatura é marcado na própria tela como proposta ("fluxo a definir").

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]] · [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Administracao|Módulo Administração]] (análise da candidatura)

## Pendências e próximo passo
- Regras: [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Candidaturas-e-Papeis|Regras de candidaturas e papéis]].

---
type: business-rule
aliases:
  - "Regras de candidaturas e papéis — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/administracao/candidatura.rules.ts
  - src/app/features/administracao/data/candidatura.store.ts
  - src/app/features/administracao/data/candidatura.api.ts
  - src/app/features/administracao/data/conta.store.ts
  - src/app/features/conta/pages/candidatura-page.ts
---
# Regras de candidaturas e papéis — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · Módulos: [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Administracao|Administração]], [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Conta|Conta]]

## Objetivo
Regras da candidatura a conselheiro e da designação de papéis (dados em memória; fluxo de candidatura marcado na tela como "proposta").

## Evidências
- Arquivos de `sources`, commit `4bd3610`.

## Informações confirmadas

### Candidatura a conselheiro
| # | Condição | Efeito |
|---|---|---|
| K1 | quem envia não é cidadão autenticado sem papel (`USUARIO`) | envio recusado ("Só cidadãos sem papel podem se candidatar") |
| K2 | motivação com menos de 50 caracteres | "Conte um pouco mais: faltam N caracteres (mínimo 50)." |
| K3 | motivação com mais de 1.000 caracteres | "Use no máximo 1.000 caracteres. Remova N." |
| K4 | termo não aceito | "Marque a concordância com o termo para enviar." |
| K5 | candidatura válida | criada `EM_ANALISE` com a data de hoje; o cidadão vê "Em análise desde …" |
| K6 | aprovar | o usuário passa a `CONSELHEIRO` e a candidatura fica `APROVADA` |
| K7 | recusar | candidatura `RECUSADA` com motivo (padrão: "Perfil não atende aos critérios do conselho neste momento.") |

- ✅ Disponibilidades: "Reuniões mensais, de dia", "Reuniões mensais, à noite", "Só participação on-line". Órgãos: lista fixa, sem a Ouvidoria-Geral do DF.
- ✅ Candidatura fica fora do modo MVP.

### Designação de papéis
| # | Condição | Efeito |
|---|---|---|
| P1 | Administrador | pode alterar o papel de qualquer conta e atribuir `USUARIO`, `CONSELHEIRO` ou `MODERADOR` |
| P2 | Ouvidor (`designarPapeis`, sem `administrar`) | não altera contas que são `MODERADOR`; atribui só `USUARIO` ou `CONSELHEIRO` |
| P3 | designação feita | registra quem designou e a data |
| P4 | excluir cadastro | só Administrador |
| P5 | papel `ADMINISTRADOR` | não é designável pela tela |

## Inferências e limitações
- 🔶 Não há impedimento a uma segunda candidatura depois de recusada; `minha` só considera candidaturas em análise.
- ❓ Regras oficiais de designação (mandato, limite de conselheiros por órgão) não aparecem no código.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]]

## Pendências e próximo passo
- Confirmar com o time o fluxo definitivo da candidatura ("fluxo a definir" na tela).

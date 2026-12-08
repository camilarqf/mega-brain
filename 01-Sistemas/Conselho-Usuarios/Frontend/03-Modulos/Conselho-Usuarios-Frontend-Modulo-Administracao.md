---
type: module
aliases:
  - "Módulo Administração — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
tags:
  - dados-pessoais
sources:
  - src/app/features/administracao/administracao-page.ts
  - src/app/features/administracao/administracao-page.html
  - src/app/features/administracao/models.ts
  - src/app/features/administracao/index.ts
  - src/app/features/administracao/data/candidatura.api.ts
  - src/app/features/administracao/data/candidatura.store.ts
  - src/app/features/administracao/data/conta.api.ts
  - src/app/features/administracao/data/conta.store.ts
  - src/app/features/administracao/data/termo.api.ts
  - src/app/features/administracao/sections/categorias-section.ts
---
# Módulo Administração — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Tela `/administracao`: designação de papéis, candidaturas a conselheiro, categorias e termos de responsabilidade. **Fonte de dados: memória** (contas, candidaturas e termos fictícios), exceto a listagem de categorias.

## Evidências
- Arquivos de `sources` no commit `4bd3610`. HTML das seções de contas, candidaturas e termos lido só por trechos.

## Informações confirmadas

### Acesso e abas
- ✅ Tela exige `designarPapeis` (Ouvidor e Administrador); senão `RestrictedAccess`. Título: "Administração" (admin), "Papéis" (MVP) ou "Papéis e candidaturas".

| Aba | Quem vê | Conteúdo |
|---|---|---|
| Contas e papéis | Ouvidor, Administrador | lista de contas com filtro por papel e busca; designar papel; excluir (só admin) |
| Categorias | Administrador | ver [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Categorias|Módulo Categorias]] |
| Candidaturas (n) | Ouvidor, Administrador, fora do MVP | aprovar/recusar candidaturas `EM_ANALISE` |
| Termos e aceites | Administrador, fora do MVP | versões do termo e aceites registrados |

### Modelos
- ✅ `ContaUsuario`: nome, e-mail, papel designável (`USUARIO`, `CONSELHEIRO`, `MODERADOR`), órgão, nível gov.br, desde, designado por/em.
- ✅ `Candidatura`: usuário, órgão, data, motivação, disponibilidade, situação (`EM_ANALISE`, `APROVADA`, `RECUSADA`), motivo da recusa.
- ✅ `VersaoTermo` (versão, data, vigente, número de aceites) e `AceiteTermo` (nome, CPF mascarado, versão, data/hora).

### Stores
- ✅ `ContaStore`: `designar(id, papel)` só se permitido (admin altera qualquer papel; ouvidor não altera outro ouvidor e não atribui `MODERADOR`); `remove(id)` só admin.
- ✅ `CandidaturaStore` (exportada pelo `index.ts` e usada pela feature Conta): `emAnalise`, `minha`, `enviar(nova)` (só cidadão sem papel), `aprovar(id)`, `recusar(id, motivo)`.

## Inferências e limitações
- ✅ Aprovar candidatura designa o cidadão como `CONSELHEIRO` (`CandidaturaStore.aprovar` chama `ContaStore.designar`; confirmado no lote 4).
- 🔶 Tudo em memória: nenhuma designação ou decisão chega ao backend.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Conta|Módulo Conta]] (envio da candidatura) · [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]]

## Pendências e próximo passo
- Regras: [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Candidaturas-e-Papeis|Regras de candidaturas e papéis]] e [[01-Sistemas/Conselho-Usuarios/Frontend/04-Regras-de-Negocio/Conselho-Usuarios-Frontend-Regras-Categorias|Regras de categorias]].

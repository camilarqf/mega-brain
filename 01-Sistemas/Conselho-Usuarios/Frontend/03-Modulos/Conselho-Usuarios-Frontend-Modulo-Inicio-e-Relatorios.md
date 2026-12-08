---
type: module
aliases:
  - "Módulo Início e Relatórios — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/inicio/inicio-page.ts
  - src/app/features/inicio/inicio-page.html
  - src/app/features/relatorios/relatorios-page.ts
  - src/app/features/relatorios/relatorios-page.html
  - src/app/shared/data/orgaos.ts
---
# Módulo Início e Relatórios — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Telas que agregam dados de outras features: a página inicial e os relatórios de participação.

## Evidências
- Arquivos de `sources` no commit `4bd3610`.

## Informações confirmadas

### Início (`/`)
- ✅ Destaque "Conselho de Usuário dos serviços públicos" com atalhos para enquetes e fórum.
- ✅ "Enquetes abertas" (2 primeiras, dados em memória), "No fórum" (3 tópicos publicados mais recentes, **via API** com `carregarRecentes()`) e "Como participar"; link para ver um exemplo de retorno do órgão na tela de enquetes.

### Relatórios (`/relatorios`)
- ✅ Exige `relatorios` (Ouvidor e Administrador) e fica fora do MVP (mostra "Fora do MVP" quando `mvp = true`).
- ✅ Filtros de período (3 períodos fixos) e órgão (lista fixa `ORGAOS`).
- ✅ Indicadores: participação em enquetes por órgão (votos das enquetes em memória multiplicados por um fator do período), cadastrados, tópicos medidos e mediana de tempo (valores **fixos no código** por período) e total de tópicos publicados (via API, sem filtro de órgão).
- ✅ Botões "Exportar CSV" e "Exportar PDF" mostram "A exportação de relatórios ainda não foi implementada.".

## Inferências e limitações
- 🔶 A tela de relatórios é um protótipo: a maior parte dos números é fictícia (`PERIODOS` em `relatorios-page.ts`).

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Módulo Fórum]] · [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Enquetes|Módulo Enquetes]]

## Pendências e próximo passo
- Nenhuma além das do controle.

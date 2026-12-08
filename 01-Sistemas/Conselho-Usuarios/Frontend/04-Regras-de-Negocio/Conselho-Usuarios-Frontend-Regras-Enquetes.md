---
type: business-rule
aliases:
  - "Regras de enquetes — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - src/app/features/enquetes/enquete.rules.ts
  - src/app/features/enquetes/enquete.store.ts
  - src/app/features/enquetes/enquete.api.ts
---
# Regras de enquetes — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · Módulo: [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Enquetes|Enquetes]]

## Objetivo
Regras de criação, votação, resultado e prazo de enquetes no frontend (dados em memória).

## Evidências
- `enquete.rules.ts` (`validarEnquete`, `resultados`, `totalVotos`, `descreverPrazo`, `filtrarEnquetes`, `LIMITES`), `enquete.store.ts` e `enquete.api.ts`, commit `4bd3610`.

## Informações confirmadas

### Validação de nova enquete (`validarEnquete`)
| # | Condição | Efeito |
|---|---|---|
| E1 | título fora de 5–100 caracteres | erro no título |
| E2 | descrição fora de 10–500 caracteres | erro na descrição |
| E3 | pergunta fora de 5–200 caracteres | erro na pergunta |
| E4 | data final vazia ou **anterior a hoje** (hoje é aceito) | "Escolha uma data final a partir de hoje (dd/mm/aaaa)." |
| E5 | alguma opção em branco | "Preencha todas as opções ou remova as que sobraram." (marca quais) |

- ✅ Limite de opções declarado: 2 a 6 (`LIMITES.opcoes`), aplicado pela tela.
- ✅ Enquete criada começa `ATIVA`, com votos zerados e sem retorno do órgão.

### Votação e resultado
- ✅ Votar exige a permissão `participar` (qualquer usuário autenticado); a opção escolhida fica em `minhaResposta`.
- ✅ Resultado: percentual de cada opção arredondado; opção(ões) com mais votos marcada(s) como líder, desde que tenham ao menos 1 voto.

### Prazo e situação
| Situação | Texto exibido |
|---|---|
| `ATIVA` | "até dd/mm/aaaa" |
| `ENCERRANDO` | "encerra hoje", "encerra amanhã" ou "encerra em N dias" |
| `ENCERRADA` | "encerrada em dd/mm/aaaa" |

- ✅ Filtros: Todas, Ativas, Encerrando, Encerradas; busca por título, pergunta e descrição.

### Permissões
- ✅ Criar exige `criar`. Remover não tem checagem na store; a tela só oferece a ação para quem tem `moderar`.

## Inferências e limitações
- 🔶 A mudança de situação (`ATIVA` → `ENCERRANDO` → `ENCERRADA`) não é calculada no front; vem pronta nos dados fictícios.
- ❓ A API em memória não impede votar de novo na mesma enquete; se a tela bloqueia o segundo voto, não foi verificado.
- ❓ Categoria e órgão da enquete não são validados em `validarEnquete`.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]]

## Pendências e próximo passo
- Confirmar as regras com o time quando as enquetes forem integradas ao backend.

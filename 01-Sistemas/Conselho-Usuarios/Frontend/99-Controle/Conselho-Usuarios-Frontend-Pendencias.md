---
type: analysis-log
aliases:
  - "Pendências — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: pendente
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
---
# Pendências — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] · [[01-Sistemas/Conselho-Usuarios/Frontend/99-Controle/Conselho-Usuarios-Frontend-Registro-de-Analise|Registro de análise]]

## Objetivo
Dúvidas a confirmar com o time e lacunas da análise do frontend.

## Evidências
Origem em cada linha (lote/nota).

## Informações confirmadas
### Perguntas ao time
| # | Pergunta | Origem |
|---|---|---|
| 1 | Quem é o dono do sistema e qual o objetivo de negócio oficial (há documento de visão)? | Lote 1 |
| 2 | A publicação passa pelo ingress da casa (rede `nginx-ingress-network`)? Qual o domínio e o backend de produção? | Lote 1 |
| 3 | Como será a autenticação real (gov.br via OIDC? Keycloak da casa?) e quando substituirá os usuários simulados? Haverá token nas chamadas a `api/` e guardas de rota? | Lote 1/2 |
| 4 | Enquanto não há autenticação, o usuário simulado do backend (que define `podeAtualizar`/`podePublicar`) deve acompanhar o perfil escolhido na barra "Ver como"? Hoje os dois podem divergir. | Lote 2 |
| 5 | `GET api/categorias-tematicas` devolve só as ativas ou todas? Quando cadastro e ativação de categorias passarão para a API? | Lote 3 |
| 6 | Visibilidade de tópicos Não publicados: o backend bloqueia o acesso direto (`/forum/:id`) para quem não pode vê-los? | Lote 3 |
| 7 | Na edição, um rascunho com categoria desativada ou data de encerramento vencida não salva sem trocar esses campos (e a categoria atual some da lista). É o comportamento desejado? | Lote 4 |
| 8 | Enquetes: é permitido votar mais de uma vez? Quem pode remover (a store não checa)? Como a situação passa a `ENCERRANDO`/`ENCERRADA`? | Lote 4 |
| 9 | Qual o fluxo definitivo da candidatura a conselheiro (nova candidatura após recusa, limite por órgão, mandato)? | Lote 4 |
| 10 | Contrato de erro: o front lê `campos` (mapa), o backend devolve `errors[]` (`field`/`message`). Qual lado ajusta? E o limite do título: 100 (front) ou 200 (backend)? | Lote 5 |
| 11 | O backend tem autor e data da última atualização do tópico para devolver no `GET api/topicos/{id}`? | Lote 5 |

### Lacunas da análise
- ❓ Suíte de testes não executa (compilação falha); comportamento real das telas não verificado.
- ❓ HTML das telas de enquetes e das seções de contas, candidaturas e termos lido só por trechos (lote 3).
- ❓ Backend `conselho-usuarios-backend` e coleções `postman/` não analisados.
- ❓ Comportamento em execução: nada foi executado além da checagem de tipos.

## Inferências e limitações
- A análise vale para a `feature/integracaoInicial`, ainda não mergeada.

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Index|Índice do sistema]]

## Pendências e próximo passo
Seguir para o lote 2 (ver o registro de análise).

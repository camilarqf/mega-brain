---
type: repository
aliases:
  - "Conselho-Usuarios — repositórios"
system: Conselho-Usuarios
repository:
  - conselho-usuarios-frontend
  - conselho-usuarios-backend
status: confirmado
coverage: parcial
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
---
# Conselho-Usuarios — repositórios

Voltar: [[01-Sistemas/Conselho-Usuarios/Conselho-Usuarios-Index|Conselho-Usuarios]]

## Objetivo
Relacionar os repositórios do sistema, o estado da análise e o commit de referência.

## Evidências
- `conselho-usuarios-frontend` (remoto `origin` no GitLab interno; endereço omitido): `git rev-parse HEAD` = `4bd361086a85e6e96a9186fa797198dbc902c044`, branch `feature/integracaoInicial`, commit de 2026-12-02 ("Integração inicial frontend"), 5 commits no histórico. A branch **ainda não foi mergeada** na `master` (`80f9b38`) nem na `release/topicos-forum` (`af1c791`); escolha do usuário em 2026-12-08.
- `conselho-usuarios-backend` (remoto `origin` no GitLab interno; endereço omitido): analisado na branch `origin/release/topicos-forum`, commit `6f721d36f8ff92c770c0239244ee63bd5e679dd8` (2026-12-08), 29 commits. A `master` ainda não tem o fórum; escolha da usuária em 2026-12-08.
- Na mesma pasta local existe `postman/` (coleções `conselho-topicos` e `conselho-tratamento-erros`), lida no lote 5 do frontend como evidência do contrato de erros do backend.

## Informações confirmadas
| Repositório | Papel | Estado | Commit analisado | Documentação |
|---|---|---|---|---|
| `conselho-usuarios-frontend` | SPA Angular 21 + PrimeNG 21 | analisado (lotes 1 a 6), cobertura parcial | `4bd3610` | [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]] |
| `conselho-usuarios-backend` | API REST Java 25 / Spring Boot 4.1 (Spring Modulith) | em análise, cobertura parcial | `6f721d3` | [[01-Sistemas/Conselho-Usuarios/Backend/Conselho-Usuarios-Backend-Index|Índice do Backend]] |

## Inferências e limitações
- ✅ O frontend consome o backend pelo prefixo `api/` (proxy local para a porta 8080 e Nginx com `BACKEND_TARGET`); o `README.md` do frontend aponta o `conselho-usuarios-backend` como dependência.
- ❓ Nome oficial e dono do sistema não constam no código.

## Relacionamentos
- [[Catalogo-de-Sistemas|Catálogo de sistemas]]

## Pendências e próximo passo
- Para atualizar o frontend: `git diff 4bd361086a85e6e96a9186fa797198dbc902c044..HEAD --stat` (skill `atualizar-documentacao`), em especial depois do merge da `feature/integracaoInicial`.
- Backend: continuar pelo lote 2 (ver [[01-Sistemas/Conselho-Usuarios/Backend/99-Controle/Conselho-Usuarios-Backend-Registro-de-Analise|registro de análise]]); para atualizar, `git diff 6f721d36f8ff92c770c0239244ee63bd5e679dd8..origin/release/topicos-forum --stat`.

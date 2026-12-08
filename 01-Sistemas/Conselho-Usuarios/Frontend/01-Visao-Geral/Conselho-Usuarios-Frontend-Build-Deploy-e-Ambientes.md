---
type: reference
aliases:
  - "Build, deploy e ambientes — Conselho-Usuarios Frontend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
sources:
  - .docker/Dockerfile
  - .docker/nginx.conf
  - .jenkins-pipelines/deployment.params.yml
  - .jenkins-pipelines/staging.env.yml
  - .jenkins-pipelines/prod.env.yml
  - proxy.conf.json
  - angular.json
  - README.md
---
# Build, deploy e ambientes — Conselho-Usuarios Frontend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Objetivo
Registrar como o frontend é executado localmente, empacotado, publicado e como alcança o backend.

## Evidências
- Arquivos de `sources` no commit `4bd3610`. Endereços de servidores e IDs de credenciais **omitidos** (`BRAIN-RULES.md`, seção 10).

## Informações confirmadas

### Execução local
- ✅ `npm start` → `ng serve` em `http://localhost:4200` com `proxy.conf.json`: `/api` → `http://localhost:8080` (prefixo mantido).
- ✅ Scripts: `start`, `build` (saída em `dist/conselho-usuarios-frontend/browser`), `watch`, `test`.

### Imagem Docker (`.docker/Dockerfile`)
- ✅ Duas etapas: `node:24.22.2-alpine` (`npm ci` + `ng build --configuration=${configuration} --base-href=/__BASE_HREF__/`, padrão `production`) e `nginx:alpine` servindo `/usr/share/nginx/html`.
- ✅ **Uma imagem para todos os ambientes**: o Nginx troca o marcador `/__BASE_HREF__/` pelo `BASE_HREF` do ambiente (`sub_filter`) ao servir o `index.html`.
- ✅ `HEALTHCHECK` do container em `/healthcheck` (resposta `200 UP`).

### Nginx (`.docker/nginx.conf`)
- ✅ `location ^~ ${BASE_HREF}api/` → `proxy_pass ${BACKEND_TARGET}/api/` (mantém o prefixo `/api`), com cabeçalhos `X-Real-IP`, `X-Forwarded-For` e `X-Forwarded-Proto`.
- ✅ `index.html` sem cache (`no-store`); demais caminhos caem no `index.html` (roteamento da SPA).
- ✅ gzip ligado, `server_tokens off`, `client_max_body_size 10m`, timeouts de 10 s.

| Variável | Obrigatória | Uso |
|---|---|---|
| `BASE_HREF` | não (padrão `/`) | caminho público da aplicação |
| `BACKEND_TARGET` | sim | endereço do backend para o proxy de `api/` |

### Deploy (Jenkins + Docker Swarm)
| Ambiente | Cluster | Memória | Réplicas | `BASE_HREF` | Situação |
|---|---|---|---|---|---|
| Staging | `nonprod-cluster-1` (workers com `env==staging`) | 128M | 1 | `/staging/conselho-usuarios/` | ativo |
| Produção | `prod-cluster` | 512M | 2 | `/` | preparado, inativo (`BACKEND_TARGET` comentado) |

- ✅ Serviço `conselho-usuarios-frontend-staging`, imagem `conselho-usuarios-frontend-img`, rede `nginx-ingress-network`, porta interna 80, health check do pipeline em `/`; branch principal `master`.
- ✅ Build no Jenkins é manual (o push no GitLab ainda não aciona o job), segundo o `README.md`.

## Inferências e limitações
- 🔶 A rede `nginx-ingress-network` sugere publicação atrás do ingress da casa ([[01-Sistemas/INGRESS-CGDF/INGRESS-CGDF-Index|INGRESS-CGDF]]); não verificado no repositório do ingress.
- ❓ Domínio e backend de produção ainda não definidos (TODO em `prod.env.yml`).

## Relacionamentos
- [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Arquitetura|Arquitetura]]

## Pendências e próximo passo
- Confirmar com o time a publicação via ingress (pendência 2).

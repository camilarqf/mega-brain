---
type: integration
aliases:
  - "Integração Conselho-Usuarios Frontend → Backend"
system: Conselho-Usuarios
component: Frontend
repository: conselho-usuarios-frontend
status: confirmado
coverage: completa
analyzed_commit: 4bd361086a85e6e96a9186fa797198dbc902c044
updated: 2026-12-08
consumer: Conselho-Usuarios
provider: Conselho-Usuarios
sources:
  - src/app/app.config.ts
  - src/app/features/forum/topico.api.ts
  - src/app/features/forum/forum.store.ts
  - src/app/features/categorias/categoria.api.ts
  - proxy.conf.json
  - .docker/nginx.conf
---
# Integração Conselho-Usuarios Frontend → Backend

Voltar: [[01-Sistemas/Conselho-Usuarios/Frontend/Conselho-Usuarios-Frontend-Index|Índice do Frontend]]

## Visão geral
| Consumidor | Provedor | Tecnologia | Contrato | Direção |
|---|---|---|---|---|
| `conselho-usuarios-frontend` | `conselho-usuarios-backend` | HTTP JSON (REST) via `HttpClient` (`withFetch`), sem autenticação | [[01-Sistemas/Conselho-Usuarios/Frontend/07-Integracoes/Conselho-Usuarios-Frontend-Catalogo-de-Chamadas-a-API|Catálogo de chamadas]] | saída |

## Evidências
- Código do frontend no commit `4bd3610` (arquivos de `sources`).
- Coleções Postman locais `postman/conselho-topicos.postman_collection.json` e `postman/conselho-tratamento-erros.postman_collection.json` (fora do repositório do frontend; lidas com autorização do usuário em 2026-12-08). Usadas como evidência do **lado do backend** (códigos HTTP e corpo de erro), não como prova do código do backend.

## Informações confirmadas
- ✅ URLs relativas sem barra inicial (`api/...`), resolvidas pelo `BASE_HREF`; o proxy (local: `proxy.conf.json`; servidores: Nginx com `BACKEND_TARGET`) repassa mantendo o prefixo `/api`. Ver [[01-Sistemas/Conselho-Usuarios/Frontend/01-Visao-Geral/Conselho-Usuarios-Frontend-Build-Deploy-e-Ambientes|Build, deploy e ambientes]].
- ✅ Só duas features usam HTTP: fórum (`TopicoApi`) e categorias (`CategoriaApi.list`). As chamadas usam `firstValueFrom` (promessas).
- ✅ Sem interceptor, token, cookies ou cabeçalhos próprios.
- ✅ Conversões no front:
  - ids numéricos do backend viram `string` no front e voltam como `Number` no envio;
  - `encerramento` é enviado como instante ISO do fim do dia local (`AAAA-MM-DDT23:59:59` convertido para UTC) e recebido convertido para data local `AAAA-MM-DD`;
  - `criadoEm` recebido é convertido para data local.

### Tratamento de erros
- ✅ O front (`errosDoBackend` em `forum.store.ts`) espera, em erro HTTP, um corpo com `detail` (mensagem geral) e, opcionalmente, `campos` (mapa campo → mensagem).
- ✅ Pelas coleções Postman, o backend devolve corpo com `code`, `detail` e `errors` (lista de `{ field, message }`). Códigos observados:

| HTTP | `code` | Exemplo de `detail` / `errors` |
|---|---|---|
| 400 | `VALIDATION_FAILED` | "Um ou mais campos são inválidos"; `errors`: `titulo` (máx. 200), `categoria` ("não existe ou está inativa"), `situacao` ("Valor em formato inválido"), `id` ("deve ser positivo"), encerramento no passado sem `field` |
| 400 | `MALFORMED_REQUEST` | corpo mal formado (mensagem fixa, sem detalhe técnico) |
| 401 | `USUARIO_NAO_AUTENTICADO` | sem usuário |
| 403 | `ACESSO_NEGADO` | criar sem papel de Conselheiro; listar não publicados sem papel |
| 404 | `RESOURCE_NOT_FOUND` | "Tópico não encontrado" |
| 409 | `TOPICO_NAO_PUBLICAVEL` / `TOPICO_NAO_ATUALIZAVEL` | publicar já publicado; alterar já publicado |
| 500 | `INTERNAL_ERROR` | texto fixo, sem o erro do banco |

## Falhas e dependências
- ✅ Listagem com erro: lista vazia e mensagem `detail` (ou padrão "Não foi possível carregar os tópicos. Tente novamente."); respostas atrasadas são descartadas.
- ✅ Recentes e detalhe com erro: o erro é engolido (lista vazia / "Tópico não encontrado").
- ✅ Categorias com erro: a store já marcou como carregada e não tenta de novo na sessão.

## Inferências e limitações
- 🔶 **Divergência de contrato de erro**: o front lê `campos`, o backend (pelas coleções) devolve `errors[]`. Com isso, erros de validação do backend não aparecem por campo; a tela mostra só o `detail` genérico.
- 🔶 **Divergência de limite**: o front limita o título a 100 caracteres; o backend aceita até 200.
- 🔶 O usuário do backend é simulado por configuração (profile `local`, "usuário simulado Conselheiro", segundo a descrição da coleção), independente da barra "Ver como" do front.
- ❓ Código do backend não analisado: DTOs, paginação e filtros confirmados só pelo lado do front.

## Relacionamentos
- [[Mapa-de-Integracoes|Mapa de integrações]] · [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Forum|Módulo Fórum]] · [[01-Sistemas/Conselho-Usuarios/Frontend/03-Modulos/Conselho-Usuarios-Frontend-Modulo-Categorias|Módulo Categorias]] · [[01-Sistemas/Conselho-Usuarios/Frontend/08-Seguranca/Conselho-Usuarios-Frontend-Perfis-e-Permissoes|Perfis e permissões]]

## Pendências e próximo passo
- Pendência 10 do controle (contrato de erro e limite do título). Confirmar no backend quando ele for documentado.

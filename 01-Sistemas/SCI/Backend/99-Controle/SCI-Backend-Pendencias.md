---
type: analysis-log
aliases:
  - "Pendências"
system: SCI
component: Backend
repository: sci-backend
status: pendente
coverage: parcial
analyzed_commit: 266ff56c4f9e304f52e673dc3dd2f0b20f229021
created: 2026-10-19
updated: 2026-12-08
---

# Pendências

Voltar: [[01-Sistemas/SCI/Backend/SCI-Backend-Index|Índice do Backend]] · [[01-Sistemas/SCI/Backend/99-Controle/SCI-Backend-Registro-de-Analise|Registro de análise]]

## Perguntas ao time
| # | Pergunta | Origem |
|---|---|---|
| 1 | ~~Qual é o repositório do frontend do SCI~~ Respondida em 2026-10-19: `sci-frontend` (ver [[01-Sistemas/SCI/Frontend/SCI-Frontend-Index|Índice do Frontend]]). Falta a expansão da sigla SCI. | Lote 0 |
| 2 | `src/SCI.HtmlToPdfClient` (fora da solução) duplica `SCI.HtmlToPdf.Client`; pode ser removido? Qual o papel de `Legacy/`? | Lote 0 |
| 3 | ~~Denúncia aceita → demanda: não há vínculo no backend~~ **Resolvida em 2026-10-23** (`29989114`): o aceite cria a demanda `CR` e copia os anexos do S3. Texto original: usuário não sabia se a funcionalidade terminou (2026-10-19). | Lote 4 |
| 4 | Expansão de JAD, DODF, SIGRH, SIGGO e das siglas de recomendação (ROO, SPA, IPF, PAD, REF, DMC, TAC, PCT, RCG). | Lote 1 |
| 5 | Significado de "matriz" nas diligências do PIP. | Lote 4 |
| 6 | Como são cadastradas unidades novas e usuários em produção (não há endpoint de criação de unidade)? | Lote 4 |
| 7 | ~~`Support.GenerateDatabase` em homologação/produção~~ Respondida em 2026-10-19: só funciona em dev e local. Falta confirmar como isso é imposto (flag por ambiente). | Lote 2 |
| 8 | O `PARTICIPA-DF` usa `security/auth` para a autenticação chamada pelo SCI? Há reentrega/DLQ no consumidor de `denuncia-registrada`? | Lote 5 |
| 9 | Quem é o dono do BCadastro e do serviço HtmlToPdf? (HtmlToPdf: mesmo serviço para SCI, PARTICIPA-DF e SICI, informado; falta só o dono.) | Lote 5 |
| 10 | Validação pública por QR Code: qual a URL de `GEDSettings.UrlValidacao` e qual endpoint atende sem login? | Lote 4 |

## Perguntas abertas no lote 7 (2026-10-23)
| # | Pergunta | Origem |
|---|---|---|
| 11 | Por que aceitar/recusar denúncia passou de AutoridadeCorrecional para ApoioCorrecional? | Lote 7 |
| 12 | Falha na criação da demanda ou na cópia dos anexos após o aceite: há compensação/reprocessamento? ~~Qual a ordem frente à remoção dos objetos pelo `PARTICIPA-DF`?~~ Parte da ordem **resolvida em 2026-12-08** (`266ff56c`): o SCI só publica `denuncia-aceita` depois de copiar os anexos. Segue aberta a compensação/reprocessamento. | Lote 7 |
| 13 | `GET /denuncia/{id}/download` deveria checar a unidade? Recusar denúncia já aceita é permitido? | Lote 7 |
| 14 | Como os ambientes existentes migram o esquema (`TB_STATUS_DENUNCIA` → `TB_STATUS_ANALISE_DENUNCIA`, novas tabelas)? Desde `266ff56c` há um script manual versionado para `TB_DILIGENCIA_ENVOLVIDO`, mas nenhum para as tabelas de relacionamento de demandas nem para o status `CD`. | Lote 7 |
| 15 | Os projetos de teste `SCI.Application.Tests` e `SCI.Api.Tests` (sem `.csproj`) serão adicionados à solução? | Lote 7 |

## Perguntas abertas no lote 9 (2026-12-08)
| # | Pergunta | Origem |
|---|---|---|
| 16 | A autenticação interna (`Support.UseInternalAuthentication`) deve continuar ligada em **Homolog e Treinamento**? Treinamento tem dados reais? | Lote 9 |
| 17 | Quem consome o evento `denuncia-recepcionada`, e para quê? E o `IdentificadorDemanda` de `denuncia-aceita`? (provável `PARTICIPA-DF`; reanalisar `participa-df-backend`) | Lote 9 |
| 18 | O `sci-frontend` já foi adaptado aos ids `SecurityId` (strings opacas) e às rotas sem `{id:int}`? Reanalisar o frontend com `atualizar-documentacao`. | Lote 9 |
| 19 | A faixa de CPFs de teste aceita pelo value object `CPF` deveria valer em Production? | Lote 9 |
| 20 | A demanda concluída por duplicidade (`CD`) deve notificar o `PARTICIPA-DF` ou o denunciante? Hoje não há evento de integração. | Lote 9 |
| 21 | O script `26-Create-TB_DILIGENCIA_ENVOLVIDO.sql` já rodou em Homolog/Production? Quando a coluna `TB_DILIGENCIA.ID_ENVOLVIDO` será removida? | Lote 9 |

## Riscos para tratar fora do cofre
Itens 2 a 4, 17, 19 e 20 de [[01-Sistemas/SCI/Backend/09-Qualidade/SCI-Backend-Debitos-Tecnicos|Débitos técnicos]] (`generate-database`, `DELETE /unidade`, segredos versionados e rotação, download sem checar a unidade, autenticação interna por flag, CPFs de teste). O item 1 (bypass por lista fixa) foi **resolvido** em `266ff56c` (2026-12-08).

## Próximo passo exato
Responder as perguntas 16 a 21 (prioridade: 16 e 18) e as ainda abertas de 11 a 15; reanalisar o `sci-frontend` (pergunta 18); lote 8 opcional (ver [[01-Sistemas/SCI/Backend/99-Controle/SCI-Backend-Registro-de-Analise|Registro de análise]]).

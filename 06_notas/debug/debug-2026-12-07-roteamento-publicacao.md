# Debug 07/12/2026 — roteamento de publicação por plataforma

## Sintoma
Tarcísio publicou campanha google "T-E2E-PERM-M" às 13:24 pela rota POST /backend/v1/publicacoes.
A tentativa u67dpkn56dpm866 foi para FAILED_FINAL com erro "Falha ao criar campaign na Meta:
An unknown error has occurred." — campanha google enviada ao adaptador Meta.

## Reprodução
POST /publicacoes com campaign_id de campanha google aprovada + account_ref google → tentativa
criada com platform=google e adaptador Meta acionado (evento ENVIO_INICIADO: "adaptador Meta real").

## Causa raiz
A rota núcleo POST /backend/v1/publicacoes (SPEC-2-001/2-003) aceitava qualquer plataforma e sempre
chamava o adaptador Meta. A rota google (publicacao_google.js, F2-T07) é separada. Sem guarda, um
pedido google na rota errada produzia erro confuso (401 Meta) em vez de orientar o operador.
Idem na reconciliação: tentativas google PARTIAL_FAILURE de set/2026 reconciliadas pela rota Meta
foram a FAILED_FINAL com "campaign real não localizada na Meta" (eventos 1000/1001 de hoje).

## Correção
1. Guarda de rota: POST /publicacoes recusa campanha google com 400 apontando /publicacoes-google;
   reconciliar recusa tentativa google apontando a rota google.
2. Erro do adaptador Meta agora inclui a mensagem da API (msgErro + detalhe).
3. Allowlist semeada (migration 0015): meta act_1585807056675719 e google 2391563500, ambiente teste,
   enabled — a coleção estava vazia no banco (nenhuma publicação passaria do gate RN-202).
4. Rota revogar/reativar conexão em POST /backend/v1/conexoes/{id}/revogar (só admin), no núcleo.
5. Hooks divididos p/ writes confiáveis: publicacao_nucleo.js (POST + revogar),
   publicacao_reconciliar.js (recuperação Meta); publicacao_consulta.js removido (não carregava).

## Verificação automática
- /api/health 200; migrations 0001–0015 applied; build v0.0.136 (75310e2) QA verde.
- POST /publicacoes com campanha google → 400 "Publicação Google usa a rota própria
  /backend/v1/publicacoes-google (esta rota publica apenas meta)".
- POST /publicacoes com campanha meta aprovada + modo_fake → CONFIRMED_PAUSED (núcleo íntegro).
- POST /conexoes/{id}/revogar com marketing → 403 (rota registrada, alçada correta).
- Prova de acesso Google fresca → PROVA_OK (credenciais válidas).

## Limitação conhecida
GET /backend/v1/publicacoes/{id} é sombreado pelo file server do PocketBase (404 "File not found") —
detalhe da tentativa via /api/collections/publication_attempt/records (funciona).

## Bloqueio externo
META_ACCESS_TOKEN (16/09/2026) expirado — publicação Meta real devolve 401 "An unknown error".
Renovar fora do log (RN-222) e repetir a prova. Google operacional.

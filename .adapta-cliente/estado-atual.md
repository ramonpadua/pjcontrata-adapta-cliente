# Estado atual — Adapta Cliente

- task_id: nenhuma (debug de conexões/publicação — não é task da SPEC)
- champion: Gustavo - Gerente de Marketing
- spec: 04_fase-atual/specs/spec-2-001-meta-publicacao-controlada.md + spec-2-002-google-publicacao-controlada.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada (07/12/2026 13:29 — "Faça as conexões" do owner após relatório das conexões planejadas)
- teste_humano: pendente (07/12/2026 — publicar campanha pela interface; Meta exige renovar META_ACCESS_TOKEN antes)
- verificacao_automatica: passou
  - backend /api/health 200; migrations 0001–0015 aplicadas (0015 semeia allowlist meta+google)
  - guarda de rota: campanha google em POST /publicacoes → 400 apontando /publicacoes-google
  - revogar conexão: POST /backend/v1/conexoes/{id}/revogar → 403 p/ marketing (rota registrada, só admin)
  - núcleo Meta E2E (modo_fake): CONFIRMED_PAUSED com 4 objetos PAUSED (tentativa wszit4suxpb6wxn)
  - prova de acesso Google fresca: PROVA_OK (credenciais válidas)
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-07-1430-write-grande-trunca.md
- ultima_acao: debug 07/12/2026 — roteamento google→adaptador Meta corrigido; allowlist semeada (0015); revogar no núcleo; build v0.0.136 (75310e2) QA verde
- proxima_acao: teste humano (publicar pela UI) + Tarcísio renovar META_ACCESS_TOKEN (token de 16/09 expirado — 401)
- atualizado_em: 2026-12-07T15:50:00-03:00

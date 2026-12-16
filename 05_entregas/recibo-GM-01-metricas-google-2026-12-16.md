# Recibo GM-01 — Métricas reais Google Ads (16/12/2026)

**Autorização**: Tarcísio (owner), 16/12/2026 10:32 — "Quero que possamos puxar todos esses dados... Faça isso por favor".

**Entregado (build v0.0.144, QA verde)**:
- Hook `pocketbase/hooks/google_metricas.js` — POST /backend/v1/google/metricas, read-only, GAQL searchStream, agregação server-side (totais/CTR, top 20 campanhas, série diária), RN-226 (mascaramento, zero segredos), 401 sem auth, dias normalizado 1–90.
- Seção "Performance Google Ads" no Dashboard: scorecards, gráfico diário, tabela por campanha, chips 7/30/90 dias, botão Atualizar, link p/ Minhas conexões quando BLOCKED_ACCESS.

**Verificação automática (provada)**:
- API: estado OK, customer_id_mascarado 239-156-***, período 20261117→20261216; 401 sem token; dias 120→90; nenhum vazamento (varredura RN-226).
- UI: seção renderizada no preview logado (teste.marketing@engajapj.com.br), zeros corretos (conta de teste sem tráfego).

**Teste humano**: PENDENTE — owner abre o dashboard, confere a aba e clica Atualizar.

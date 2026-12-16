# Estado atual — Adapta Cliente

- task_id: GM-01 (avulsa, fora da SPEC F2 — pedido direto do owner)
- champion: Tarcísio Miranda (owner)
- spec: nenhuma (pedido em conversa: "puxar todos esses dados" do Google Ads)
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada (16/12/2026 10:32 — "Quero que possamos puxar todos esses dados. O que precisamos alterar no sistema para que tudo funcione? Faça isso por favor")
- teste_humano: pendente
- verificacao_automatica: passou
  - build v0.0.144 QA verde (hook google_metricas.js + seção Performance Google Ads no Dashboard)
  - API provada: POST /backend/v1/google/metricas → estado OK, customer mascarado 239-156-***, período normalizado (30/90 dias; 120→90), sem auth → 401
  - RN-226 provado: nenhum token/customer inteiro/secret na resposta
  - UI provada no browser: seção renderiza com scorecards, gráfico e mensagem de zero tráfego (conta de teste sem impressões — esperado)
- aprendizado: ok (padrão GAQL searchStream reusado do google_prova.js; agregação server-side em 1 consulta)
- ultima_acao: feature de métricas reais implementada, provada por API e por UI; commit do repo feito via push_files
- proxima_acao: teste humano do Tarcísio no dashboard (aba Performance Google Ads, botão Atualizar); concluir só após aceite
- atualizado_em: 2026-12-16T10:55:00-03:00

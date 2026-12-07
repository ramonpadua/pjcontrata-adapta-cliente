# Estado atual — Adapta Cliente

- task_id: SPEC conexões OAuth multiusuário — Tasks 1–4 concluídas (Task 5 pendente, próxima fase)
- champion: Gustavo - Gerente de Marketing
- spec: nova SPEC conexões OAuth multiusuário (autorizada pelo owner 07/12 15:28 "Pode começar e fazer todas as tasks") + 04_fase-atual/specs/spec-2-001-meta-publicacao-controlada.md + spec-2-002-google-publicacao-controlada.md
- etapa: aguardando_teste_humano
- autorizacao_implementacao: confirmada (07/12/2026 15:28 — "Pode começar e fazer todas as tasks. Depois que terminar me diz o que devo fazer por aqui")
- teste_humano: pendente (07/12/2026 — tela /conexoes: botões "Entrar com Facebook/Google" pedem secrets externos antes de abrir o popup; teste de UI = página carrega, status mostra "Não conectado", desconectar devolve erro limpo)
- verificacao_automatica: passou
  - build v0.0.140 (dcc9b42) QA verde; migrations 0001–0017 applied
  - POST /backend/v1/conexoes/status → {meta:{conectado:false},google:{conectado:false}}
  - POST /backend/v1/conexoes/desconectar sem credencial → 400
  - POST /backend/v1/oauth/google/start → 400 instruindo secret GOOGLE_OAUTH_REDIRECT_URI
  - POST /backend/v1/oauth/meta/start → 400 instruindo secrets META_APP_ID
  - /conexoes e /oauth/callback → 200 no preview; 401 sem auth
  - token criptografado AES-256-GCM (USER_CREDENTIAL_MASTER_KEY); coleção user_credential com RLS fechada (403 p/ marketing)
- aprendizado: capturado:06_notas/aprendizado-continuo/AP-2026-12-07-1500-write-longo-trunca.md
- ultima_acao: Tasks 1–4 da SPEC OAuth multiusuário implementadas e provadas por API (v0.0.140)
- proxima_acao: teste humano da tela /conexoes + owner provisionar secrets externos (GOOGLE_OAUTH_REDIRECT_URI; app Meta com META_APP_ID/SECRET/REDIRECT_URI) + Task 5 (publicação com credencial do usuário) como próxima fase
- atualizado_em: 2026-12-07T18:30:00-03:00

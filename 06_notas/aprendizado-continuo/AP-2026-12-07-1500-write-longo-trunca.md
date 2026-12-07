# AP-2026-12-07-1500 — Write longo no skip_file_write trunca/corrompe silenciosamente

**Causa**: skip_file_write com conteúdo > ~9KB (TSX grande, hooks com 2 rotas) grava arquivo
truncado ou com blocos duplicados/interpolados no meio, sem erro na resposta. Padrão estende
AP-2026-12-07-1430 (~17KB) — o limite prático seguro é menor ainda em arquivos JSX.

**Sinais**: leitura de retorno menor que o enviado; tokens estranhos no meio do código
(ex.: "validade", "ambiguous", "stale closure" — fragmentos do raciocínio viram conteúdo);
linhas duplicadas; node --check / build falha com erros deslocados.

**Orientação**:
1. Manter arquivos < ~9KB; dividir por rota/página (hooks: um arquivo por rota; páginas:
   montar por partes com patches pequenos e âncoras de linha ÚNICA).
2. Após TODO write: reler o arquivo (skip_file_read) e conferir marcadores semânticos antes
   do apply_changes.
3. Patches (skip_file_patch): SEARCH multi-linha precisa do \n literal entre linhas — SEARCH
   achatado numa linha só nunca bate; REPLACE aceita \n normalmente. Em erro repetido, reescrever
   o arquivo inteiro (a ferramenta sugere isso a partir da 2ª falha).
4. Helpers top-level NUNCA são visíveis em callbacks do JSVM (confirma AP-2026-09-03-0934):
   inline obrigatório; o QA pega na etapa integrations com "Hook scoping error".

**Evidência**: Conexoes.tsx (16,7KB → corrompido; refeito em partes ≤7KB → íntegro);
GoogleLayoutShell.tsx (write longo → 10 defeitos interpolados; corrigidos por patches de
linha única); oauth_google/meta.js (helpers top-level → QA rejeitou; inline → v0.0.138 OK).

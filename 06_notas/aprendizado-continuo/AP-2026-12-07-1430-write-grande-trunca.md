# AP-2026-12-07-1430 — Write grande no skip_file_write trunca silenciosamente

**Causa**: skip_file_write com conteúdo grande (~26KB) gravou apenas ~16-17KB no working tree,
sem erro na resposta — o hook publicacao_nucleo.js ficou sem os adaptadores (rotas chamavam
funções inexistentes). Padrão estende AP-2026-09-14-1130 (write corrompido não grava).

**Sinais**: leitura de retorno (skip_file_read) menor que o conteúdo enviado; marcadores
semânticos ausentes (grep 'const adaptadorMetaReal' → false); node --check pode passar quando o
corte cai em boundary de função.

**Orientação**:
1. Manter hooks < ~16KB; ao crescer, dividir por rota em arquivos próprios (ex.:
   publicacao_reconciliar.js).
2. Após TODO write grande: reler o arquivo, comparar tamanho/marcadores e rodar node --check
   antes do apply_changes.
3. Reconstrução: extrair blocos do conteúdo local (fonte fiel) e regravar em partes < 16KB;
   nunca regenerar de memória.
4. Arquivo novo em hook pode não ser carregado pelo runtime mesmo com QA verde — rotas novas
   devem entrar em arquivo já comprovadamente carregado (provado hoje com publicacao_consulta.js).

**Evidência**: write de 26080 bytes → servidor ficou com 16436; write de 43539 → 33731.
Build final v0.0.136 com núcleo restaurado e verificado (node --check + marcadores + API).

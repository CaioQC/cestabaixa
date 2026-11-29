# Questões em aberto

O que ainda não foi decidido ou verificado. Ao decidir, registre em [decisões](../decisoes/registro.md), aplique na nota afetada e tire o item daqui. Itens marcados **(verificar)** são suspeitas da revisão do plano, não fatos confirmados.

## Bloqueiam a Etapa 1
1. **Estado da prova de conceito: DF.** Verificado em 2026-11-15 ([captura da nota](../fluxos/captura-da-nota.md)): a URL do QR Code não tem captcha nem login, mas a consulta pela chave digitada exige login gov.br com Cloudflare Turnstile. Falta testar com uma **nota real** (só foi testada uma chave inválida): confirmar que a página lista todos os itens com o código do mercado, e testar a partir de um servidor fora do Brasil, porque o portal está atrás da Cloudflare. Contornar captcha não é opção.

## Antes da Etapa 2
2. **Opção A (Vercel + Neon), B (Cloudflare) ou C (Cloud Run + PostgreSQL)** ([hospedagem](../arquitetura/hospedagem-e-banco.md)). Sem monetização, os planos grátis/créditos cobrem o início:
   - **Vercel:** os guias de uso justo listam "Scrapers" como uso proibido em qualquer plano; a leitura da nota fica numa zona cinzenta. Só uso não comercial no Hobby (não importa enquanto não houver monetização).
   - **Cloudflare:** a consulta à SEFAZ sai de perto do usuário, ou seja, do Brasil. Os riscos são o limite de **10 ms de CPU** por requisição para o *parsing*, que a Etapa 1 precisa medir, e um banco D1 de no máximo **500 MB**.
   - **Cloud Run + PostgreSQL:** evita o limite de CPU e a restrição de *scraper*, e libera `pg_trgm` no banco; depende de créditos mensais ou cota gratuita e tem *cold start*.
3. **Login.** Como o usuário entra (e-mail com link mágico, Google, só um código de família?). Afeta o modelo de dados e a LGPD.
4. **Vínculos de produto:** a confirmação "é o mesmo produto?" vale só para quem confirmou ou para todos? Para todos melhora o catálogo, mas um usuário pode errar e estragar o histórico dos outros. (Preço digitado à mão já ficou decidido: só o próprio usuário vê; ver [compras sem nota](../fluxos/compras-sem-nota.md).)

## Antes da Etapa 3
5. **Compartilhamento com a família.** O plano cita como diferencial, mas ainda falta fechar o modelo (rascunho em [modelo de dados](../dominio/modelo-de-dados.md)): lista compartilhada por link ou grupo "família" (`workspace`), se notas e histórico também são compartilhados e o que acontece com as notas antigas quando alguém que já usava o app sozinho entra numa família existente (já decidido que `access_key` será única por família).
6. **Offline: dados só no aparelho ou sincronizados?** Os contornos para o iPhone apagar dados estão na [plataforma](../arquitetura/plataforma-pwa.md) (instalar na tela de início, armazenamento persistente, sincronização, backup em arquivo). Falta decidir se a sincronização é obrigatória ou opcional, e como tratar conflito quando duas pessoas da família editam a mesma lista offline.
7. **Plano B (sem QR Code).** OCR local ou modelo multimodal na nuvem? Mandar foto da nota para um serviço externo é enviar dado do usuário para terceiros: precisa constar na política de privacidade. Pode ficar fora do MVP.

## Antes da Etapa 4
8. **Código interno entre filiais (verificar):** filiais da mesma rede (mesma raiz de CNPJ) usam o mesmo código para o mesmo produto? Se sim, o [comparador](comparador-de-mercados.md) compara filiais sem vínculo manual. Dá para conferir com duas notas reais de filiais diferentes.

## Produto e negócio
9. **LGPD:** a nota pode trazer CPF ("CPF na nota") e o histórico de compras revela hábitos. Política de privacidade e exclusão de conta.

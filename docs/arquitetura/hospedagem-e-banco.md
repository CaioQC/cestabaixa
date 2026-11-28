# Hospedagem e banco (custo zero)

Objetivo: funcionar 24/7 no 4G/5G, sem computador ligado em casa e sem pausa definitiva por inatividade. **Opção ainda não escolhida** ([questões em aberto](../produto/questoes-em-aberto.md)).

## Opção A: Vercel + Neon
- **Front + API na Vercel (Hobby, grátis):** PWA com HTTPS automático e uma *Serverless Function* na região São Paulo (`gru1`) para consultar a SEFAZ sem bloqueio geográfico.
- **Banco no Neon (grátis):** PostgreSQL com 512 MB; dorme quando ocioso e acorda em menos de 1 s.

**Restrições da Vercel (verificadas em 2026-11-15):**
- Os [Termos de Serviço](https://vercel.com/legal/terms) (seção 4, atualizados em 19/10/2026) dizem que o Hobby é só para uso **pessoal ou não comercial**, e que a Vercel pode derrubar projetos Hobby sem aviso. A partir da Etapa 5 ([monetização](../produto/monetizacao.md)), a Opção A exigiria o Pro, que é pago.
- Os [guias de uso justo](https://vercel.com/docs/limits/fair-use-guidelines) listam **"Scrapers"** entre os usos nunca permitidos, em qualquer plano. Uma função que busca uma nota da SEFAZ a pedido do usuário talvez não conte como *scraper*, mas fica numa zona cinzenta.
- No Hobby, a Vercel pode usar o conteúdo do projeto para treinar IA (seção 3 dos Termos).

## Opção B: tudo na Cloudflare
- **Workers + D1 (grátis):** front, API de leitura da SEFAZ (até 100 mil requisições/dia) e SQLite, sem pausa por inatividade.

**Plano grátis da Cloudflare (verificado em 2026-11-15):**
- **Uso comercial:** o [Self-Serve Subscription Agreement](https://www.cloudflare.com/terms/) (atualizado em 12/09/2025) não restringe os *Free Services* a uso não comercial. A única restrição relevante é não processar dados de cartão de crédito num site servido pelo plano grátis; os afiliados mandam o usuário para outro site, então não entram nisso.
- **Correção do plano:** no grátis, **cada banco D1 tem no máximo 500 MB**; os 5 GB são o total da conta (até 10 bancos). Também: 5 milhões de linhas lidas e 100 mil escritas por dia, e 7 dias de *Time Travel* (restauração). Fontes: [limites](https://developers.cloudflare.com/d1/platform/limits/) e [preços](https://developers.cloudflare.com/d1/platform/pricing/) do D1.
- **Risco: 10 ms de CPU por requisição** no Workers Free ([limites](https://developers.cloudflare.com/workers/platform/limits/)). A espera pelo `fetch` da SEFAZ não conta, mas o *parsing* do HTML conta. A própria documentação diz que um Worker que faz *parse* de payload grande costuma gastar de 10 a 20 ms. Estourar de vez em quando é tolerado; estourar sempre dá erro 1102. A prova de conceito precisa medir isso (`HTMLRewriter`, que já vem no runtime, é a opção leve). Outros limites do grátis: 50 *subrequests* por requisição (cada redirecionamento conta; o QR Code do DF tem pelo menos um) e 5 *Cron Triggers*.
- **De onde sai o `fetch`:** por padrão, o Worker roda no data center mais perto de quem fez a requisição. Com usuários no Brasil, a consulta à SEFAZ sai do Brasil. Se precisar, dá para fixar o Worker perto da SEFAZ com [Placement](https://developers.cloudflare.com/workers/configuration/placement/) (`placement.hostname`); o *Smart Placement* está disponível em todos os planos.

> Limites e regras dos planos grátis mudam: conferir na documentação de cada um antes de escolher.

## Opção C (a avaliar): Google Cloud Run + PostgreSQL
- **API no Cloud Run (escala a zero):** sem o limite de 10 ms de CPU da Cloudflare e sem a restrição a *scrapers* da Vercel; pode usar créditos mensais de programa de desenvolvedor (ex.: US$ 10/mês no Google Developer Program).
- **Banco PostgreSQL:** habilita busca textual aproximada (`pg_trgm`) para ajudar no vínculo de descrições curtas de cupom, além de indexação por CNPJ e EAN.

## Armazenamento
- Cada item extraído ocupa ~350 bytes. Com ~500 MB (Neon grátis ou um banco D1 grátis), cabe o histórico de 20 usuários ativos por mais de 20 anos (estimativa do plano, sem contar índices).
- **Nunca** salvar foto nem HTML bruto da SEFAZ: extrair em memória e gravar só texto e números limpos.
- **Catálogo compartilhado:** uma tabela global de produtos (indexada pelo EAN) para todos os usuários; só as compras são individuais. Ver [modelo de dados](../dominio/modelo-de-dados.md).

# Hospedagem e banco

Objetivo: funcionar 24/7 no 4G/5G, sem computador ligado em casa e sem pausa definitiva por inatividade.

## Escolha principal: Google Cloud Run + Neon (PostgreSQL)
Definida em [decisões](../decisoes/registro.md) (2026-11-30), aproveitando o benefício de **US$ 10/mês em créditos no Google Cloud** (Google Developer Program via plano Google AI Pro):
- **API AdonisJS 7 no Cloud Run (`southamerica-east1`, São Paulo):** o AdonisJS 7 (Node 24+) sobe um contêiner IoC completo e roda nativamente em container Docker escalando a zero, com IP brasileiro para consultar a SEFAZ sem bloqueio geográfico, sem o limite de 10 ms de CPU da Cloudflare e sem a restrição a *scrapers* da Vercel.
- **Banco no Neon (PostgreSQL serverless, grátis):** até 512 MB no plano gratuito, dorme quando ocioso, acorda em menos de 1 s e suporta `pg_trgm` para similaridade textual de produtos.
- **Tarefas agendadas com Cloud Scheduler + Cloud Run Jobs:** reprocessamento da fila `pending_sefaz` sem servidor nem Redis ligados 24/7.
- **Front-end (Vite + React SPA):** pode ser servido como estático pelo próprio container ou via CDN gratuita (Cloudflare Pages / Vercel).
- **Cuidado com custos 24/7 no GCP:** nunca subir `Cloud SQL` (~US$ 9–15/mês) nem `Memorystore/Redis` (~US$ 30+/mês), que consomem os US$ 10/mês sozinhos. Configurar *Budget Alerts* (US$ 5, US$ 8 e US$ 10).

## Plano B (caso os créditos do GCP não saiam)
O back-end em **AdonisJS 7** não se adapta bem às *Serverless Functions* por rota da Vercel (por conta do boot do IoC e do pool de conexões). Se precisar operar sem créditos do GCP e sem reescrever o back-end:
- **Front estático (PWA):** Vercel (Hobby) ou Cloudflare Pages.
- **Container da API AdonisJS 7:** Koyeb / Render (plano grátis de container) ou VM `e2-micro` *Always Free* do próprio GCP.
- **Banco:** continua no **Neon (PostgreSQL)**.

## Alternativas avaliadas anteriormente (referência)
- **Vercel + Neon (tudo na Vercel):** no Hobby vale só para uso não comercial ([Termos](https://vercel.com/legal/terms)), os [guias de uso justo](https://vercel.com/docs/limits/fair-use-guidelines) proíbem *"Scrapers"* e o modelo *serverless* conflita com o AdonisJS 7.
- **Cloudflare Workers + D1 (SQLite):** permite uso comercial no grátis, mas tem limite rígido de **10 ms de CPU** por requisição ([limites](https://developers.cloudflare.com/workers/platform/limits/)), banco D1 de até 500 MB sem `pg_trgm` e runtime V8 próprio incompatível com AdonisJS 7.

## Armazenamento
- Cada item extraído ocupa ~350 bytes. Com ~500 MB (Neon grátis), cabe o histórico de 20 usuários ativos por mais de 20 anos (estimativa do plano, sem contar índices).
- **Nunca** salvar foto nem HTML bruto da SEFAZ: extrair em memória e gravar só texto e números limpos.
- **Catálogo compartilhado:** uma tabela global de produtos (indexada pelo EAN) para todos os usuários; só as compras são individuais. Ver [modelo de dados](../dominio/modelo-de-dados.md).

# Registro de decisões

Diário das decisões do projeto: o que foi decidido, **por quê** e o que foi descartado. Entrada nova no topo (modelo em [templates/decisao.md](../templates/decisao.md)). Para achar uma decisão, busque o assunto e leia só a entrada dela.

---

### 2026-12-17: AdonisJS 7 e Japa no back-end desde a Etapa 1
- **Decisão:** iniciar o código já com o scaffold do **AdonisJS 7** (`apps/backend/`) e adotar o **Japa** como runner de testes do back-end (no lugar do Vitest), mantendo o front-end (PWA) sem testes automatizados no MVP.
- **Motivo:** evita manter dois runners no back-end e já aproveita a configuração nativa do AdonisJS 7 (TypeScript, ESLint, Japa e integração futura com IoC, HTTP e Lucid nas Etapas 2–4); para datas em funções puras, usa-se injeção do relógio (`now: Date`) ou `@sinonjs/fake-timers`.
- **Alternativas descartadas:** pacote TS isolado com Vitest na Etapa 1 seguido de migração ou convivência com Japa na Etapa 2.
- **Afeta:** [testes](../arquitetura/testes.md), [Etapa 1](../roadmap/etapa-1.md), [uso de IA](../arquitetura/uso-de-ia-no-desenvolvimento.md)

### 2026-12-15: Captura no DF via importação do usuário (Turnstile) e parser com `cheerio`
- **Decisão:** manter um adaptador por UF usando **`cheerio`** como parser HTML em TypeScript. UFs sem captcha seguem com `GET` pela API; no **DF**, onde a URL do QR Code real exige Cloudflare Turnstile, o usuário abre a nota no próprio navegador, passa pelo desafio e envia o HTML para o app (*Web Share Target*, upload ou *Bookmarklet*), priorizando a **NFC-e Detalhada** (com fallback para a resumida).
- **Motivo:** teste com nota real de 160 itens em 2026-12-15 provou que chaves válidas no DF redirecionam para `DecVisualizador/Nfce/Captcha` (Turnstile), mas após o desafio a **NFC-e Detalhada** abre sem login gov.br e entrega todas as abas num único HTML — com 98,1% dos itens com EAN/GTIN, 100% com NCM, Nome Fantasia e desconto por item (soma exata no centavo). `cheerio` é o paralelo direto ao Jsoup, com HTML5 (`parse5`) e tipagem TS nativa.
- **Alternativas descartadas:** contornar Turnstile ou fazer scraping no servidor (inviável e contra as regras do projeto); foto/OCR como fluxo principal (impraticável para cupons longos e sem EAN/NCM); `node-html-parser` (seletores mais limitados) e `jsdom` (pesado demais para servidor).
- **Afeta:** [captura da nota](../fluxos/captura-da-nota.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-30: Stack AdonisJS 7 + React/Vite (SPA com Tuyau) e hospedagem no Cloud Run + Neon
- **Decisão:** API em **AdonisJS 7** (Node 24+, Lucid, VineJS) e PWA em **Vite + React** como SPA separada em monorepo com tipagem fim-a-fim via **Tuyau** ([plataforma](../arquitetura/plataforma-pwa.md)); hospedagem principal no **Google Cloud Run** (`southamerica-east1`) + **Neon PostgreSQL** usando os US$ 10/mês de crédito do Google Developer Program ([hospedagem](../arquitetura/hospedagem-e-banco.md)), deixando integrações externas para depois do MVP.
- **Motivo:** AdonisJS 7 reaproveita e consolida o domínio do Centavo; a SPA separada (e não acoplada via Inertia) garante navegação 100% offline no supermercado e gera o bundle estático exigido pelo futuro APK via Capacitor; o Cloud Run hospeda containers AdonisJS escalando a zero com IP brasileiro.
- **Alternativas descartadas:** React acoplado via `@adonisjs/inertia` (depende do servidor nas trocas de rota, quebrando offline e Capacitor); API AdonisJS 7 em *Serverless Functions* da Vercel (incompatível com o boot/IoC do framework; se faltar crédito no GCP, o Plano B é front na Vercel/Cloudflare Pages + container em Koyeb/Render ou VM `e2-micro` Always Free + Neon).
- **Afeta:** `AGENTS.md`, `README.md`, [plataforma](../arquitetura/plataforma-pwa.md), [hospedagem e banco](../arquitetura/hospedagem-e-banco.md), [roadmap](../roadmap/roadmap.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-28: Escopo analítico leve no CestaBaixa e coletor em repositório separado
- **Decisão:** entram no CestaBaixa só a extração determinística de peso/medida (`1000ML` → `1 L`, `500G` → `0.5 KG`) antes do *fuzzy match* ([cruzamento](../fluxos/cruzamento-de-produtos.md)) e indicadores simples em SQL/TS na Etapa 4 (menor preço em 90 dias e alerta "abaixo da sua média" no [comparador](../produto/comparador-de-mercados.md)). Coleta agendada de catálogos, regras de atacarejo (`wholesale_min_qty`), séries temporais e predição ficam em repositório separado (`comparador-de-precos`), ligado por API ([roadmap](../roadmap/roadmap.md)).
- **Motivo:** *scrapers* com navegador e modelos preditivos pesam na infraestrutura e esbarram em termos de uso, mas num serviço separado (local ou via Cloud Run Jobs dentro dos US$ 10/mês do Google Developer Program) resolvem EAN e atacarejo sem acoplar o PWA.
- **Alternativas descartadas:** embutir Playwright, Redis/BullMQ e módulo Python no CestaBaixa; UI de lista em Edge.js + HTMX (exige conexão); Cloud SQL/Memorystore 24/7 no GCP (consomem sozinhos os US$ 10/mês).
- **Afeta:** [cruzamento de produtos](../fluxos/cruzamento-de-produtos.md), [modelo de dados](../dominio/modelo-de-dados.md), [comparador de mercados](../produto/comparador-de-mercados.md), [hospedagem e banco](../arquitetura/hospedagem-e-banco.md), [roadmap](../roadmap/roadmap.md)

### 2026-11-28: Resiliência da SEFAZ, unicidade da nota por família e IA fora da Etapa 1
- **Decisão:** falhas temporárias da SEFAZ (5xx/timeout) entram na fila com *backoff* exponencial ([captura](../fluxos/captura-da-nota.md)); `access_key` será única por família/workspace (`(workspace_id, access_key)`), não global ([modelo de dados](../dominio/modelo-de-dados.md)); normalização semântica com Gemini (`responseSchema`) + similaridade textual (`pg_trgm`) entra como apoio na regra 3 do [cruzamento](../fluxos/cruzamento-de-produtos.md), e a interface de IA (`AiExtractionService`) fica adiada para quando houver chamada a modelo.
- **Motivo:** portais estaduais oscilam além da contingência offline; unicidade por família evita duplicar notas na mesma casa sem travar duas famílias que dividam uma compra; manter a Etapa 1 só com parser determinístico evita abstração prematura.
- **Alternativas descartadas:** `access_key UNIQUE` global no banco (bloqueia contas distintas na mesma compra); criar `AiExtractionService` já na Etapa 1 sem uso real.
- **Afeta:** [captura da nota](../fluxos/captura-da-nota.md), [cruzamento de produtos](../fluxos/cruzamento-de-produtos.md), [modelo de dados](../dominio/modelo-de-dados.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-15: Regras e convenções do Centavo, adaptadas
- **Decisão:** o CestaBaixa segue o Centavo, não o centavo-mobile: [uso de IA](../arquitetura/uso-de-ia-no-desenvolvimento.md) (git no PC só com OK; na nuvem, push só na `claude/...` e PR em rascunho com assignee e label `claude`; co-autoria; PRs separados; sessão por tarefa), [convenções de git](../arquitetura/convencoes-de-git.md) (`develop` → `main`, squash no trabalho, merge comum e tag na release; tarefas híbridas `etapa-N.md` + Issues), [testes](../arquitetura/testes.md) (golden do parser, regressão), skills `checar-links` e `preparar-commit-e-pr`, regras de depuração e de saída de comando, processo congelado até o fim da Etapa 1 com retrospectiva por etapa. Repositório público.
- **Motivo:** o Centavo é o projeto trabalhado de fato; o centavo-mobile é uma entrega rápida da faculdade. O porquê de cada regra está no [registro do Centavo](https://github.com/CaioQC/Centavo/blob/develop/docs/decisoes/registro.md) (2026-11-06 a 2026-11-15). Adaptações: dados bancários viram **notas fiscais reais** (inclusive URL do QR Code e chave de acesso); sem escopo de commit até haver código; "Etapa" no lugar de "Fase".
- **Fora, por ora:** homologação e ensaio de release (até haver produção), ADRs, backlog no vault (tarefas direto nas Issues), subagentes (até haver código) e a nota de padrões de arquitetura (Etapa 1).
- **Afeta:** `CLAUDE.md`, `README.md`, `.claude/skills/`, `.github/pull_request_template.md`, [roadmap](../roadmap/roadmap.md), [glossário](../produto/glossario.md), [início](../inicio.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-15: Nome "CestaBaixa"
- **Decisão:** o projeto se chama CestaBaixa; pasta e repositório `cestabaixa`.
- **Motivo:** trocadilho com "cesta básica" que fala de preço, o diferencial do app; "dar baixa" também é riscar um item da lista. Em 2026-11-15 não havia app nem marca com o nome, e `cestabaixa.com.br`, `.app.br`, `.com` e `.app` estavam livres (consulta RDAP). O INPI não foi consultado.
- **Alternativas descartadas:** "Cestou" (já existe um app brasileiro de lista de compras compartilhada com esse nome em `cestou.app.br`, e os domínios estão registrados); "Notinha", "Feira", "Despensa", "Troco" e "Pechincha" (sugestões que não foram escolhidas).
- **Afeta:** `CLAUDE.md`, `README.md`, [início](../inicio.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-15: Complemento do plano: compras sem nota e comparador de mercados
- **Decisão:** do [complemento](../historico/complemento-comparador-e-compras-sem-nota.md), entram no MVP a fila de notas em contingência, o lançamento manual no checklist, a origem do preço (`nfce` / `manual`, o manual visível só para quem digitou) e a rede do mercado derivada do CNPJ. O comparador entra como **pessoal** (só as notas do próprio usuário, com vínculo confirmado). Base de preços da cidade, atacarejo, leitor de código de barras e OCR ficam para depois; scraping de encartes fica de fora. Detalhes em [compras sem nota](../fluxos/compras-sem-nota.md) e [comparador de mercados](../produto/comparador-de-mercados.md).
- **Motivo:** sem EAN no DF, comparar redes diferentes depende de vínculo feito pelo usuário. A base da cidade depende de muitos usuários e de LGPD. Scraping é proibido na Vercel, pesado no Cloudflare grátis, raramente traz EAN e cada rede tem um layout.
- **Alternativas descartadas:** tabela `historico_precos` separada (a compra manual vira uma nota com origem `manual`, e o histórico tem um caminho só); `cnpj` como chave primária de `stores` (mantém `id`, como nas outras tabelas).
- **Afeta:** [captura da nota](../fluxos/captura-da-nota.md), [modelo de dados](../dominio/modelo-de-dados.md), [roadmap](../roadmap/roadmap.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-15: TypeScript no front e no back
- **Decisão:** o projeto inteiro é em TypeScript: o PWA, a API e o parser da SEFAZ. Framework e bibliotecas ficam para a Etapa 1.
- **Motivo:** o PWA já é JavaScript; com uma linguagem só, os tipos (item da nota, mercado, lista) e a lógica de sincronização offline ficam num lugar. O back-end é pequeno (parser, gravação, comparação de preços) e não pede a estrutura do Spring. TypeScript também roda nos planos grátis da Cloudflare e da Vercel, e o estudo serve ao Centavo (AdonisJS).
- **Alternativas descartadas:** Java/Spring (o Caio já é produtivo nele e o Jsoup é ótimo para HTML, mas seriam duas linguagens, e o Java não roda nas *serverless functions* grátis).
- **Afeta:** [questões em aberto](../produto/questoes-em-aberto.md), `CLAUDE.md`

### 2026-11-15: Primeiro fazer funcionar: sem monetização e sem depender do EAN
- **Decisão:** a monetização fica adiada; o foco é o app funcionar. O item é identificado pelo **CNPJ do mercado + código interno** (regra 2 do [cruzamento](../fluxos/cruzamento-de-produtos.md)); o EAN entra quando vier, mas não é necessário. A comparação de preços vale dentro do mesmo mercado; entre mercados, só com vínculo confirmado pelo usuário.
- **Motivo:** no DF, o EAN só está no XML ou na versão completa da página, que exigem login gov.br, certificado ou captcha ([captura da nota](../fluxos/captura-da-nota.md)). O código do mercado basta para o uso do Caio.
- **Alternativas descartadas:** ler o XML com a senha gov.br do usuário (o app não deve pedir); depender do EAN para o catálogo global.
- **Afeta:** [cruzamento](../fluxos/cruzamento-de-produtos.md), [monetização](../produto/monetizacao.md), [roadmap](../roadmap/roadmap.md), [questões em aberto](../produto/questoes-em-aberto.md)

### 2026-11-15: Plano dividido num vault do Obsidian
- **Decisão:** o plano único foi dividido em notas pequenas em `docs/`, no formato do Centavo (links Markdown relativos, kebab-case, registro de decisões, Mermaid). O texto original fica em [historico/plano-original.md](../historico/plano-original.md), só para consulta. O nome "Lista de Compras" e a pasta `lista-de-compras` são provisórios.
- **Motivo:** cada sessão do Claude lê só a nota do assunto; o formato já funciona no Centavo. Processo mínimo: sem ADRs, agentes nem branches definidos antes de existir código (lição da revisão de processo do Centavo, também de 2026-11-15).
- **Afeta:** [início](../inicio.md), `CLAUDE.md`

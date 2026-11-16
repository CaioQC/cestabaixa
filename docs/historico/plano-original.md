# Plano de Projeto: App de Lista de Compras & Comparativo de Preços (NFC-e)

## 1. Visão Geral e Proposta de Valor
* **Problema:** Anotar preços manualmente no supermercado é demorado e sujeito a erros. Aplicativos existentes cobram assinatura para liberar histórico, têm interfaces poluídas ou separam a experiência de lista de compras da leitura de notas fiscais.
* **Solução:** Um aplicativo leve focado em duas tarefas principais:
  1. **Checklist rápido** para uso nos corredores do supermercado (inclusive sem internet).
  2. **Leitura automática da nota fiscal via QR Code**, cruzando os preços pagos com os meses anteriores para mostrar o que subiu ou caiu de preço ("inflação pessoal").
* **Diferenciais:** 100% gratuito para o consumidor, sem necessidade de instalação via lojas oficiais e compartilhamento simples com familiares.

---

## 2. Captura Automática de Dados (Nota Fiscal)

### 2.1. Fluxo Principal: QR Code da NFC-e / CF-e SAT
* **Como funciona:** A câmera lê o QR Code impresso no rodapé do cupom fiscal, que contém a URL pública do portal da SEFAZ do estado.
* **Extração:** O backend faz uma requisição HTTP para essa URL e realiza o *parsing* do HTML para extrair os dados estruturados:
  * Nome do produto, código interno do supermercado e código de barras (EAN/GTIN, quando disponível).
  * Quantidade, unidade de medida (`UN`, `KG`), valor unitário e valor total.
  * Data/hora da compra, nome e CNPJ do estabelecimento.
* **Plano B (Contingência):** Para recibos sem QR Code, utilizar OCR local (ex: Google ML Kit) ou envio da foto para um modelo multimodal (ex: Gemini Flash) retornando JSON estruturado.

### 2.2. Padronização e Cruzamento de Produtos entre Meses
Como cada mercado abrevia os nomes de forma diferente (ex: `LEITE INT ITALAC 1L` vs. `LT UHT INTEGRAL ITALAC 1000ML`), o vínculo entre compras deve seguir esta ordem de prioridade:
1. **Código EAN / GTIN (Código de Barras):** Garante 100% de precisão mesmo em supermercados diferentes.
2. **CNPJ do Mercado + Código Interno do Item:** Garante precisão quando o usuário volta ao mesmo supermercado nos meses seguintes.
3. **Similaridade de Texto + Confirmação Única:** Quando não houver EAN e os mercados forem diferentes, o app sugere o vínculo uma única vez (*"Este item é o mesmo que Leite Integral Italac 1L?"*) e memoriza a associação para o futuro.

---

## 3. Plataforma e Distribuição (Android e iPhone)
* **Tecnologia Escolhida:** **PWA (Progressive Web App)**.
* **Por que PWA?**
  * Um único código-fonte atende Android e iOS.
  * No **iPhone**, o usuário instala diretamente pelo Safari (*Compartilhar > Adicionar à Tela de Início*), evitando a taxa anual de US$ 99 da Apple Developer e sem expiração de certificados.
  * Abre em tela cheia (sem barra de navegador), acessa a câmera para ler QR Codes e recebe atualizações instantaneamente.
* **Cuidados Específicos para iOS:**
  * Exibir instrução visual caso o usuário abra o link fora do Safari (ex: navegador interno do WhatsApp).
  * Usar domínio com **HTTPS obrigatório** (exigência da Apple para liberar acesso à câmera).
  * Utilizar *Service Workers* e *IndexedDB* para o checklist funcionar offline dentro do mercado, sincronizando com a nuvem assim que houver sinal.

---

## 4. Arquitetura, Hospedagem e Banco de Dados (Custo Zero)

Para funcionar 24/7 no 4G/5G sem depender de computador ligado em casa e sem sofrer pausas definitivas por inatividade mensal:

### 4.1. Stack Recomendada (Serverless)
* **Opção A — Vercel + Neon:**
  * **Frontend + API (Vercel — Plano Hobby Grátis):** Hospeda o PWA com HTTPS automático e uma *Serverless Function* configurada na região **São Paulo (`gru1`)** para fazer o scraping da SEFAZ sem bloqueio geográfico.
  * **Banco de Dados (Neon — Plano Grátis):** PostgreSQL com **512 MB** gratuitos. Entra em repouso quando ocioso e acorda sozinho em menos de 1 segundo ao abrir o app.
* **Opção B — Tudo na Cloudflare:**
  * **Cloudflare Workers + D1 (Grátis):** Frontend, API de leitura da SEFAZ (até 100 mil req/dia) e banco SQLite de **5 GB** sem pausa por inatividade.

### 4.2. Boas Práticas de Armazenamento e Escala
* Cada item extraído ocupa apenas ~350 bytes. Com **512 MB**, é possível armazenar o histórico de **20 usuários ativos por mais de 20 anos**.
* **Regras para não lotar o banco:**
  * **Nunca salvar fotos ou o HTML bruto** da página da SEFAZ; extrair os dados em memória e gravar apenas texto/números limpos.
  * **Catálogo compartilhado:** Criar uma tabela global de produtos (indexada pelo EAN) compartilhada entre todos os usuários, mantendo separadas apenas as tabelas leves de compras individuais.
  * **Cabeçalhos HTTP:** Enviar um `User-Agent` padrão de navegador nas requisições à SEFAZ para evitar bloqueios.

---

## 5. Estratégias de Monetização (Sem Planos Pagos)

Como o usuário está em momento de alta intenção de compra, é possível monetizar mantendo o app 100% gratuito:

### Fase 1: Desde o Lançamento (Poucos Usuários)
1. **Links de Afiliados Contextuais (Amazon, Mercado Livre, Shopee):**
   * Quando a nota fiscal indicar aumento expressivo em itens não perecíveis ou recorrentes (café, sabão líquido, fraldas, ração), exibir um botão discreto: *"Buscar oferta mais barata online"*.
2. **Anúncios Web (Google AdSense):**
   * Inserir banners apenas nas telas de análise (gráfico de inflação mensal e resumo da nota). **Evitar** anúncios na tela de checklist para não atrapalhar o uso no corredor.
3. **Afiliados Financeiros (CPA):**
   * Exibir recomendações contextuais de cartões sem anuidade com cashback em supermercados na tela de fechamento de gastos do mês.

### Fase 2: Com Base Ativa Regional (Médio/Longo Prazo)
4. **Retail Media para Mercados de Bairro:**
   * Cobrar mensalidade de supermercados locais para destacar ofertas semanais ou sugerir trocas inteligentes na lista de usuários próximos.
5. **Cashback Patrocinado pela Indústria:**
   * Campanhas em que fabricantes oferecem reembolso na compra de produtos específicos validados via EAN na nota fiscal.
6. **Inteligência de Preços B2B (Dados Anonimizados):**
   * Venda de relatórios agregados de variação de preços por região/categoria para varejistas e distribuidoras (100% anonimizados e sem dados pessoais, em conformidade com a LGPD).

---

## 6. Roadmap Sugerido para o MVP

- [ ] **Etapa 1 — Prova de Conceito (Parser SEFAZ):** Criar script em Node.js/TypeScript que recebe a URL de uma NFC-e real do seu estado e retorna o JSON com os produtos e preços.
- [ ] **Etapa 2 — Banco de Dados:** Subir o PostgreSQL (Neon) ou SQLite (Cloudflare D1) com as tabelas de `usuarios`, `mercados`, `produtos_globais`, `notas_fiscais` e `itens_nota`.
- [ ] **Etapa 3 — PWA & Leitor de QR Code:** Criar interface mobile-first com suporte a instalação no iOS/Android, checklist offline e leitor de QR Code via câmera.
- [ ] **Etapa 4 — Motor de Comparação:** Implementar a tela de histórico por produto mostrando a variação percentual (`+%` ou `-%`) em relação à última compra e à média dos últimos meses.
- [ ] **Etapa 5 — Primeiros Testes e Monetização:** Compartilhar o link com um grupo inicial de ~20 pessoas e integrar os primeiros links de afiliados contextuais.
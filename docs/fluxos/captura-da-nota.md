# Captura da nota fiscal

## Fluxo principal: QR Code da NFC-e / CF-e SAT
1. A câmera lê o QR Code do rodapé do cupom. Ele contém a URL pública de consulta no portal da SEFAZ do estado.
2. O back-end faz a requisição HTTP para essa URL e faz o *parsing* do HTML.
3. Extrai, em memória:
   - nome do produto, código interno do mercado e EAN/GTIN (quando houver);
   - quantidade, unidade (`UN`, `KG`), valor unitário e valor total;
   - data e hora da compra, nome e CNPJ do estabelecimento.
4. Grava só os dados limpos ([modelo de dados](../dominio/modelo-de-dados.md)). **Nunca** o HTML bruto nem fotos.

Depois da extração, os itens passam pelo [cruzamento de produtos](cruzamento-de-produtos.md).

```mermaid
sequenceDiagram
  participant App as PWA
  participant API
  participant SEFAZ as Portal da SEFAZ
  App->>API: URL lida do QR Code
  API->>SEFAZ: GET (User-Agent de navegador)
  SEFAZ-->>API: HTML da consulta pública
  API->>API: parsing e normalização
  API-->>App: itens, mercado e data
```

## Cuidados
- Mandar um `User-Agent` padrão de navegador nas UFs em que a API faz `GET` direto.
- Cada estado tem um portal e um HTML diferentes: o parser é **um adaptador por estado** usando **`cheerio`**, começando pelo DF.
- A página pode mostrar CPF e nome do consumidor: descartar na extração, nunca gravar.
- Unidades variam além de `UN` e `KG` (na nota real do DF apareceram `Un`, `PC`, `Pt`, `La`, `Kg`, `Gf`, `Fr`): normalizar em texto curto, não em enum rígido.

## Distrito Federal (validado com nota real em 2026-12-15)
- **URL do QR Code e Turnstile:** em 2026-11-15 (chave inválida), `http://www.fazenda.df.gov.br/nfce/qrcode?p=...` devolvia erro 205 antes do captcha. Com uma **nota real** (testado em 2026-12-15), a URL redireciona para `https://ww1.receita.fazenda.df.gov.br/DecVisualizador/Nfce/Captcha?Chave=...` com **Cloudflare Turnstile** + botão *"Continuar consulta de NFC-e"*. Contornar captcha não é opção, logo a API não faz `GET` direto na SEFAZ-DF.
- **Fluxo adotado no DF:** o app lê o QR Code e abre a URL no navegador do usuário; após passar pelo Turnstile, o usuário envia/compartilha o HTML para o CestaBaixa (via *Web Share Target*, upload de arquivo ou *Bookmarklet*), sem nenhuma requisição do servidor para a SEFAZ-DF.
- **Visão resumida vs. NFC-e Detalhada:** após o Turnstile, a página resumida (`#collapse1`) lista todos os itens com código interno `(Cód: ...)`, `Qtde.` (ponto decimal), `UN`, `Vl. Unit.` e `Vl. Total` (vírgula decimal), sem EAN e só com desconto total no rodapé. Nessa mesma página há o botão *"Visualizar NFC-e Detalhada"*, que abre `DecVisualizador/NfceCompleta/<chave>?token=...` **sem login gov.br nem novo captcha**.
- **Por que priorizar a NFC-e Detalhada:** todas as 8 abas vêm num único HTML bem estruturado (`<div class="sub-titulo">` + `<div class="campo-xml">`), trazendo **Nome Fantasia**, **Data de Emissão com `-03:00`**, **Código EAN Comercial/Tributável** (98,1% dos 160 itens da nota real; só itens `Kg` vieram como `SEM GTIN`), **NCM** (100%) e **Valor do Desconto por item** (essencial para o preço unitário real). A visão resumida fica como fallback.
- **Consumidor:** fica isolado em `#collapse2` (resumida) e `#abaDestinatario` (detalhada), descartado no parser.
- **Fixtures anonimizadas:** `fixtures/nfce/df-exemplo.html` (resumida) e `fixtures/nfce/df-detalhada-exemplo.html` (detalhada).
- **Consulta pela chave digitada e XML:** `/nfce/consulta` continua exigindo login gov.br + Turnstile, e baixar o XML exige login/certificado — ambos seguem fora do app.

## Contingência e indisponibilidade da SEFAZ
Sem internet no caixa, o mercado imprime a nota com QR Code válido e a transmite à SEFAZ depois: em geral em até 24 h, mas ela ainda pode ser autorizada fora do prazo (código 150). Fontes: [SEFAZ-PE](https://www.sefaz.pe.gov.br/Servicos/Nota-Fiscal-de-Consumidor-Eletronica/Paginas/contingencia.aspx), [fórum ACBr](https://www.projetoacbr.com.br/forum/topic/16267-nfce-e-conting%C3%AAncia-off-line/).
- Se a SEFAZ disser que a chave **não foi encontrada**, a URL entra numa fila e a nota fica `pending_sefaz`. O app tenta de novo em segundo plano por **até 7 dias**, sem pedir para ler o cupom de novo, e então desiste avisando o usuário.
- Se o portal da SEFAZ falhar temporariamente (**timeout ou HTTP 5xx**), a nota também vai para a fila de reprocessamento com **backoff exponencial** (com possibilidade futura de fallback recebendo o HTML pelo cliente, nunca contornando captcha).
- Se a chave for **inválida** (ex.: erro 205, dígito verificador do CNPJ, visto no DF), não entra na fila: o QR Code está errado ou foi mal lido.
- Mecanismo da fila: um *Cron Trigger* (5 no Cloudflare grátis) ou nova tentativa quando o app abrir. Fica para a Etapa 2.
- **QR Code lido sem internet no mercado (Etapa 3):** se o aparelho estiver offline na hora da leitura, a URL bruta entra numa fila local no IndexedDB e é enviada para a API assim que a conexão voltar.

## Plano B: recibo sem QR Code
OCR local (ex.: Google ML Kit) ou foto enviada a um modelo multimodal (ex.: Gemini Flash) que devolve JSON estruturado. Riscos e escolha em [questões em aberto](../produto/questoes-em-aberto.md). Compras que não têm nota nenhuma: [compras sem nota](compras-sem-nota.md).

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
- Mandar um `User-Agent` padrão de navegador para evitar bloqueio.
- Cada estado tem um portal e um HTML diferentes: o parser é **um adaptador por estado**, começando pelo estado do Caio.
- A página pode mostrar CPF e nome do consumidor: descartar na extração, nunca gravar.

## Distrito Federal (verificado em 2026-11-15)
- O QR Code aponta para `http://www.fazenda.df.gov.br/nfce/qrcode?p=<chave>|2|1|1|<hash>`, que redireciona para o visualizador em `ww1.receita.fazenda.df.gov.br/DecVisualizador/...`.
- **Sem captcha e sem login nesse caminho.** Com uma chave inválida, tanto o navegador quanto o `curl` (com e sem `User-Agent`) receberam 200 e uma página de erro com o código da rejeição (ex.: 205, dígito verificador do CNPJ inválido). Não apareceu desafio da Cloudflare.
- **A consulta pela chave digitada** (`/nfce/consulta`) leva para o portal de serviços da Receita do DF, com login gov.br e Cloudflare Turnstile. Ela não serve como entrada do app: só a URL do QR Code serve.
- **Visualização completa:** a rota `DecVisualizador/NfceCompleta/<chave>` existe. Acessada direto, ela responde 403 com a mensagem "Proibido", que acontece "quando há a tentativa de acesso direto a página sem antes passar pelo CAPTCHA". As outras rotas testadas dão 404. Ou seja, a versão completa da nota fica atrás de captcha; não se sabe se quem chega pelo QR Code consegue abri-la.
- **XML:** pelas regras nacionais (Ajuste SINIEF 19/2016 e NT 2021.003), o XML da NFC-e sempre tem `cEAN` e `cEANTrib` em cada item, com o GTIN ou o texto `SEM GTIN`. O DF não oferece download público do XML: a API da Infosimples entra com login (CPF e senha ou certificado digital) em `/documentosfiscais/consultar`, e relatos de outros estados dizem que baixar o XML exige certificado. Ler o XML exigiria a senha gov.br do usuário, o que o app não deve pedir.
- **Ainda não testado:** a página de uma nota real (o que a versão simples mostra e se ela tem link para a completa), e se o portal, que fica atrás da Cloudflare, bloqueia requisições de servidores fora do Brasil.

## Contingência e indisponibilidade da SEFAZ
Sem internet no caixa, o mercado imprime a nota com QR Code válido e a transmite à SEFAZ depois: em geral em até 24 h, mas ela ainda pode ser autorizada fora do prazo (código 150). Fontes: [SEFAZ-PE](https://www.sefaz.pe.gov.br/Servicos/Nota-Fiscal-de-Consumidor-Eletronica/Paginas/contingencia.aspx), [fórum ACBr](https://www.projetoacbr.com.br/forum/topic/16267-nfce-e-conting%C3%AAncia-off-line/).
- Se a SEFAZ disser que a chave **não foi encontrada**, a URL entra numa fila e a nota fica `pending_sefaz`. O app tenta de novo em segundo plano por **até 7 dias**, sem pedir para ler o cupom de novo, e então desiste avisando o usuário.
- Se o portal da SEFAZ falhar temporariamente (**timeout ou HTTP 5xx**), a nota também vai para a fila de reprocessamento com **backoff exponencial** (com possibilidade futura de fallback recebendo o HTML pelo cliente, nunca contornando captcha).
- Se a chave for **inválida** (ex.: erro 205, dígito verificador do CNPJ, visto no DF), não entra na fila: o QR Code está errado ou foi mal lido.
- Mecanismo da fila: um *Cron Trigger* (5 no Cloudflare grátis) ou nova tentativa quando o app abrir. Fica para a Etapa 2.
- **QR Code lido sem internet no mercado (Etapa 3):** se o aparelho estiver offline na hora da leitura, a URL bruta entra numa fila local no IndexedDB e é enviada para a API assim que a conexão voltar.

## Plano B: recibo sem QR Code
OCR local (ex.: Google ML Kit) ou foto enviada a um modelo multimodal (ex.: Gemini Flash) que devolve JSON estruturado. Riscos e escolha em [questões em aberto](../produto/questoes-em-aberto.md). Compras que não têm nota nenhuma: [compras sem nota](compras-sem-nota.md).

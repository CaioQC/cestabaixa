# Glossário

| Termo | Significado |
|---|---|
| **NFC-e** | Nota Fiscal de Consumidor Eletrônica: o cupom do mercado. O CF-e SAT é o equivalente usado em alguns estados. |
| **DANFE NFC-e** | A versão impressa (ou de consulta) da NFC-e, com os itens e o QR Code no rodapé. |
| **QR Code da nota** | Aponta para a página pública de consulta no portal da SEFAZ do estado. É a entrada do app ([captura da nota](../fluxos/captura-da-nota.md)). |
| **Chave de acesso** | Número de 44 dígitos que identifica a nota. Com ela (ou com a URL do QR Code), qualquer um abre a nota: é tratada como dado sensível. |
| **SEFAZ** | Secretaria da Fazenda do estado, que autoriza e publica as notas. No DF, a Receita do DF. |
| **Contingência offline** | Nota emitida sem internet no caixa e transmitida à SEFAZ depois (em geral até 24 h). Enquanto não chega, a consulta diz "chave não encontrada". |
| **CNPJ raiz** | Os 8 primeiros dígitos do CNPJ: identificam a empresa. As filiais da mesma rede mudam só o final. |
| **Código interno** | O código do produto no sistema do mercado (`store_code`). Com o CNPJ, identifica o item ([cruzamento](../fluxos/cruzamento-de-produtos.md)). |
| **EAN / GTIN** | O código de barras do produto. Está no XML da nota, mas no DF não vem pela página do QR Code. |
| **Vínculo de produto** | A confirmação de que dois itens (de mercados diferentes) são o mesmo produto, memorizada em `product_links`. |
| **Origem do preço** | `nfce` (lido da SEFAZ) ou `manual` (digitado pelo usuário, visível só para ele) ([compras sem nota](../fluxos/compras-sem-nota.md)). |
| **Pago por** | Quem pagou a nota (`paid_by_user_id`), que pode ser diferente de quem leu o QR Code. |
| **Inflação pessoal** | A variação do preço do que o próprio usuário compra, em relação à última compra e à média dos últimos meses. |
| **Centavos** | Unidade de todo valor monetário no sistema, em inteiros, como no Centavo. |

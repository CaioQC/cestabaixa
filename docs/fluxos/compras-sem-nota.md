# Compras sem nota

Nem toda compra tem NFC-e: feira, hortifruti e açougue de MEI costumam não emitir, e a nota em contingência demora para chegar à SEFAZ. Para a nota em contingência, ver [captura da nota](captura-da-nota.md).

## Lançamento rápido no checklist (MVP)
Ao marcar um item da lista (ex.: `[x] Banana Prata`) fora de um mercado com nota, abre um teclado numérico ao lado para digitar só o valor pago (~2 s por item). Nome e categoria vêm da lista. Mercado é opcional.

**No modelo:** o lançamento vira uma nota com origem `manual`, sem chave de acesso, e seus itens são itens de nota como os outros ([modelo de dados](../dominio/modelo-de-dados.md)). O histórico de preços tem um caminho só.

## Origem do preço
| Origem | De onde vem | Quem vê |
|---|---|---|
| `nfce` | Página da SEFAZ | O usuário; no futuro, também a base de preços da cidade ([comparador](../produto/comparador-de-mercados.md)). |
| `manual` | Digitado pelo usuário | **Só o próprio usuário.** Nunca entra em comparação com dados de outras pessoas, para um erro de digitação não poluir a base. |

## Depois do MVP
- **Leitor de código de barras** (mercadinho sem nota, item industrializado): lê o EAN da embalagem e pede só o preço. O catálogo próprio vai ter pouco EAN, porque a NFC-e do DF não traz; precisa de uma base externa, como o Open Food Facts (cobertura no Brasil a verificar). Bônus: escanear a embalagem de um item já comprado liga o EAN ao código do mercado e permite comparar redes diferentes ([cruzamento](cruzamento-de-produtos.md)).
- **OCR do preço** (etiqueta de gôndola, recibo simples): só o número, lido pela câmera no navegador. É parte do plano B das [questões em aberto](../produto/questoes-em-aberto.md).

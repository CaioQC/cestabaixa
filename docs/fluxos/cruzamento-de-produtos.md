# Cruzamento de produtos entre compras

Cada mercado abrevia os nomes de um jeito (`LEITE INT ITALAC 1L` vs. `LT UHT INTEGRAL ITALAC 1000ML`). Para comparar preços entre meses, cada item da nota é ligado a um produto, nesta ordem de prioridade:

1. **EAN/GTIN (código de barras):** precisão total, mesmo entre mercados diferentes.
2. **CNPJ do mercado + código interno do item:** precisão total quando o usuário volta ao mesmo mercado.
   **É a regra principal** ([decisão de 2026-11-15](../decisoes/registro.md)): no DF, o EAN não vem pela página do QR Code, então a regra 1 só se aplica quando o EAN aparecer por outro meio. Muitos sistemas de caixa usam o próprio EAN como código interno, mas isso não é garantido e o app não deve supor.
3. **Similaridade de texto + confirmação única:** sem EAN e em mercado diferente, o app sugere o vínculo uma vez ("Este item é o mesmo que Leite Integral Italac 1L?") e memoriza a resposta.

```mermaid
flowchart TD
  I[Item da nota] --> E{Tem EAN?}
  E -- sim --> P[Produto global pelo EAN]
  E -- não --> C{Já visto neste CNPJ<br/>com este código?}
  C -- sim --> V[Vínculo já memorizado]
  C -- não --> S[Sugere produto parecido]
  S --> U{Usuário confirma?}
  U -- sim --> M[Memoriza o vínculo]
  U -- não --> N[Produto novo]
```

## Comparação de preços
Na tela de histórico do produto: variação percentual (`+%` / `-%`) em relação à **última compra** e à **média dos últimos meses** (Etapa 4 do [roadmap](../roadmap/roadmap.md)). Itens vendidos por `KG` comparam o preço por quilo, não o total.

Onde ficam os vínculos: [modelo de dados](../dominio/modelo-de-dados.md). Se o vínculo memorizado é do usuário ou de todos, está em [questões em aberto](../produto/questoes-em-aberto.md).

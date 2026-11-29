# Cruzamento de produtos entre compras

Cada mercado abrevia os nomes de um jeito (`LEITE INT ITALAC 1L` vs. `LT UHT INTEGRAL ITALAC 1000ML`). Para comparar preços entre meses, cada item da nota é ligado a um produto, nesta ordem de prioridade:

1. **EAN/GTIN (código de barras):** precisão total, mesmo entre mercados diferentes.
2. **CNPJ do mercado + código interno do item:** precisão total quando o usuário volta ao mesmo mercado.
   **É a regra principal** ([decisão de 2026-11-15](../decisoes/registro.md)): no DF, o EAN não vem pela página do QR Code, então a regra 1 só se aplica quando o EAN aparecer por outro meio. Muitos sistemas de caixa usam o próprio EAN como código interno, mas isso não é garantido e o app não deve supor.
3. **Similaridade de texto + confirmação única:** sem EAN e em mercado diferente, o app sugere o vínculo uma vez ("Este item é o mesmo que Leite Integral Italac 1L?") e memoriza a resposta. Antes da busca textual, o item passa por limpeza de string e extração determinística de medida (`1000ML` → `1 L`, `500G` → `0.5 KG`), evitando juntar embalagens de tamanhos diferentes. A busca de candidatos combina similaridade textual (ex.: `pg_trgm`, se o banco for PostgreSQL) e, para itens inéditos sem correspondência clara, classificação estruturada via Gemini Flash (`responseSchema`) encapsulada num serviço próprio quando essa etapa entrar (a Etapa 1 mantém apenas o parser determinístico).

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
Na tela de histórico do produto: variação percentual (`+%` / `-%`) em relação à **última compra** e à **média dos últimos meses**, além do **menor preço nos últimos 90 dias** e de um selo quando estiver **abaixo da média recente** (Etapa 4 do [roadmap](../roadmap/roadmap.md), em SQL/TS puro). Itens vendidos a granel ou com medida extraída comparam o preço por unidade base (`KG` / `L`), não apenas o total da embalagem.

Onde ficam os vínculos: [modelo de dados](../dominio/modelo-de-dados.md). Se o vínculo memorizado é do usuário ou de todos, está em [questões em aberto](../produto/questoes-em-aberto.md).

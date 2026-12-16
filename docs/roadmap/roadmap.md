# Roadmap do MVP

Status: ⬜ não iniciada · 🟨 em andamento · ✅ concluída. Cada etapa é uma Milestone no GitHub, e as histórias e os critérios de aceite de cada uma ficam em `etapa-N.md` nesta pasta, escritos quando ela começa ([convenções de git](../arquitetura/convencoes-de-git.md)). **Ao fechar uma etapa,** escreva no fim do `etapa-N.md` uma retrospectiva de umas cinco linhas: o que funcionou, o que travou e o que muda no processo. É o momento combinado para rever o processo. Antes da Etapa 1, resolver o que está em "Bloqueiam a Etapa 1" nas [questões em aberto](../produto/questoes-em-aberto.md).

| Etapa | Status | O que entrega |
|---|---|---|
| **1 — Prova de conceito do parser da SEFAZ** | 🟨 | Módulo em TypeScript (`cheerio`) que recebe o HTML de uma NFC-e do DF (priorizando a **NFC-e Detalhada**, com fallback para a resumida) e devolve o JSON com os produtos, EAN/NCM, descontos e preços em centavos ([captura da nota](../fluxos/captura-da-nota.md), [Etapa 1](etapa-1.md)). Pronta quando listar todos os itens com código do mercado, descrição, quantidade, unidade e valores, e separar Turnstile, "chave não encontrada" (contingência) e "chave inválida". Também: definir as bibliotecas auxiliares (leitor de QR Code, IndexedDB) e nomear os padrões de arquitetura dentro do monorepo AdonisJS 7 + React/Vite. |
| **2 — Banco de dados** | ⬜ | O banco escolhido com as tabelas do [modelo de dados](../dominio/modelo-de-dados.md) e a fila das notas em contingência. |
| **3 — PWA e leitor de QR Code** | ⬜ | Interface mobile-first, instalável no iOS e no Android, checklist offline com lançamento rápido do preço ([compras sem nota](../fluxos/compras-sem-nota.md)) e leitor de QR Code pela câmera ([plataforma](../arquitetura/plataforma-pwa.md)). |
| **4 — Motor de comparação** | ⬜ | Histórico por produto com a variação (`+%` / `-%`) em relação à última compra e à média dos últimos meses ([cruzamento](../fluxos/cruzamento-de-produtos.md)), e o comparador pessoal entre mercados ([comparador](../produto/comparador-de-mercados.md)). |
| **5 — Primeiros testes** | ⬜ | Link para um grupo de ~20 pessoas; release `1.0.0`. A [monetização](../produto/monetizacao.md) está adiada. |

## Ideias futuras
Fora do MVP; nada é desenhado nem implementado antes de o MVP (e, na integração, o Centavo) estar pronto. As ideias de compras sem nota e do comparador para depois do MVP estão nas notas deles: [compras sem nota](../fluxos/compras-sem-nota.md) e [comparador de mercados](../produto/comparador-de-mercados.md).

### Inflação pessoal ponderada vs. índices oficiais (a validar)
- **Cesta ponderada do usuário:** além da variação individual por produto da Etapa 4 ([cruzamento](../fluxos/cruzamento-de-produtos.md)), calcular a inflação mensal e acumulada ponderada pelas quantidades habituais compradas pela família, considerando apenas itens recorrentes (`product_id` presente nos dois períodos comparados) para compras esporádicas caras não distorcerem o índice.
- **Comparativo com o IPCA:** confrontar a variação da cesta real do usuário contra o IPCA oficial (geral e grupo Alimentação no Domicílio, via API pública do Banco Central/SGS e recorte regional de Brasília pelo SIDRA/IBGE) para mostrar quanto o custo de mercado pessoal descolou da inflação oficial.

### Integração com o Centavo
- **Ideia:** ligar cada nota à transação correspondente no Centavo, para abrir a compra no mercado em itens (subcategorias, compra dividida em categorias) e explicar o orçamento de mercado pela "inflação pessoal" (o preço subiu ou a quantidade aumentou?).
- **Direção dos dados:** o Centavo, que roda local, **puxa** as notas do usuário pela API da lista. Transação bancária nunca vai para a nuvem da lista (regra de dados bancários do Centavo).
- **Acoplamento fraco:** a lista expõe uma exportação estável das notas (CNPJ, data e hora, total, itens, valores em centavos); no Centavo, ela entra por um adaptador, como a Pluggy.
- **Casamento nota ↔ transação:** valor igual, data próxima e o CNPJ do estabelecimento, se a Pluggy trouxer (verificar nos fatos verificados do Centavo).
- **A nota só detalha, nunca cria gasto:** o Centavo usa uma nota apenas para abrir uma transação que já veio do banco. Nota sem transação correspondente é ignorada. Assim, a nota de outra pessoa da família, paga com o cartão dela, não gera falso alarme: no Centavo de quem não pagou, ela não tem par.
- **Lista ≠ nota:** a lista é compartilhada pela família (quem marcou o quê interessa só a ela). A nota tem um dono, **"pago por"**, que por padrão é quem leu o QR Code e pode ser trocado na hora. O Centavo puxa só as notas pagas pelo usuário dele; isso evita trazer notas à toa, e a regra acima cobre o erro de marcação.
- **CPF na nota: descartado como forma de saber quem pagou.** Mostra quem pediu a nota, não quem pagou; pode vir mascarado na consulta pública (não verificado no DF); e exigiria guardar o CPF de cada usuário, contra a regra de descartá-lo na leitura. Hash não protege: são cerca de 1 bilhão de CPFs possíveis, fáceis de testar todos. O casamento com a transação bancária prova melhor quem pagou.
- **Barato de preparar já:** guardar a forma de pagamento da nota (crédito, débito, Pix) no [modelo de dados](../dominio/modelo-de-dados.md) deixaria o casamento mais certeiro.

### Integração com o Comparador de Preços (`comparador-de-precos`)
- **Separação de responsabilidades:** o CestaBaixa foca no corredor do mercado (PWA offline + leitura da NFC-e); o repositório irmão `comparador-de-precos` cuida da coleta agendada de catálogos online (ex.: Assaí e Dia a Dia), séries temporais, índice de cesta básica (IPM), sazonalidade e predição.
- **CestaBaixa → Comparador (pull):** o comparador consome a exportação de notas (`nfce`, nunca `manual`) pela API para cruzar preços pagos na loja física com os preços anunciados online.
- **Comparador → CestaBaixa (enriquecimento opcional):** os catálogos online trazem duas informações que a consulta pública da NFC-e do DF omite: **quantidade mínima e preço de atacado** (`wholesale_min_qty`) e, em vários itens, o **EAN**. O comparador pode publicar snapshots limpos de catálogo/referência sem o CestaBaixa rodar *scrapers*.

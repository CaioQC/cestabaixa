# Complemento ao Plano: Comparador de Mercados & Compras sem Nota Fiscal

Este documento detalha apenas as adições estruturais ao plano original, cobrindo a comparação de preços entre redes (ex: Assaí vs. Dia a Dia) e o registro de compras em locais que não emitem NFC-e.

---

## 1. Módulo Comparador de Supermercados (Atacarejos e Varejo)

### 1.1. Motor Híbrido de Coleta de Preços
* **Alimentação Passiva via NFC-e (Principal):** Cada nota fiscal escaneada registra o CNPJ da loja, a data e o preço real pago no caixa, mantendo a base de preços da cidade atualizada organicamente pelos próprios usuários.
* **Coleta Ativa via Scraping (Complementar):** *Jobs* agendados (cron) coletam ofertas públicas de encartes e catálogos online de redes locais, vinculando os valores ao mesmo código de barras (**EAN**).

### 1.2. Regras de Atacarejo e Frescor dos Dados
* **Varejo vs. Atacado:** Redes como Assaí e Dia a Dia praticam dois preços na gôndola. Como a NFC-e informa a `quantidade` comprada e o `valor_unitario` efetivamente cobrado, o sistema identifica e exibe quando o menor preço exige compra mínima de $N$ unidades.
* **Janela de Frescor (TTL):** Preços registrados há mais de **7 a 14 dias** perdem prioridade no ranking do comparador e exibem um aviso indicando há quantos dias aquele valor foi registrado.

### 1.3. Funcionalidades na Tela da Lista
* **Simulador de Carrinho ("Onde comprar hoje?"):** Antes de sair de casa, o app soma os preços recentes dos itens da lista por estabelecimento e exibe o comparativo direto (ex: *Dia a Dia: R$ 342,50 vs. Assaí: R$ 358,90*).
* **Alerta no Corredor:** Ao marcar um item na lista dentro de um supermercado, o app exibe um selo discreto caso aquele produto esteja significativamente mais barato na rede concorrente.

---

## 2. Fluxos de Contingência (Compras sem Nota Fiscal)

### 2.1. NFC-e Emitida em Contingência Offline
Quando o supermercado fica sem internet no caixa, a nota é impressa com QR Code válido, mas só é transmitida à SEFAZ em até 24 horas.
* **Solução:** Se o portal da SEFAZ informar que a nota ainda não consta na base, o app salva a URL em uma **fila de reprocessamento automático** e tenta extrair os dados em segundo plano algumas horas depois, sem exigir que o usuário escaneie o cupom novamente.

### 2.2. Compras sem Emissão Legal (MEI, Feiras Livres, Açougues)
Para estabelecimentos dispensados de emitir NFC-e (como MEIs vendendo para pessoa física e barracas de feira), o app oferece atalhos de preenchimento rápido:

| Cenário | Solução no App | Esforço |
| :--- | :--- | :--- |
| **Feira / Hortifruti / Açougue** (sem nota e sem EAN) | **Input rápido direto no checklist:** Ao marcar `[x] Banana Prata` na lista dentro da feira, abre um teclado numérico ao lado para digitar apenas o valor pago. Nome e categoria já vêm da lista. | ~2 seg/item |
| **Mercadinho sem NFC-e** (item industrializado) | **Leitor de Código de Barras (EAN):** Apontar a câmera para a embalagem puxa automaticamente o nome e a marca do catálogo global, pedindo apenas a digitação do preço. | ~3 seg/item |
| **Etiqueta de gôndola / Recibo simples** | **OCR local de valor:** Captura rápida apenas do número do preço via câmera no próprio navegador. | ~2 seg |

---

## 3. Isolamento de Confiança e Ajustes no Banco de Dados

### 3.1. Níveis de Confiança dos Preços
Para evitar que um erro de digitação manual polua o comparador público entre supermercados, todo registro recebe uma classificação de `origem`:
* **`nfce_verificada`:** Extraído diretamente do portal da SEFAZ. Alimenta tanto o **histórico pessoal** quanto o **comparador público entre mercados**.
* **`scraping_encarte`:** Extraído de catálogos online oficiais das redes. Alimenta o comparador com selo de oferta de encarte.
* **`manual_usuario`:** Digitado via checklist da lista ou código de barras sem nota. Fica visível **apenas para o próprio usuário** (para acompanhar seus gastos na feira/bairro) e não entra no cálculo comparativo de outros usuários.

### 3.2. Adições à Estrutura de Tabelas
Para suportar essas regras sobre a modelagem original, basta incluir:
* **Tabela `estabelecimentos`:** `cnpj` (PK), `rede` (ex: Assaí, Dia a Dia), `nome_fantasia`, `bairro`, `cidade_uf` — agrupa diferentes filiais da mesma rede sem misturar preços de bairros ou cidades distantes.
* **Na tabela `notas_fiscais`:** Coluna `status_processamento` (`processada`, `pendente_sefaz`) para controlar a fila de notas em contingência offline.
* **Na tabela `historico_precos`:** Colunas `origem` (`nfce_verificada`, `scraping_encarte`, `manual_usuario`) e `quantidade` (para diferenciar preço unitário de varejo e atacado), além de tornar `nota_id` e `cnpj_estabelecimento` opcionais (`nullable`) para compras avulsas na feira.
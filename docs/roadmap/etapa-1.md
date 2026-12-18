# Etapa 1 — Prova de conceito do parser da SEFAZ

Especificação das histórias e critérios de aceite da Etapa 1 do [roadmap](roadmap.md). O status, a branch e o PR de cada história ficam na respectiva Issue da Milestone **Etapa 1 — Prova de conceito do parser da SEFAZ** no GitHub ([convenções de git](../arquitetura/convencoes-de-git.md)).

Todos os critérios abaixo seguem as regras de código do `AGENTS.md` (TypeScript estrito, valores em centavos, datas em `America/Sao_Paulo`, descarte de dados do consumidor) e a [estratégia de testes](../arquitetura/testes.md).

---

## História 1 — Setup AdonisJS 7, Japa, lint e CI
Preparar a base do repositório com AdonisJS 7 em `apps/backend/`, TypeScript (`strict: true`), Japa, `cheerio`, lint/typecheck, contrato `NfceParser` (padrão Adapter por UF) e pipeline de CI no GitHub Actions.

### Critérios de aceite
- **Dado** o repositório clonado localmente, **quando** rodar o comando de instalação e testes (`npm test` / `node ace test`), **então** o Japa executa sem erros (sem depender de banco ou rede) e o typecheck (`tsc --noEmit`) passa em modo estrito (`strict: true`).
- **Dado** qualquer push ou Pull Request para `develop` ou `main`, **quando** o workflow de CI rodar no GitHub Actions, **então** executa lint, typecheck e testes automatizados sem acessar a rede externa.
- **Dado** o contrato `NfceParser`, **quando** um novo estado for adicionado no futuro, **então** basta implementar a interface do adaptador sem alterar o domínio ou o formato de saída.

---

## História 2 — Parser da NFC-e Detalhada do DF (`cheerio` + golden test)
Implementar o adaptador `DfNfceParser` para o HTML da **NFC-e Detalhada** (`DecVisualizador/NfceCompleta`), extraindo emitente, itens, EAN/GTIN, NCM, descontos individuais e totais em centavos.

### Critérios de aceite
- **Dado** o HTML anonimizado `fixtures/nfce/df-detalhada-exemplo.html`, **quando** o parser processá-lo, **então** o JSON extraído coincide exatamente com o arquivo esperado no *golden test* (emitente com `cnpj`, `cnpjRoot`, `name` e `tradeName`, `accessKey` com 44 dígitos, `purchasedAt` em `America/Sao_Paulo`, todos os itens e totais).
- **Dado** um item com `Código EAN Comercial` ou `Tributável` válido, **quando** o parser extrair o item, **então** retorna o código numérico; **quando** o campo vier como `SEM GTIN` ou vazio, **então** retorna `ean: null`.
- **Dado** um item com `Valor do Desconto` preenchido, **quando** o parser extrair o item, **então** `discountCents` é um inteiro em centavos e a soma `(totalCents - discountCents)` dos itens bate com o valor total da nota sem erro de arredondamento.
- **Dado** itens vendidos por `Kg`, `Un`, `PC`, `Pt`, `La`, `Gf` ou `Fr`, **quando** o parser extrair a unidade e a quantidade, **então** preserva a quantidade decimal (ponto ou vírgula) e normaliza a unidade em texto curto maiúsculo (`KG`, `UN`, `PC`, etc.), mantendo o preço unitário por unidade/quilo.
- **Dado** um HTML que contenha CPF, nome ou endereço preenchidos em `#abaDestinatario`, **quando** o parser processá-lo, **então** nenhum desses campos aparece no objeto retornado.

---

## História 3 — Parser da NFC-e Resumida do DF (fallback) e classificação de erros
Suportar a página resumida do DF como fallback e classificar corretamente páginas de erro, contingência e desafio de captcha.

### Critérios de aceite
- **Dado** o HTML anonimizado `fixtures/nfce/df-exemplo.html`, **quando** o parser processá-lo, **então** o JSON extraído coincide com o *golden test* (emitente, chave de acesso, data/hora em `America/Sao_Paulo`, itens com código interno, quantidade, unidade, valores em centavos, desconto total e valor a pagar), descartando `#collapse2` (Consumidor).
- **Dado** um HTML de compra emitida às `23:30` do último dia do mês em horário de Brasília, **quando** o parser extrair `purchasedAt`, **então** o dia e o mês correspondem à data local em `America/Sao_Paulo` (não UTC do dia seguinte).
- **Dado** um HTML da tela de Cloudflare Turnstile (`DecVisualizador/Nfce/Captcha`), **quando** o parser analisá-lo, **então** devolve um erro tipado de `CAPTCHA_REQUIRED` (sem tentar contornar).
- **Dado** um HTML de rejeição por chave inválida (ex.: erro 205), **quando** o parser analisá-lo, **então** devolve erro tipado `INVALID_KEY` (não entra em contingência).
- **Dado** um HTML indicando chave ainda não encontrada na SEFAZ, **quando** o parser analisá-lo, **então** devolve erro tipado `NOT_FOUND_CONTINGENCY` (elegível para a fila `pending_sefaz` da Etapa 2).

---

## História 4 — CLI local de validação em notas reais (`fixtures/nfce-raw/`)
Criar um script CLI local para testar o `DfNfceParser` contra notas reais salvas em `fixtures/nfce-raw/` sem expor dados sensíveis no terminal.

### Critérios de aceite
- **Dado** o caminho de um HTML real em `fixtures/nfce-raw/`, **quando** o Caio rodar o script CLI localmente, **então** a saída imprime **apenas** formato detectado (detalhada/resumida), contagem de itens, taxa de EAN/NCM, distribuição de unidades, conferência matemática em centavos (`soma - descontos == total`) e confirmação de descarte do consumidor.
- **Dado** qualquer nota real passada ao CLI, **quando** o script executar, **então** nunca imprime nome de produto, CNPJ, nome do mercado, chave de acesso, URL do QR Code, CPF, nome ou endereço do consumidor.

---

## História 5 — Bibliotecas auxiliares e padrões do monorepo
Documentar as escolhas restantes da Etapa 1 para destravar o início limpo das Etapas 2 e 3.

### Critérios de aceite
- **Dado** a stack definida no [registro de decisões](../decisoes/registro.md) (AdonisJS 7 + Vite/React SPA com Tuyau), **quando** esta história for concluída, **então** estão documentados em `docs/arquitetura/` a estrutura de pastas do monorepo, os escopos de commit em [convenções de git](../arquitetura/convencoes-de-git.md) e as bibliotecas escolhidas para leitura de QR Code no PWA e persistência em IndexedDB.
- **Dado** qualquer alteração em arquivos `.md`, **quando** rodar `checar-links`, **então** a verificação termina com `Links OK.`.

---

## Retrospectiva
*(Preencher ao fechar a Etapa 1: o que funcionou, o que travou e o que muda no processo.)*

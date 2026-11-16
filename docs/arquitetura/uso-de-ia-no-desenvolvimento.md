# Uso de IA no desenvolvimento

Regras para o uso do Claude Code no desenvolvimento do CestaBaixa, as mesmas do Centavo, adaptadas. O porquê está no [registro de decisões](../decisoes/registro.md).

## Onde o Claude age
- **No PC:** o Caio acompanha a sessão. O Claude nunca faz commit, push nem PR sem perguntar; o padrão é entregar o texto da mensagem de commit.
- **Na nuvem (celular):** o Claude trabalha numa branch `claude/...`, de nome fixo, e pode commitar e dar push nela, com a autoria do Caio. PR só com pedido explícito, aberto como **rascunho**, com o **Caio como assignee** e a label **`claude`**. Só o Caio tira de rascunho, depois de revisar, e faz o merge. Não se pede revisão porque o GitHub não deixa pedir ao autor do PR, que é o usuário do Caio. Na nuvem não há nota real e a requisição sai de IP estrangeiro: nada que dependa da SEFAZ.
- **Escolha de produto é do Caio:** o Claude propõe e pergunta, não decide.
- **PRs pequenos quando o Claude é o agente,** com as mesmas exigências de teste do código do Caio ([testes](testes.md)).

## Co-autoria
- **Com a linha** `Co-Authored-By: Claude <noreply@anthropic.com>` (última linha da mensagem, sem nome de modelo): o Claude escreveu uma parte relevante do diff. **Sem a linha:** o Caio escreveu, e o Claude só revisou, explicou ou redigiu a mensagem. O Caio é sempre o autor.
- **PRs separados:** trabalho relevante do Caio e do Claude vai em PRs diferentes, mesmo na mesma Issue, porque com squash a linha de co-autoria marca o PR inteiro.
- **Squash:** quando o PR tem commits com co-autoria, a última linha da descrição do PR é a linha de co-autoria.
- **Sem rodapé "Generated with Claude Code"** nem outra atribuição: a label `claude` e a co-autoria já cumprem esse papel.
- O passo a passo está na skill `preparar-commit-e-pr`.

## Notas fiscais reais nunca vão para o Claude
O Claude Code é IA na nuvem, e a nota pode trazer CPF, nome e endereço do consumidor. Nada de colar numa conversa, nem no PC: a página da SEFAZ, a **URL do QR Code** ou a **chave de acesso** de uma nota real (com elas, qualquer um abre a nota), o `.env` ou backups. Numa nota real, o parser imprime só os campos encontrados e as contagens; as páginas brutas ficam em `fixtures/nfce-raw/`, e os testes usam as anonimizadas ([testes](testes.md)).

## Sessões
- **Uma sessão por tarefa** (o tamanho de um PR). Tudo o que importa fica no repositório, e a sessão nova recomeça pelo `CLAUDE.md`, pelas notas e pela Issue.
- **Ao parar no meio,** o estado (feito, falta, onde parou, branch) vai num comentário da Issue; no PC, publicado com o OK do Caio.

## Agentes
Subagentes do Claude Code (`.claude/agents/`) ficam para quando houver código para revisar. Candidatos, adaptados do Centavo, quando a Etapa 1 tiver o parser:
- **`revisor-de-regras`:** aponta no diff violações das regras que pedem julgamento (centavos, datas, dado do consumidor gravado, origem do preço). Só leitura, uma vez por PR com código.
- **`testador`:** testes Vitest das funções puras. No código escrito pelo Caio, só lista os casos que faltam e roda a suíte; escreve testes apenas no código do Claude ou num PR próprio de cobertura.

O que dá para checar por máquina vai para lint e CI; o agente é para o que pede julgamento.
- **Rede por baixo:** o `.claude/settings.json` versionado nega a leitura de `.env*` e de `fixtures/nfce-raw/`. É uma rede, não um muro: vale a regra de notas reais acima.

## Skills
Procedimentos que se repetem, em `.claude/skills/`. Só o nome e a descrição ficam no contexto; o conteúdo é carregado quando a skill é usada.

| Skill | O que faz | Quando |
|---|---|---|
| `checar-links` | Script Node que confere links quebrados, wikilinks, links para seção e caminhos entre crases | Depois de mexer em notas; antes de commitar `.md` |
| `preparar-commit-e-pr` | Roteiro de branch, arquivos do commit, mensagem, co-autoria e descrição do PR, no PC e na nuvem | Ao commitar, propor mensagem, dar push ou abrir PR |

Skill nova só quando um procedimento se repetir pela terceira vez.

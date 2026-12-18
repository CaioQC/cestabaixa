# Uso de IA no desenvolvimento

Regras para o uso de agentes de IA no desenvolvimento do CestaBaixa, as mesmas do Centavo, adaptadas. O porquê está no [registro de decisões](../decisoes/registro.md).

## Onde o agente age
- **Agente no PC:** o Caio acompanha a sessão. O agente nunca faz commit, push nem PR sem perguntar; o padrão é entregar o texto da mensagem de commit.
- **Sessão na nuvem (celular):** o agente trabalha numa branch própria da sessão (ex.: `claude/...`) e pode commitar e dar push nela, com a autoria do Caio. PR só com pedido explícito, aberto como **rascunho**, com o **Caio como assignee** e a label da ferramenta (ex.: **`claude`**). Só o Caio tira de rascunho, depois de revisar, e faz o merge. Não se pede revisão porque o GitHub não deixa pedir ao autor do PR, que é o usuário do Caio. Na nuvem não há nota real e a requisição sai de IP estrangeiro: nada que dependa da SEFAZ.
- **Escolha de produto é do Caio:** o agente propõe e pergunta, não decide.
- **PRs pequenos quando a IA é o agente,** com as mesmas exigências de teste do código do Caio ([testes](testes.md)).

## Co-autoria
- **Baseada no modelo:** quando o agente escreveu uma parte relevante do diff, a última linha da mensagem leva `Co-Authored-By: Claude <noreply@anthropic.com>` ou `Co-Authored-By: Gemini <noreply@google.com>`, conforme o modelo usado. **Sem a linha:** o Caio escreveu, e o agente só revisou, explicou ou redigiu a mensagem. O Caio é sempre o autor.
- **PRs separados:** trabalho relevante do Caio e da IA vai em PRs diferentes, mesmo na mesma Issue, porque com squash a linha de co-autoria marca o PR inteiro.
- **Squash:** quando o PR tem commits com co-autoria, a última linha da descrição do PR é a linha de co-autoria.
- **Sem rodapé "Generated with ..."** nem outra atribuição: a co-autoria (e a label na nuvem) já cumprem esse papel.
- O passo a passo está na skill `preparar-commit-e-pr`.

## Notas fiscais reais nunca vão para a IA
Agentes de IA processam o contexto na nuvem, e a nota pode trazer CPF, nome e endereço do consumidor. Nada de colar numa conversa, nem no PC: a página da SEFAZ, a **URL do QR Code** ou a **chave de acesso** de uma nota real (com elas, qualquer um abre a nota), o `.env` ou backups. Numa nota real, o parser imprime só os campos encontrados e as contagens; as páginas brutas ficam em `fixtures/nfce-raw/`, fora do git e bloqueadas para leitura, e os testes usam as anonimizadas ([testes](testes.md)).

## Sessões
- **Uma sessão por tarefa** (o tamanho de um PR). Tudo o que importa fica no repositório, e a sessão nova recomeça pelo `AGENTS.md`, pelas notas e pela Issue.
- **Ao parar no meio,** o estado (feito, falta, onde parou, branch) vai num comentário da Issue; no PC, publicado com o OK do Caio.

## Agentes
Subagentes ficam para quando houver código para revisar. Candidatos, adaptados do Centavo, quando a Etapa 1 tiver o parser:
- **`revisor-de-regras`:** aponta no diff violações das regras que pedem julgamento (centavos, datas, dado do consumidor gravado, origem do preço). Só leitura, uma vez por PR com código.
- **`testador`:** testes no Japa das funções puras. No código escrito pelo Caio, só lista os casos que faltam e roda a suíte; escreve testes apenas no código gerado pela IA ou num PR próprio de cobertura.

O que dá para checar por máquina vai para lint e CI; o agente é para o que pede julgamento.

## Skills
Procedimentos que se repetem, em `.agents/skills/`. Só o nome e a descrição ficam no contexto; o conteúdo é carregado quando a skill é usada.

| Skill | O que faz | Quando |
|---|---|---|
| `checar-links` | Script Node que confere links quebrados, wikilinks, links para seção e caminhos entre crases | Depois de mexer em notas; antes de commitar `.md` |
| `preparar-commit-e-pr` | Roteiro de branch, arquivos do commit, mensagem, co-autoria e descrição do PR, no PC e na nuvem | Ao commitar, propor mensagem, dar push ou abrir PR |

Skill nova só quando um procedimento se repetir pela terceira vez.

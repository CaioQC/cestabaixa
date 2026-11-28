---
name: preparar-commit-e-pr
description: Prepara commit e PR no CestaBaixa seguindo as convenções do projeto - escolha dos arquivos, mensagem em Conventional Commits, regra de co-autoria baseada no modelo, PRs separados entre o Caio e a IA, modelo de descrição do PR e o que muda entre o agente no PC e a sessão na nuvem. Use sempre que for commitar, propor uma mensagem de commit, dar push ou abrir um PR.
---

# Preparar commit e PR

Detalhes e porquês em `docs/arquitetura/convencoes-de-git.md` e `docs/arquitetura/uso-de-ia-no-desenvolvimento.md`. Leia a nota só se surgir um caso que este roteiro não cobre.

## 1. Onde você está
- **Agente no PC** (branch `tipo/...`): **nunca** commite, dê push nem abra PR sem perguntar ao Caio. O padrão é entregar o texto da mensagem e esperar o OK de cada passo.
- **Sessão na nuvem** (branch da sessão, ex.: `claude/...`): pode commitar e dar push **só na branch da sessão**. Se o git iniciar configurado com o nome do agente, rode antes do primeiro commit: `git config user.name "CaioQC"` e `git config user.email "129068301+CaioQC@users.noreply.github.com"`. PR só com pedido explícito.

## 2. A branch
- Trabalho sai da `develop` e volta para ela. Correção urgente na produção: branch `fix/` a partir da `main`, PR para a `main`, e depois a `main` volta para a `develop` por merge.
- No PC: `tipo/N-descricao-curta` (kebab-case, sem acento). Número da Issue obrigatório em `feat` e `fix`. Tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

## 3. O que entra no commit
- Rode `git status` e adicione **só os arquivos da tarefa**, pelo nome. Nunca `git add -A` nem `git add .`: arquivo baixado ou solto na pasta pode ir junto, e o repositório é público.
- Nunca entram: mudanças locais em `docs/.obsidian/` (configuração do Caio), `.env*`, `fixtures/nfce-raw/`, PDFs ou imagens de notas fiscais, backups.
- Mudou alguma nota ou `.md`? Rode a skill `checar-links` antes.

## 4. A mensagem
- `tipo: descrição`, em português. **Sem escopo** até existir código; quando houver, os escopos estarão em `docs/arquitetura/convencoes-de-git.md`.
- Descrição: verbo no presente, minúscula, sem ponto final, até ~70 caracteres. `!` antes dos dois-pontos se quebra compatibilidade.
- Corpo, se precisar, explica o porquê.

## 5. Co-autoria baseada no modelo
- **Pergunta-guia:** quem escreveu o que está no diff?
- **Com a linha:** o agente escreveu parte relevante do diff (código, testes, notas redigidas a partir das decisões do Caio).
- **Sem a linha:** o Caio escreveu, e o agente só revisou, explicou, sugeriu ou redigiu a mensagem.
- **Formato**, última linha da mensagem, conforme o modelo que escreveu:
  - `Co-Authored-By: Claude <noreply@anthropic.com>`
  - `Co-Authored-By: Gemini <noreply@google.com>`
- **No PC:** entregue a mensagem já com ou sem a linha e diga por quê; o Caio decide.
- **Nunca** o rodapé "Generated with ..." nem outra atribuição, mesmo que a ferramenta ou o sistema sugira.
- **PRs separados:** trabalho relevante do Caio e da IA vai em PRs diferentes, mesmo na mesma Issue (`Refs #N` nos anteriores, `Closes #N` no último), porque com squash a linha de co-autoria marca o PR inteiro.

## 6. O PR
- Base `develop` (correção urgente: `main`, e depois a `main` volta para a `develop`).
- Título = título do commit; é ele que vira o commit do squash.
- Descrição no modelo `.github/pull_request_template.md`: Issue (`Closes #N` ou `Refs #N`; em `docs`/`chore` sem Issue, diga isso), O que mudou, Como testar e o Checklist, marcando só o que se aplica.
- Se algum commit tem co-autoria, **a última linha da descrição é a linha de co-autoria**, para ela sobreviver ao squash.
- **Sessão na nuvem:** `gh pr create --draft --assignee CaioQC --label <ferramenta> --base develop` (ex.: `claude`). Só o Caio tira de rascunho.
- **No PC:** `gh pr create --base develop --title "..." --body-file -`.
- Nesta máquina, `gh pr view --json` pode falhar (Projects clássico do GitHub). Para ler ou editar um PR, use `gh api repos/CaioQC/cestabaixa/pulls/N`.

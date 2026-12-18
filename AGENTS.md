# CestaBaixa

App gratuito de **lista de compras offline + leitura da NFC-e pelo QR Code**, que cruza os preços pagos com os meses anteriores ("inflação pessoal"). Projeto pessoal e de portfólio, em repositório **público** (`CaioQC/cestabaixa`). **Estado atual: planejamento; nenhum código ainda.**

Toda a especificação está no vault do Obsidian em `docs/`. Comece por [docs/inicio.md](docs/inicio.md), que é o índice. O que ainda não foi decidido está em [docs/produto/questoes-em-aberto.md](docs/produto/questoes-em-aberto.md): **não trate como decidido o que está lá.**

## Sobre o dono do projeto
- Caio, dev **back-end**. Conversa em **português**. Código em inglês; textos para o usuário e documentação em português.
- **Stack: TypeScript no front e no back** — API em **AdonisJS 7** e PWA em **Vite + React** (SPA em monorepo com **Tuyau**), banco **PostgreSQL (Neon)** e deploy no **Google Cloud Run** (decisão de 2026-11-30). O Caio está se aprofundando nesse ecossistema; priorize explicações e padrões idiomáticos de TypeScript, AdonisJS 7 e React/PWA, sem ficar puxando paralelos com Java/Spring.
- As regras e convenções seguem as do **Centavo** (`Projetos/centavo`), adaptadas. Na dúvida sobre um processo que este repositório não cobre, consulte como o Centavo faz e pergunte antes de aplicar.

## Onde está cada assunto
| Para… | Leia |
|---|---|
| Produto, público e diferenciais | `docs/produto/visao.md` |
| Termos (NFC-e, chave de acesso, CNPJ raiz…) | `docs/produto/glossario.md` |
| O que falta decidir | `docs/produto/questoes-em-aberto.md` |
| **Por que** algo foi decidido | `docs/decisoes/registro.md`: não leia o arquivo inteiro; busque o assunto e leia só a entrada (`### data: título`) |
| Leitura da nota fiscal, vínculo de produtos, compras sem nota | `docs/fluxos/` |
| PWA, hospedagem e banco | `docs/arquitetura/` |
| Testes | `docs/arquitetura/testes.md` |
| Branches, commits, PRs, releases e Issues | `docs/arquitetura/convencoes-de-git.md` |
| Uso de IA no desenvolvimento (agente no PC e sessão na nuvem, co-autoria, sessões, skills) | `docs/arquitetura/uso-de-ia-no-desenvolvimento.md` |
| Tabelas | `docs/dominio/modelo-de-dados.md` |
| Próximos passos | `docs/roadmap/roadmap.md` (etapas), `docs/roadmap/etapa-N.md` (histórias e critérios de aceite) e as Issues do GitHub (status das tarefas, uma Milestone por etapa) |
| O plano original, como foi escrito | `docs/historico/` (só consulta; as notas valem mais) |

Leia só as notas do assunto da tarefa.

## Regras de trabalho
- **Agente no PC (Git):** nunca fazer commit, push nem abrir PR sem perguntar antes. O padrão é deixar as alterações sem commitar e entregar o texto da mensagem de commit.
- **Branches:** `develop` (padrão) → `main`, sempre por PR. O trabalho sai da `develop` e volta para ela com squash; a release é um PR `develop` → `main` com merge comum e tag. Correção urgente sai da `main`, e logo depois a `main` volta para a `develop` por merge (nunca reset nem squash). Detalhes em `docs/arquitetura/convencoes-de-git.md`.
- **Sessão na nuvem (Git):** pode commitar e dar push só na branch da sessão. PR só com pedido explícito, como rascunho; o roteiro está na skill `preparar-commit-e-pr`.
- **Autoria na nuvem:** se a sessão começar com o git configurado com o nome do agente, antes do primeiro commit rode `git config user.name "CaioQC"` e `git config user.email "129068301+CaioQC@users.noreply.github.com"` (e-mail *noreply* do GitHub, ligado à conta do Caio), para que o commit saia com a autoria do Caio.
- Commits e títulos de PR em Conventional Commits, sem escopo até existir código (`docs: ...`); branches `tipo/N-descricao` (número da Issue obrigatório em `feat` e `fix`).
- **Commit e PR: use a skill `preparar-commit-e-pr`.** Em resumo: arquivos adicionados pelo nome, nunca `git add -A`; co-autoria baseada no modelo (`Co-Authored-By: Claude <noreply@anthropic.com>` ou `Co-Authored-By: Gemini <noreply@google.com>`) só quando o agente escreveu parte relevante do diff; nunca o rodapé "Generated with ..." nem outra atribuição; trabalho do Caio e da IA em PRs separados, porque com squash a co-autoria marca o PR inteiro.
- **Links das notas:** depois de mexer em `.md`, rode a skill `checar-links`.
- **Notas fiscais reais nunca vêm para a conversa:** nem a página da SEFAZ, nem a URL do QR Code, nem a chave de acesso (abrem a nota, que pode ter CPF, nome e endereço). As brutas ficam em `fixtures/nfce-raw/`, fora do git e bloqueadas para leitura; numa nota real, o parser imprime só campos e contagens. Para testes, fixtures anonimizadas em `fixtures/nfce/`.
- **Depuração:** depois de 3 tentativas sem resolver o mesmo erro, pare, liste as hipóteses e pergunte ao Caio antes de continuar. Não conserte com base numa suposição que não foi verificada.
- **Saída de comando:** nunca traga log, saída de teste ou diff inteiros para a conversa; use `tail`, `grep` ou um intervalo e mostre só o comando que falhou e o trecho relevante do erro.
- **Uma sessão por tarefa.** Ao parar no meio, deixe na Issue o que foi feito, o que falta, onde parou e a branch (no PC, mostre o texto e publique só com o OK do Caio).
- **Processo congelado até o fim da Etapa 1:** nenhuma regra, agente ou skill nova, a não ser que algo quebre na prática. O processo é revisto na retrospectiva de cada etapa (`docs/roadmap/roadmap.md`). Subagentes só quando houver código (candidatos em `docs/arquitetura/uso-de-ia-no-desenvolvimento.md`).
- Não decida sozinho o que é escolha de produto: pergunte. Ao propor algo que contradiz o registro de decisões, diga qual entrada e por quê.

## Regras do vault (`docs/`)
- **Links Markdown relativos** (`[texto](../pasta/nota.md)`), nunca wikilinks. Link para a nota inteira, não para seções.
- Nomes de arquivo em kebab-case, sem acento nem espaço. Ao mover ou renomear uma nota, atualize os links para ela.
- Uma ideia por nota; não duplique conteúdo, linke.
- **Decisão de produto ou de arquitetura** entra no topo de `docs/decisoes/registro.md` (até 5 linhas) e é aplicada na nota afetada; ao decidir, tire o item de `questoes-em-aberto.md`. Mudança de processo ou de ferramenta fica só na mensagem do commit.
- Tarefa nova vira Issue do GitHub (não use outra ferramenta de tarefas). Diagramas em Mermaid dentro das notas, nunca imagem exportada.
- O repositório é **público**: nunca ponha nota fiscal real, CPF ou dado de consumidor nele.

## Regras de código (quando houver código)
1. **Strict TypeScript:** todo o código fortemente tipado. Evite `any`.
2. **Valores monetários:** inteiros em centavos; converta o texto da SEFAZ só na borda, no parser.
3. **Datas:** dia e mês sempre em `America/Sao_Paulo`.
4. **Dado do consumidor nunca é gravado:** CPF, nome e endereço da nota são descartados na extração.
5. **Origem do preço:** preço `manual` só é visto por quem o digitou e nunca entra em comparação com dados de outros usuários.
6. **Teste de regressão:** todo bug corrigido vem com um teste no mesmo PR, escrito antes da correção e visto falhando sem ela. Ver `docs/arquitetura/testes.md`.

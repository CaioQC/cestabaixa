# Convenções de branch, commit e PR

Mesmas convenções do Centavo, sem a homologação nem o ensaio de release. O porquê está no [registro de decisões](../decisoes/registro.md). O passo a passo de cada commit está na skill `preparar-commit-e-pr`.

## Tarefas (híbrido: vault e Issues)
Cada lugar responde a uma pergunta, e nada é duplicado.
- **`roadmap/etapa-N.md` responde "o que precisa fazer":** as histórias e os critérios de aceite da etapa (Dado / Quando / Então), escritos quando ela começa. É a especificação, versionada junto com os testes ([testes](testes.md)). **Sem checkbox de status.**
- **Issues do GitHub respondem "em que pé está":** status, branch, PR e discussão. O PR fecha a Issue com `Closes #N`; quando uma Issue tem mais de um PR, os anteriores usam `Refs #N` e o último, `Closes #N`. A Issue de uma história **aponta para ela** no `etapa-N.md` e **nunca copia os critérios**.
- **Milestone = etapa do [roadmap](../roadmap/roadmap.md):** cada Issue entra na Milestone da etapa, que mostra o progresso sozinha.
- **Só como Issue:** bugs, ideias soltas e dívida técnica.
- **No vault continuam:** o roadmap, com o status de cada etapa, e as [questões em aberto](../produto/questoes-em-aberto.md) (decisões, não tarefas).

## Branches
| Branch | Papel |
|---|---|
| `main` | Produção: a versão publicada. Só recebe PR. |
| `develop` | Integração e **branch padrão** do GitHub. As sessões do Claude Code na nuvem partem dela. Só recebe PR. |
| branches de trabalho | Criadas a partir da `develop`, uma por entrega. Nas sessões na nuvem, é a branch da sessão. |

- **Trabalho:** branch a partir da `develop` → PR para a `develop`, com **squash** (um commit limpo por entrega).
- **Release:** etapa pronta → PR `develop` → `main`, com **merge comum, sem squash** → tag no commit da `main`. Com squash aqui, as branches divergem e o PR seguinte traz commits antigos ou conflito.
- **Correção urgente na produção:** branch `fix/` a partir da `main` → PR para a `main` → tag de correção → **logo em seguida**, PR `main` → `develop` com merge comum (nunca reset da `develop`, que apagaria o trabalho em andamento). Bug achado no desenvolvimento é corrigido na `develop`.
- **Formato:** `tipo/N-descricao-curta`, em kebab-case, sem acento. Número da Issue obrigatório em `feat` e `fix`, opcional nos outros (ex.: `feat/3-parser-sefaz-df`, `docs/ajusta-roadmap`).
- **Tipos:**

| Tipo | Uso |
|---|---|
| `feat/` | funcionalidade nova |
| `fix/` | correção de bug |
| `docs/` | só documentação |
| `refactor/` | mudança de código que não altera comportamento |
| `test/` | só testes |
| `chore/` | manutenção: dependências, configuração |
| `ci/` | pipeline da CI |

- **Branches `claude/...`:** só existem nas sessões do Claude Code na nuvem, que recebem esse nome fixo e não seguem o formato ([uso de IA no desenvolvimento](uso-de-ia-no-desenvolvimento.md)).

## Commits e títulos de PR
- **Formato** ([Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/)): `tipo: descrição`, em português. **Sem escopo** até existir código; o escopo entra quando a estrutura de pastas existir, e esta nota passa a listá-los.
- **Descrição:** verbo no presente, minúscula, sem ponto final, até ~70 caracteres. Ex.: `feat: adiciona leitura do QR Code da NFC-e`, `docs: descreve a fila de contingência`.
- **`!` marca mudança que quebra compatibilidade:** `feat!: ...`.
- **Corpo**, quando precisar, explica o porquê; o diff já mostra o quê.
- **O título do PR é o que mais importa:** com squash na `develop`, ele vira o commit e a linha das notas da release.

## PRs de release e de volta
| PR | Título |
|---|---|
| `develop` → `main` | `chore(release): v0.2.0` |
| `main` → `develop` | `chore(release): main de volta para a develop (v0.2.1)` |

## Releases
- **Onde:** tag e release do GitHub no commit da `main`, depois de cada release e de cada correção. Notas geradas pelo GitHub, sem `CHANGELOG.md`.
- **Numeração (SemVer):** `0.x.y` até o MVP ficar pronto (Etapa 5 do roadmap) e `1.0.0` nele. Release sobe o número do meio; correção, o último.
- **A produção roda a tag,** não a ponta da `main`. Como a publicação acontece (Cloudflare ou Vercel) e se migrations pedem ensaio antes fica para quando houver produção ([hospedagem](hospedagem-e-banco.md)).

## Descrição do PR
O modelo em `.github/pull_request_template.md` é preenchido sozinho ao abrir o PR: Issue (`Closes #N` ou `Refs #N`), o que mudou, como testar e um checklist com as regras do projeto.

## Configurações do GitHub
- **Squash:** a mensagem do commit é o título e a descrição do PR, não a lista de commits da branch.
- **Branch apagada automaticamente** depois do merge.
- **Push protection** de segredos ligado.

## Contribuições do Claude
Branches `claude/...`, PRs em rascunho com a label `claude`, co-autoria e PRs separados: ver [uso de IA no desenvolvimento](uso-de-ia-no-desenvolvimento.md).

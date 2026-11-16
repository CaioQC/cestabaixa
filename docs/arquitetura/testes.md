# Estratégia de testes

Stack enxuta, concentrada no que é arriscado no CestaBaixa: a leitura da nota, os valores e as datas. Modelo do Centavo. O porquê está no [registro de decisões](../decisoes/registro.md).

- **Vitest** (proposta para a Etapa 1, junto com o TypeScript) para as funções puras: parser da página da SEFAZ, conversão para centavos, [cruzamento de produtos](../fluxos/cruzamento-de-produtos.md) e comparação de preços. Data e hora congeladas com o relógio falso (`vi.setSystemTime`), para os testes de mês não dependerem do dia em que rodam.
- **Teste "golden" do parser:** uma página da SEFAZ **anonimizada** (`fixtures/nfce/`) entra, e o JSON extraído é comparado com o esperado, guardado em arquivo. Cada estado e cada formato novo de página ganha uma fixture. A página bruta fica em `fixtures/nfce-raw/`, fora do git ([uso de IA](uso-de-ia-no-desenvolvimento.md)).
- **Sem rede nos testes:** a SEFAZ é substituída pelas fixtures; nenhum teste depende do portal estar no ar.
- **Front (PWA):** sem teste automatizado no começo; a regra que importa mora nas funções puras, e a tela é testada à mão.
- **CI:** lint, typecheck e testes em todo push, quando houver código. **CI verde é obrigatória** para o merge na `develop` e na `main`.
- **Segredos:** *push protection* de segredos do GitHub ligado no repositório.

## Cenários obrigatórios
- item vendido por `KG` compara preço por quilo, não o total;
- nota com desconto (no item ou no total) chega ao valor realmente pago;
- valores da página viram centavos sem erro de arredondamento;
- "chave não encontrada" põe a nota na fila de contingência; chave inválida (ex.: erro 205) não ([captura da nota](../fluxos/captura-da-nota.md));
- a mesma nota importada duas vezes não duplica nada (`access_key`);
- CPF, nome e endereço do consumidor nunca chegam ao banco;
- compra às 23h30 do último dia do mês cai no mês certo (`America/Sao_Paulo`);
- preço `manual` nunca entra em comparação com dados de outros usuários ([compras sem nota](../fluxos/compras-sem-nota.md)).

## Teste por funcionalidade
- Cada etapa tem um `roadmap/etapa-N.md` com as histórias e os **critérios de aceite** (Dado / Quando / Então); a Issue aponta para eles, sem copiá-los ([convenções de git](convencoes-de-git.md)).
- Cada critério vira pelo menos um teste automatizado, e a etapa só termina com todos passando.

## Teste de regressão
Todo bug corrigido ganha um teste que impede que ele volte.
1. **O teste vem antes da correção e precisa falhar sem ela.** Isso prova que ele pega o bug.
2. **Teste e correção no mesmo PR** (`fix/`).
3. **Na camada mais baixa que reproduz o bug:** de preferência uma função pura no Vitest.
4. **O teste cita a Issue,** por exemplo `it('lê item com desconto no total (#12)')`.
5. **Bug causado por uma nota real:** a página anonimizada entra nas fixtures do teste golden.
6. **Exceção:** se o bug não puder ser testado automaticamente (ex.: só visual), o PR explica por quê.

## Considerar depois
Voltam quando um tipo de bug se repetir: testes de tela (React Testing Library, Playwright), testes de propriedade (`fast-check`) na conversão de valores, e contrato periódico contra o portal da SEFAZ para perceber mudança de layout.

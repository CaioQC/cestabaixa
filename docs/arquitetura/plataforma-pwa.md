# Plataforma: PWA, e Android depois

**Escolha do plano:** PWA (Progressive Web App) em **Vite + React** como **SPA separada** (em monorepo com a API **AdonisJS 7** e cliente tipado **Tuyau**), atendendo Android e iOS ([decisão de 2026-11-30](../decisoes/registro.md)). Depois, um app Android empacotado a partir do mesmo build estático, para testes por APK e para a Play Store.

## Por quê (e por que SPA em vez de Inertia)
- Um código só para Android e iOS.
- **SPA pura vs. Inertia acoplado:** o módulo `@adonisjs/inertia` depende de resposta do servidor a cada troca de rota, o que quebraria a navegação sem sinal no mercado e impediria empacotar um bundle autônomo no Capacitor. Com SPA em `Vite + React` + `Tuyau`, mantém-se tipagem fim-a-fim com os Controllers/VineJS do AdonisJS 7 sem abrir mão do offline-first.
- No iPhone, instala pelo Safari (*Compartilhar > Adicionar à Tela de Início*), sem a taxa anual de US$ 99 da Apple e sem certificado que expira.
- Abre em tela cheia, acessa a câmera para ler o QR Code e atualiza na hora.

## Offline e dados no aparelho
O PWA guarda os dados no aparelho e funciona sem internet nos dois sistemas: **Service Worker** para o app abrir offline e **IndexedDB** para a lista. O que precisa de internet é **ler a nota**: o navegador provavelmente não consegue buscar a página da SEFAZ direto (CORS), então no PWA a leitura passa pelo servidor ([captura da nota](../fluxos/captura-da-nota.md)).

**No iPhone, o risco é o sistema apagar os dados.** Contornos:
1. **Instalar na tela de início logo no começo.** O Safari apaga os dados de *sites* depois de 7 dias sem uso; o app instalado tem armazenamento próprio e fica fora dessa regra. **Verificar:** os dados usados no Safari antes de instalar não passam para o app instalado.
2. **Pedir armazenamento persistente** (`navigator.storage.persist()`), que reduz a chance de o sistema apagar quando falta espaço. **Verificar** a partir de qual versão do Safari funciona.
3. **Sincronizar com o servidor quando houver sinal:** a nuvem é a cópia de segurança, inclusive contra celular perdido.
4. **Exportar e importar um arquivo** de backup, para quem não quiser conta.
5. **Último recurso:** app nativo na App Store (Capacitor, abaixo), com a taxa da Apple.

Se os dados ficam só no aparelho, com sincronização opcional, é uma escolha ainda aberta, ligada ao login e ao compartilhamento com a família ([questões em aberto](../produto/questoes-em-aberto.md)).

## Cuidados no iOS
- Mostrar instrução visual quando o link for aberto fora do Safari (ex.: navegador interno do WhatsApp) e pedir a instalação na tela de início.
- Domínio com **HTTPS** obrigatório (a Apple exige para liberar a câmera). O subdomínio grátis da Cloudflare já tem HTTPS.

## App Android (depois do PWA)
Para divulgar e testar as primeiras versões por APK e depois publicar na Play Store, sem reescrever o app:

| Caminho | Esforço | O que ganha | Limite |
|---|---|---|---|
| **TWA** (Trusted Web Activity, via Bubblewrap ou PWABuilder) | Horas | APK para testes e AAB para a loja; o PWA roda no Chrome do aparelho | Continua sendo o site: a leitura da nota segue pelo servidor. Exige domínio próprio com `assetlinks.json` (o subdomínio grátis da Cloudflare provavelmente não serve) |
| **Capacitor** (recomendado) | Dias | O mesmo código num WebView, com plugins nativos: **HTTP nativo sem CORS**, SQLite no aparelho, leitor de código de barras nativo; serve também para o iPhone, se um dia valer pagar a Apple | Mais um projeto para manter (Android Studio, versões do plugin) |
| Reescrever em React Native/Expo | Semanas | Tudo nativo | Só se o app crescer muito |

**Por que o Capacitor:** com o HTTP nativo, o celular busca a página da SEFAZ direto. Isso resolve três problemas do plano de uma vez: o CORS, o bloqueio de IP estrangeiro (a requisição sai do IP do usuário) e o limite de CPU do servidor grátis ([hospedagem](hospedagem-e-banco.md)). Ainda não decidido: a escolha é feita quando o Android entrar no roadmap.

### O que fazer desde já no PWA
Para a adaptação sair barata:
- **Dados atrás de uma interface:** IndexedDB no PWA, SQLite no app nativo, sem mexer nas telas.
- **Busca da nota atrás de uma interface:** no PWA chama o servidor; no app nativo busca direto na SEFAZ.
- Nada de recurso que só exista no navegador sem um plano B.

### Play Store (conferir as regras antes, porque mudam)
- Taxa única de US$ 25 para a conta de desenvolvedor.
- Política de privacidade publicada e o formulário de "Segurança dos dados".
- Conta pessoal nova precisa de um **teste fechado com uns 12 testadores por 14 dias** antes de publicar; o grupo de ~20 pessoas da Etapa 5 do [roadmap](../roadmap/roadmap.md) serve para isso.
- APK distribuído direto, fora da loja, não tem essas exigências.

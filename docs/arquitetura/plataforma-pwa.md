# Plataforma: PWA

**Escolha do plano:** PWA (Progressive Web App).

## Por quê
- Um código só para Android e iOS.
- No iPhone, instala pelo Safari (*Compartilhar > Adicionar à Tela de Início*), sem a taxa anual de US$ 99 da Apple e sem certificado que expira.
- Abre em tela cheia, acessa a câmera para ler o QR Code e atualiza na hora.

## Cuidados no iOS
- Mostrar instrução visual quando o link for aberto fora do Safari (ex.: navegador interno do WhatsApp).
- Domínio com **HTTPS** obrigatório (a Apple exige para liberar a câmera).
- **Service Worker + IndexedDB** para o checklist funcionar offline no mercado, sincronizando com a nuvem quando houver sinal.

## Riscos a verificar
- O Safari pode apagar dados de sites não instalados depois de um tempo sem uso; o checklist offline não pode ser a única cópia. Detalhe em [questões em aberto](../produto/questoes-em-aberto.md).

Hospedagem e banco: [hospedagem e banco](hospedagem-e-banco.md).

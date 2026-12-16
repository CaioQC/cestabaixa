# Questões em aberto

O que ainda não foi decidido ou verificado. Ao decidir, registre em [decisões](../decisoes/registro.md), aplique na nota afetada e tire o item daqui. Itens marcados **(verificar)** são suspeitas da revisão do plano, não fatos confirmados.

## Bloqueiam a Etapa 1
*(Nenhum bloqueador em aberto — validação da SEFAZ-DF concluída em 2026-12-15; ver [decisões](../decisoes/registro.md) e [captura da nota](../fluxos/captura-da-nota.md).)*

## Antes da Etapa 2
1. **Login.** Como o usuário entra (e-mail com link mágico, Google, sessão/token no AdonisJS 7, só um código de família?). Afeta o modelo de dados e a LGPD.
2. **Vínculos de produto:** a confirmação "é o mesmo produto?" vale só para quem confirmou ou para todos? Para todos melhora o catálogo, mas um usuário pode errar e estragar o histórico dos outros. (Preço digitado à mão já ficou decidido: só o próprio usuário vê; ver [compras sem nota](../fluxos/compras-sem-nota.md).)

## Antes da Etapa 3
3. **Compartilhamento com a família.** O plano cita como diferencial, mas ainda falta fechar o modelo (rascunho em [modelo de dados](../dominio/modelo-de-dados.md)): lista compartilhada por link ou grupo "família" (`workspace`), se notas e histórico também são compartilhados e o que acontece com as notas antigas quando alguém que já usava o app sozinho entra numa família existente (já decidido que `access_key` será única por família).
4. **Offline: dados só no aparelho ou sincronizados?** Os contornos para o iPhone apagar dados estão na [plataforma](../arquitetura/plataforma-pwa.md) (instalar na tela de início, armazenamento persistente, sincronização, backup em arquivo). Falta decidir se a sincronização é obrigatória ou opcional, e como tratar conflito quando duas pessoas da família editam a mesma lista offline.
5. **Plano B (sem QR Code).** OCR local ou modelo multimodal na nuvem? Mandar foto da nota para um serviço externo é enviar dado do usuário para terceiros: precisa constar na política de privacidade. Pode ficar fora do MVP.

## Antes da Etapa 4
6. **Código interno entre filiais (verificar):** filiais da mesma rede (mesma raiz de CNPJ) usam o mesmo código para o mesmo produto? Se sim, o [comparador](comparador-de-mercados.md) compara filiais sem vínculo manual. Dá para conferir com duas notas reais de filiais diferentes.

## Produto e negócio
7. **LGPD:** a nota pode trazer CPF ("CPF na nota") e o histórico de compras revela hábitos. Política de privacidade e exclusão de conta.

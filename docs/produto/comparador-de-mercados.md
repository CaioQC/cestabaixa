# Comparador de mercados

Comparar o preço do mesmo produto em mercados diferentes (ex.: Assaí vs. Dia a Dia). O obstáculo é saber que é o mesmo produto: sem EAN na NFC-e do DF ([captura da nota](../fluxos/captura-da-nota.md)), isso depende do [cruzamento](../fluxos/cruzamento-de-produtos.md).

## Comparador pessoal (MVP, Etapa 4)
Usa só as notas do próprio usuário, nos itens vinculados entre mercados (regra 3 do cruzamento).
- **"Onde comprar hoje?":** antes de sair, soma os preços recentes dos itens da lista em cada mercado onde o usuário já comprou (ex.: *Dia a Dia: R$ 342,50 vs. Assaí: R$ 358,90*). Item sem preço num mercado aparece como faltando, sem entrar na soma.
- **Alerta no corredor:** ao marcar um item dentro de um mercado, um selo discreto se o mesmo produto saiu bem mais barato em outro mercado nas suas compras.
- **Oportunidade de compra:** exibe o menor preço pago nos últimos 90 dias e sinaliza quando o valor atual está abaixo da sua média recente (calculado direto em SQL/TS, sem serviço preditivo externo).
- **Janela de frescor:** preço com mais de 7 a 14 dias perde prioridade e mostra há quantos dias foi registrado.

## Rede do mercado
Os 8 primeiros dígitos do CNPJ (a raiz) identificam a empresa; as filiais mudam só o final. Assim a rede sai do próprio CNPJ, e a comparação pode agrupar filiais sem misturar bairros ou cidades (`neighborhood`, `city_uf` no [modelo de dados](../dominio/modelo-de-dados.md)). **Verificar:** se o código interno do item é o mesmo entre filiais da mesma rede; se for, a comparação entre filiais funciona sem vínculo nenhum.

## Depois do MVP
- **Base de preços da cidade:** usar as notas (`nfce`, nunca `manual`) de todos os usuários. Depende de muitos usuários, dos vínculos valerem para todos ([questões em aberto](questoes-em-aberto.md)) e de LGPD (agregar e não expor onde nem quando cada pessoa comprou).
- **Atacarejo:** a nota mostra a quantidade e o valor unitário cobrado, mas não a quantidade mínima do preço de atacado; uma nota só não basta. **Verificar** como o atacarejo registra na nota: preço de atacado direto ou preço de varejo com desconto.
- **Compra dividida (opcional):** sugerir dividir a lista entre dois mercados próximos quando a economia superar um limiar configurado pelo usuário.

## Fora do plano deste repositório
- **Scraping de encartes e catálogos das redes:** a Vercel proíbe *scrapers*; no Cloudflare grátis esbarra nos 10 ms de CPU e nos 5 *Cron Triggers* ([hospedagem](../arquitetura/hospedagem-e-banco.md)); os sites têm termos de uso próprios e cada rede muda de layout. Por isso, a coleta agendada de catálogos e a análise estatística/preditiva ficam num projeto separado (`comparador-de-precos`), que pode se integrar por API no futuro ([roadmap](../roadmap/roadmap.md)).

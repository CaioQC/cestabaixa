# Modelo de dados

**Rascunho.** As tabelas da Etapa 2 do plano, em inglês (convenção de código). Os campos são o mínimo que os [fluxos](../fluxos/captura-da-nota.md) pedem; o modelo fecha depois da prova de conceito do parser, quando se souber o que a SEFAZ realmente devolve.

```mermaid
erDiagram
  users ||--o{ receipts : "registra"
  users ||--o{ receipts : "pagou"
  stores ||--o{ receipts : "emite"
  receipts ||--|{ receipt_items : "contém"
  products ||--o{ receipt_items : "vinculado a"
  users ||--o{ product_links : "confirma"
  products ||--o{ product_links : "alvo"

  users { bigint id }
  stores { bigint id  string cnpj  string cnpj_root  string name  string trade_name  string neighborhood  string city_uf }
  products { bigint id  string ean  string ncm  string name  string unit }
  receipts { bigint id  bigint user_id  bigint paid_by_user_id  bigint store_id  string source  string status  string access_key  timestamp purchased_at  int total_cents }
  receipt_items { bigint id  bigint receipt_id  bigint product_id  string store_code  string raw_name  decimal quantity  string unit  int unit_price_cents  int discount_cents  int total_cents }
  product_links { bigint id  bigint user_id  bigint store_id  string store_code  string raw_name  bigint product_id }
```

| Plano (pt) | Tabela | Observação |
|---|---|---|
| `usuarios` | `users` | Autenticação ainda em aberto. |
| `mercados` | `stores` | Identificados pelo CNPJ (único). `cnpj_root` são os 8 primeiros dígitos: agrupa as filiais da mesma rede. `trade_name` (nome fantasia, opcional) vem na NFC-e Detalhada. `neighborhood` e `city_uf` evitam misturar preços de bairros ou cidades distantes ([comparador](../produto/comparador-de-mercados.md)). |
| `produtos_globais` | `products` | Catálogo compartilhado; `ean` único quando existir e `ncm` (opcional, 8 dígitos) vindo da NFC-e Detalhada. |
| `notas_fiscais` | `receipts` | `access_key` (chave de acesso de 44 dígitos) única por família/workspace (`(workspace_id, access_key)`, ou por usuário até a família entrar na Etapa 3): impede duplicar a nota na mesma casa sem bloquear famílias diferentes. `user_id` é quem leu o QR Code; `paid_by_user_id` ("pago por") é quem pagou, por padrão o mesmo usuário e editável. É o que a [integração com o Centavo](../roadmap/roadmap.md) usa para puxar só as notas de quem pagou. `source`: `nfce` ou `manual` ([compras sem nota](../fluxos/compras-sem-nota.md)); na `manual`, `access_key` e `store_id` são nulos. `status`: `processed` ou `pending_sefaz` (nota em contingência ou falha temporária da SEFAZ na fila; ver [captura da nota](../fluxos/captura-da-nota.md)). |
| `itens_nota` | `receipt_items` | `raw_name` é o texto como veio da nota; `discount_cents` guarda o desconto individual do item (presente na NFC-e Detalhada, zero quando ausente). |
| (novo) | `product_links` | Vínculos memorizados do [cruzamento](../fluxos/cruzamento-de-produtos.md) (regras 2 e 3). |

**Valores em centavos** (inteiros), como no Centavo, para não ter erro de arredondamento.

## Rascunho em aberto: lista, família e campos extras
Ainda **não decidido** ([questões em aberto](../produto/questoes-em-aberto.md)); serve de ponto de partida para a modelagem de compartilhamento e lista:
- `workspaces` (ou `families`): `id`, `name`, `invite_code`, `created_at`
- `workspace_members`: `workspace_id`, `user_id`, `role`
- `shopping_lists`: `id`, `workspace_id`, `name`, `status`, `target_store_id`, `updated_at`
- `shopping_list_items`: `id`, `list_id`, `product_id`, `custom_name`, `quantity`, `unit`, `is_checked`, `checked_price_cents`, `updated_at`
- **Campos candidatos nas tabelas acima:** `discount_cents` em `receipts`; `lat` e `lng` em `stores` (para filtro por raio no comparador); `brand`, `base_unit` (`kg`, `l`, `un`) e `measure_value` em `products` (para impedir vínculo entre tamanhos diferentes e comparar preço por quilo/litro).

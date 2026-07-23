# Modelo de Dados

A API possui duas entidades: pedidos (`orders`) e seus itens (`items`), ligadas por um relacionamento de 1 para N (1:N).

## Tabela: `orders`

| Coluna | Tipo (SQLAlchemy) | Tipo (PostgreSQL) | Restrições |
| :--- | :--- | :--- | :--- |
| `id` | `String` | `VARCHAR` | Primary Key, UUID gerado automaticamente |
| `customer` | `String` | `VARCHAR` | `NOT NULL` |
| `status` | `String` | `VARCHAR` | Default: `'open'` |
| `created_at` | `DateTime(timezone=True)` | `TIMESTAMPTZ` | Default: UTC now |

## Tabela: `items`

| Coluna | Tipo (SQLAlchemy) | Tipo (PostgreSQL) | Restrições |
| :--- | :--- | :--- | :--- |
| `id` | `String` | `VARCHAR` | Primary Key, UUID gerado automaticamente |
| `order_id` | `String` | `VARCHAR` | Foreign Key (`orders.id`), `NOT NULL` |
| `sku` | `String` | `VARCHAR` | `NOT NULL` |
| `description` | `String` | `VARCHAR` | `NOT NULL` |
| `quantity` | `Integer` | `INTEGER` | `NOT NULL` |

# Relacionamento

Um pedido tem vários itens (1:N). A chave estrangeira `order_id` fica na tabela `items`.

O relacionamento está declarado com `CASCADE` (`cascade="all, delete-orphan"`), o que significa que se um pedido for excluído da tabela `orders`, todos os itens associados a ele na tabela `items` serão removidos automaticamente (exclusão em cascata).
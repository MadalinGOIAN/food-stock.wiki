## Table `roles`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary Identity |
| `name` | `varchar` |  Unique |

## Table `users`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `name` | `varchar` |  |
| `created_at` | `timestamptz` |  |
| `is_active` | `bool` |  |

## Table `households`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `name` | `varchar` |  |
| `address` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `users_households`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `user_id` | `uuid` | Primary |
| `household_id` | `uuid` | Primary |
| `role_id` | `int4` |  |
| `joined_at` | `timestamptz` |  |

## Table `product_types`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary Identity |
| `name` | `varchar` |  Unique |

## Table `products`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `int4` | Primary Identity |
| `name` | `varchar` |  Unique |
| `type_id` | `int4` |  |

## Table `products_households`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `product_id` | `int4` | Primary |
| `household_id` | `uuid` | Primary |
| `location` | `locations` |  |
| `needs_refill` | `bool` |  |
| `refilled_at` | `timestamptz` |  |

## Table `invites`

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `email` | `text` |  |
| `household_id` | `uuid` |  |
| `invited_by` | `uuid` |  |
| `token_hash` | `bpchar` |  Unique |
| `created_at` | `timestamptz` |  |
| `expires_at` | `timestamptz` |  |
| `accepted_at` | `timestamptz` |  Nullable |


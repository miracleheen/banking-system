# ADR-005: ClickHouse для аудита

## Статус
Принято

## Решение
Аудит пишем сразу в ClickHouse, отдельная БД `audit_db`.

## Контекст
- NFR-15: аудит всех платёжных операций.
- NFR-16: структурированные логи с request_id.
- Аудит — аналитическая нагрузка: много вставок, редкие обновления, сложные выборки по диапазонам.
- PostgreSQL плохо справляется с аналитическими запросами на больших объёмах.
- ClickHouse: колоночное хранение, высокая скорость вставки, эффективные агрегации.

## База данных

| Домен | БД | Порт (локально) |
|---|---|---|
| Audit | `audit_db` | 8123 (HTTP) / 9000 (native) |

## Примерная схема

```sql
CREATE TABLE audit_logs
(
    id UUID,
    user_id UUID,
    operation_type String,
    entity_type String,
    entity_id UUID,
    details String,        -- JSON
    ip_address IPv4,
    request_id String,
    created_at DateTime64(3)
)
ENGINE = MergeTree()
ORDER BY (created_at, user_id);
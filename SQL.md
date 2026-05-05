# Bun SQL
native bindings for working with PostgreSQL databases
- 直接用 bun:sqlite 那种方式操作 PostgreSQL
- 无需 pg 库、无需 Node 兼容层

## known issues
- 在 Bun 1.2.0 上不要同时跑多个 SQL 查询（例如 Promise.all）。
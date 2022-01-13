# Postgres Database Schema

### `users`
| column name       | data type | details                   |   |
|-------------------|-----------|---------------------------|---|
| `id`              | integer   | not null, primary key     |   |
| `email`           | string    | not null, indexed, unique |   |
| `name`            | string    | not null, indexed, unique |   |
| `password_digest` | string    | not null                  |   |
| `session_token`   | string    | not null                  |   |
|                   |           |                           |   |
|                   |           |                           |   |
|                   |           |                           |   |
|                   |           |                           |   |
|                   |           |                           |   |
|                   |           |                           |   |
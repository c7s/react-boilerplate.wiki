## Server Error

В корне Query должна быть query `serverError: ServerError!`. `ServerError` - enum со всеми возможными ошибками сервера (бэкенда). Пример:
```
enum ServerError {
INTERNAL_SERVER_ERROR
NOT_FOUND
REFERENTIAL_INTEGRITY_CONSTRAINT_VIOLATION
}
```
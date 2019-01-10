Используется [Favicon Generator](https://realfavicongenerator.net/). Иконки (png, ico, svg) хранятся в директории `favicon`. Файл манифеста генерируется динамически на основе `server-templates/webManifest.ts`.

Также favicon.ico продублирован в `client\public` для того, чтобы он был доступен браузеру даже в том случае, если по какой-то причине не удалось получить HTML приложения.

### [[Назад|Сторонний CSS]] | [[Наверх|Frontend]] | Внутрь |  [[Далее|Cache Busting]]
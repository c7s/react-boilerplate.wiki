## Инструменты

-   Yarn v1.9.4;
-   Node v8.11.1 (+ npm v5.6.0);
-   Последний WebStorm или Visual Studio Code;

## Настройка инструментов

Проект мультиплатформенный (_должен_ работать на Windows, Linux и MacOS без костылей вроде Ubuntu for Windows).

Нужно установить хуки для гита.

Нужно сконфигурировать гит.

На Windows должны быть установлены [windows-build-tools](https://www.npmjs.com/package/windows-build-tools).

Нужно [отключить safe write в IDE](https://webpack.js.org/guides/development/#adjusting-your-text-editor).

В браузере должны быть установлены [react-devtools](https://github.com/facebook/react-devtools), [redux-devtools-extension](https://github.com/zalmoxisus/redux-devtools-extension), [apollo-client-devtools](https://github.com/apollographql/apollo-client-devtools).

### Настройка WebStorm

* Плагины:
  * IDE Settings Sync - синхронизация настроек, специфичных для пользователя;
  * Styled Components;
  * JS GraphQL;
  * .ignore - поддержка .gitignore;
  * Markdown Navigator;
  * Jenkins Control Plugin - работа с Jenkins из IDE;
  * PlantUML integration;
* [Managing Tasks and Contexts](https://www.jetbrains.com/help/webstorm/managing-tasks-and-context.html):
  * Переключение между задачами с сохранением контекста и созданием веток
    * `assignee = currentUser() and status in (New, Reopened) or issueKey = ORG-512 or issueKey = ORG-9 order by priority`
  * Изменение статуса задач
  * Учет и загрузка времени

### Почему именно эти IDE

> **NB**: Проект еще не настроен для VS Code

* Они больше всего используются в компании, и проект уже настроен для них (так, в WebStorm уже будут включены линтеры и FileWatcher для `prettier`, а также настроена валидация сообщения коммита).

## Конфигурация проекта

Для запуска проекта нужно указать [`githubToken`](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) с помощью `config/local.js`:

```
module.exports = {
    api: {
        githubToken: 'my-secret-token',
    },
};
```

## Скрипты Yarn

### Управление пакетами

> **NB**: Необходимо использовать `yarn i` вместо `yarn` или `yarn install`

-   `yarn i`: сокращение для `yarn install --frozen-lockfile`;
-   `yarn a`: сокращение для `yarn add -T -D`;
-   `yarn r`: сокращение для `yarn remove`.

### Разработка

-   `yarn start`: установить зависимости, запустить watcher генерации типов apollo, запустить дев-сервер и открыть браузер.
-   `yarn start:no-install`: пропустить установку зависимостей. Использовать, если node_modules не должны изменяться (например, при использовании `npm link`).
-   `yarn analyze`: Проанализировать собранный для прода бандл.

### Сборка

-   `yarn build`: собрать frontend в `dist/`;
-   `yarn build:final`: также удалить все дев-файлы (запускать перед сборкой frontend-server).

### Генераторы

> **NB**: Эти скрипты включены в скрипты разработки и сборки

-   `generate:apollo`: сгенерировать все, связанное с apollo (схему, конфиг для JS GraphQL и типы). Принимает аргумент `--watch` (только для типов);
-   `generate:apollo-types`: сгенерировать типы apollo. Принимает аргумент `--watch`.

### Prettier

> **NB**: Prettier обрабатывает код перед коммитом.

-   `prettier:all`: форматировать все, что возможно.

### Линтеры

> **NB**: Код проверяется перед коммитом.

-   `lint:js`: eslint;
-   `lint:ts`: tslint и tsc (проверка типов);
-   `lint:css`: stylelint.


## Процесс написания кода

Используется Hot Module Replacement (HMR), что позволяет писать код и сразу же видеть результат (без перезагрузки страницы). Это работает для компонентов приложения и для reducer'ов. Для остального кода страница автоматически обновится. HMR не работает для кода в конструкторе и декорированных функций (в частности, `autobind`). В таких случаях надо обновлять страницу вручную.

Используются source maps.

Код фронтенда пишется исключительно на typescript.

## Сообщение коммита

[Как писать сообщение коммита](https://medium.com/grisme/%D0%BA%D0%B0%D0%BA-%D0%BF%D0%B8%D1%81%D0%B0%D1%82%D1%8C-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B8%D1%82%D0%BE%D0%B2-%D0%B2-git-9ed19ebc5ebf).

Номер задачи автоматически подставляется в сообщение (subject) коммита, поэтому работать надо в ветке задачи (`AB-123`).

Сообщение коммита валидируется с помощью хуков гита. Оно должно быть вида `AB-123: Add feature` (префикс задачи с пробелом ставится автоматически). Длина строк, отделение subject от body и отсутствие точки в subject также валидируются.

## Контроль качества кода

Перед коммитом:
* staged-файлы проверяются необходимыми линтерами (tslint, stylelint, eslint);
* staged-файлы обрабатываются `prettier`;
* все файлы проверяются tsc (типы, неиспользуемые переменные);
* проверяется соответствие yarn.lock и package.json.
* проверяется отсутствие в package.json обычных зависимостей (все должны быть dev).

Это происходит автоматически с помощью хуков гита (lint-staged). В **критических ситуациях** хуки можно отключить с помощью `--no-verify` (использовать с осторожностью).

### Почему именно так
* Практика показала, что вывод консоли часто игнорируется, и в итоге ошибки нарастают, как снежный ком.
* Линтеры и `prettier` выполняются только для staged-файлов.
* Предотвращаются бессмысленные коммиты `AB-123: Fix linter errors`.
* Ошибки можно исправлять, находясь в контексте изменений, которые их вызвали.
* Соответствие yarn.lock и package.json гарантирует, что все зависимости добавляются через yarn.

### [[Назад|Home]] | Наверх | [[Внутрь|Структура компонента приложения]] | Далее
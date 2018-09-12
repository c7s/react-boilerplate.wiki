## Настройка инструментов

Надо использовать WebStorm или Visual Studio Code. Нужно [отключить safe write в IDE](https://webpack.js.org/guides/development/#adjusting-your-text-editor).

В браузере должны быть установлены [react-devtools](https://github.com/facebook/react-devtools), [redux-devtools-extension](https://github.com/zalmoxisus/redux-devtools-extension), [apollo-client-devtools](https://github.com/apollographql/apollo-client-devtools).

### Почему именно эти IDE

* Они больше всего используются в компании, и проект уже настроен для них (так, в WebStorm уже будут включены линтеры и FileWatcher для `prettier`).

## Процесс написания кода

Используется Hot Module Replacement (HMR), что позволяет писать код и сразу же видеть результат (без перезагрузки страницы). Это работает для компонентов приложения и для reducer'ов. Для остального кода страница автоматически обновится. HMR не работает для кода в конструкторе и декорированных функций (в частности, `autobind`). В таких случаях надо обновлять страницу вручную.

Используются source maps.

Код фронтенда пишется исключительно на typescript.

## Контроль качества кода

Перед коммитом файлы проверяются линтерами, а также прогоняются через `prettier` с помощью хуков гита. В **критических ситуациях** хуки можно отключить с помощью `--no-verify` (использовать с осторожностью).
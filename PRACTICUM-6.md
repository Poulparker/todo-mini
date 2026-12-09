# Практикум 6. Сборка, зависимости и автоматический запуск проверок

## Установка и запуск

```bash
git clone https://github.com/Poulparker/todo-mini.git
cd todo-mini
npm ci
npm run check
```

Для проверок нужен Node.js 24 с npm. У проекта нет сторонних зависимостей. `npm ci` использует `package-lock.json` и проверяет его согласованность с `package.json`.

Чтобы запустить приложение, откройте `index.html` в браузере. Для HTML-приложения отдельная сборка не нужна.

## Что проверяет CI

1. GitHub Actions получает чистую копию репозитория и подготавливает Node.js 24.
2. Команда `npm ci` проверяет lockfile.
3. Команда `npm run check` проверяет синтаксис `storage.js`, `tasks.js` и `app.js`, затем запускает пять тестов через `npm test`. Они покрывают фильтрацию и поиск, границу длины задачи, пустой ввод и повторы, подсветку и совпадения с «ё» и «е».

## Результаты

| Проверка | Результат |
| --- | --- |
| Локальная проверка синтаксиса и `node --test` | 5 из 5 тестов прошли |
| CI при push в `feature/ci` | [Успешный прогон](https://github.com/Poulparker/todo-mini/actions/runs/48351792322) |
| CI для pull request | [Успешный прогон](https://github.com/Poulparker/todo-mini/actions/runs/48351818812) |

Изменения отправлены в `feature/ci`. Для слияния в `main` открыт [pull request №6](https://github.com/Poulparker/todo-mini/pull/6).

Первый прогон прошёл с предупреждением об устаревшей среде Node.js 20 для `checkout@v4` и `setup-node@v4`. Обновление обоих действий до v5 вынесено в отдельный коммит. В таблице приведены успешные прогоны после обновления.

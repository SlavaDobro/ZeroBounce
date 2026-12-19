# AGENTS.md

Сайт Zero Bounce: SvelteKit 3 (Svelte 5, Vite 8), Tailwind CSS 4, TypeScript, статическая сборка. Подробности о структуре и текстах — в [README.md](README.md), о дизайне и движении — в [DESIGN.md](DESIGN.md), ход работ — в [PROGRESS.md](PROGRESS.md).

## Команды

Запускать в этой папке (`E:\1\1\sait\zero bounce\ZeroBounce`), путь с пробелом брать в кавычки. Нужен Node 26.

```bash
npm ci             # зависимости по lock-файлу
npm run dev        # разработка: http://localhost:5173
npm run check      # типы (svelte-check)
npm run lint       # Prettier + ESLint, проверяет и .md
npm run format     # отформатировать, если lint ругается на оформление
npm run build      # сборка в build/
```

Сборка как на GitHub Pages (PowerShell): `$env:BASE_PATH='/ZeroBounce'; npm run build`. В Git Bash: `MSYS_NO_PATHCONV=1 BASE_PATH=/ZeroBounce npm run build`. После неё пересобери без `BASE_PATH`, иначе `build/` останется под подпапку.

Автотестов в проекте нет. Перед коммитом должны проходить `check`, `lint` и `build`: их же запускает деплой, и при ошибке сайт не обновится.

## Просмотр в Claude

Настройки серверов лежат уровнем выше, в `E:\1\1\sait\zero bounce\.claude\launch.json`:

- `zerobounce-dev` — dev-сервер. Если порт 5173 занят другим проектом, приложение даст соседний.
- `build-preview` — готовая папка `build/` на порту 8767.
- `pages-sim` — проверка сборки под подпапку на порту 8766. Папки для неё нет: собери с `BASE_PATH=/ZeroBounce` и скопируй `build/` в `E:\1\1\sait\zero bounce\.pages-sim\ZeroBounce`.

Команда `python` в PATH на этой машине не работает, поэтому в `launch.json` указан полный путь `C:/Python314/python.exe`. Git лежит в `C:\Program Files\Git\cmd`; если в сессии его нет в PATH, добавь путь в команде.

Проверяй каждое изменение на ширине около 1440 и 375 px. Во встроенном браузере Claude нет русского словаря переносов, поэтому длинные слова в заголовках там не переносятся и страница может выглядеть шире экрана (так на `/parsing-saytov/`). Перенос проверяй в обычном Chrome или на телефоне.

## Правила кода

- Внутренние ссылки только через `link()` из `#lib/link.ts`: на GitHub Pages сайт живёт в подпапке `/ZeroBounce/`.
- Импорты через `#lib/...`, TS-файлы с расширением `.ts`.
- Тексты лежат в `src/lib/content/`. Факты брать из материалов заказчика, не выдумывать.

## Нельзя без разрешения пользователя

- Коммитить и пушить. Push в `main` сразу публикует сайт на https://slavadobro.github.io/ZeroBounce/.
- Переписывать историю, делать `push --force`, удалять ветки (в том числе `backup/before-remove-coauthor`).
- Добавлять в коммиты и PR упоминания Claude или Anthropic (`Co-Authored-By` и подобное), менять `user.name` и `user.email`.
- Откатывать незакоммиченные изменения: это работа пользователя.
- Вводить пароли и входить в аккаунты (GitHub, хостинг): это делает только пользователь.
- Менять зависимости (`npm audit fix`, обновление пакетов) и адрес `origin`.
- Заходить в соседний проект `E:\1\1\sait\zero-bounce-studio`: это отдельный новый сайт.

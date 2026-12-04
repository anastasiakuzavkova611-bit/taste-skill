# Установка двух оригинальных навыков в Codex

Этот форк содержит два **оригинальных**, не переписанных навыка:

1. **design-taste-frontend** — из [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill). Исходный навык лежит в `skills/taste-skill/`, включая `SKILL.md`, `references/`, `scripts/`, `assets/`, `library/`. Лицензия MIT находится в корне репозитория (`LICENSE`).
2. **frontend-design** — из [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design). Оригинальные `SKILL.md` и `LICENSE.txt` находятся в `skills/frontend-design/`. Лицензия Apache 2.0.

В этой копии инструкции исходных навыков не переписывались. При обновлении форка необходимо учитывать, что новые файлы Anthropic не входят в исходный taste-skill.

## Установка в Windows через PowerShell

При установленном Node.js (22+) и локальном Git выполнить **по одной**:

```powershell
npx.cmd skills add https://github.com/anastasiakuzavkova611-bit/taste-skill --skill frontend-design -a codex -g
npx.cmd skills add https://github.com/anastasiakuzavkova611-bit/taste-skill --skill design-taste-frontend -a codex -g
```

Команда `npx skills add` использует Git для загрузки репозитория. При отсутствии Git установите его или воспользуйтесь ручным способом ниже.

## Установка без Git — только через браузер

1. На странице этого репозитория нажмите **Code → Download ZIP** и распакуйте архив.
2. В Проводнике Windows введите в адресной строке `%USERPROFILE%\.agents\skills\` (при необходимости создайте папку).
3. Скопируйте папку `skills/frontend-design` туда без изменения имени.
4. Скопируйте **всю** папку `skills/taste-skill` туда, переименовав копию папки в `design-taste-frontend`. Важно не потерять вложенные `references/`, `scripts/`, `assets/`, `library/`.
5. Перезапустите Codex или начните новую сессию. Проверьте, обнаруживает ли он навыки `frontend-design` и `design-taste-frontend`.

При ручной установке обязательно сохраняйте файлы лицензий: `LICENSE` (MIT) и `skills/frontend-design/LICENSE.txt` (Apache 2.0). Локальные скрипты taste-skill могут потребовать Node.js 22+ и Chrome/Edge/Chromium; часть автоматических проверок может зависеть от конкретной среды запуска.

## Использование

В Codex можно написать:

> Используй навыки frontend-design и design-taste-frontend. Спроектируй или улучши интерфейс в моём проекте, соблюдая требования к читаемости, доступности и визуальной согласованности.

## Источники и лицензии

- Anthropic frontend-design: https://github.com/anthropics/skills/tree/main/skills/frontend-design — Apache License 2.0.
- Leonxlnx design-taste-frontend: https://github.com/Leonxlnx/taste-skill — MIT License, Copyright (c) 2026 Leonxlnx.

Копирование в этот форк не означает передачу авторства исходных работ владельцу форка.

# Личный Telegram для Windows

Madgram Desktop без серверов автора. Собирается на GitHub Actions, на ПК ставится готовый `mad.exe`.

Сначала входи со **второго** аккаунта. Неофициальные клиенты иногда ограничивают номер.

Лицензия GPL — см. `LICENSE`. Исходник: [madgram/mad-desktop](https://github.com/madgram/mad-desktop) поверх [Telegram Desktop](https://github.com/telegramdesktop/tdesktop).

## Что внутри

Работает локально: гостмод, удалённые сообщения, история правок, стример, локальный пароль, замок чатов.

Служебный чат (коды входа, 777000) спрятан. Открыть / показать: настройки mad → локальный пароль → «Скрывать служебный чат Telegram».

Выключено: `b.mad.tg`, `sync.mad.tg`, обновления автора, ИИ, Google Translate, websocket-прокси.

В сборку вшиты **публичные** ключи официального Telegram Desktop: `api_id=2040`. Свои с my.telegram.org не обязательны (можно задать секретами `TDESKTOP_API_ID` / `TDESKTOP_API_HASH`).

## Как закинуть на ПК и запустить

### 1. Репозиторий на GitHub

1. Аккаунт на [github.com](https://github.com).
2. **New repository** → имя например `ghostgram-desktop` → **Public** → без README.
3. На Windows поставь [Git](https://git-scm.com/download/win).
4. PowerShell:

```powershell
git clone АДРЕС_ЭТОГО_РЕПОЗИТОРИЯ ghostgram-desktop
cd ghostgram-desktop
git remote rename origin upstream
git remote add origin https://github.com/ТВОЙ_НИК/ghostgram-desktop.git
git push -u origin HEAD:main
```

Если просит пароль — нужен [Personal Access Token](https://github.com/settings/tokens), не пароль от сайта.

### 2. Собрать exe на GitHub

1. Открой свой репозиторий → вкладка **Actions**.
2. Если написано «workflows disabled» — включи.
3. Слева **Windows exe** → **Run workflow** → ветка `main` → Run.
4. Жди зелёную галочку (первый раз часто 2–6 часов).
5. Внизу страницы запуска → **Artifacts** → скачай `ghostgram-windows-exe`.
6. Распакуй zip. Внутри будет `mad.exe` (и иногда zip-сборка рядом).

### 3. Запуск на Windows

1. Положи `mad.exe` куда угодно (например `C:\Apps\ghostgram\mad.exe`).
2. Двойной клик по `mad.exe`.
3. Если Windows Defender / SmartScreen ругается: **Подробнее** → **Выполнить в любом случае**. Сборка не подписана сертификатом — так и должно быть.
4. Войди в Telegram по номеру (**сначала второй аккаунт**).
5. Данные клиента **не трогают** обычный Telegram. Однофайловый `mad.exe` хранит профиль в `%localappdata%\mad-single\profile`.

Обновлять вручную: снова Run workflow → скачать новый artifact → заменить `mad.exe`. Автообновления с серверов автора выключены.

## Если что-то не так

- Нет пункта Windows exe — Actions выключены или workflow не запушен в `main`.
- Сборка красная / `No space` — открой лог; иногда помогает повторный Run (кэш).
- Не входит в аккаунт — попробуй второй номер; публичные ключи общие, Telegram иногда капризничает.
- Хочешь свои ключи — my.telegram.org → секреты Actions `TDESKTOP_API_ID` и `TDESKTOP_API_HASH`.

## Локальная сборка (не нужна обычным пользователям)

Нужен Visual Studio и toolchain Telegram Desktop для тега из `UPSTREAM`. См. `docs/mad.md`.

# Личный Telegram для Windows, без чужих серверов

Это Madgram Desktop (форк Telegram Desktop на базе tele) с вырезанными запросами к автору. Сборка идёт на бесплатном Windows-раннере GitHub Actions: ты скачиваешь `mad.exe` из Artifacts.

Приложение неофициальное. Сначала зайди со **второго** аккаунта Telegram. Неофициальные клиенты иногда ограничивают аккаунт. Основной номер подключай только после того, как второй нормально поговорил пару дней.

Лицензия: GNU GPL (см. `LICENSE`). Это изменённая копия [madgram/mad-desktop](https://github.com/madgram/mad-desktop) (раньше [yar2slav/madgram-desktop](https://github.com/yar2slav/madgram-desktop)), а та — очередь патчей поверх [Telegram Desktop](https://github.com/telegramdesktop/tdesktop) и [tele](https://github.com/nitreojs/tele). Если отдаёшь приложение другому человеку, отдай и этот исходный код.

Не ставь готовый `mad.exe` автора. Там нет этих отключений, и клиент сам качает обновления с их релизов.

Рядом есть iOS-форк в отдельном репозитории с тем же подходом (неподписанный IPA через Actions + Sideloadly).

## Что осталось и что выключено

Осталось на компьютере, без чужого сервера: режим призрака, сохранённые удалённые сообщения и история правок, режим стримера, локальные папки, shots, скрипты, локальный пароль и замок чатов, остальные местные переключатели tele/mad.

Служебный чат Telegram (коды входа, id 777000) по умолчанию спрятан: его нет в списке чатов. Открыть его или перестать скрывать: Настройки → mad → раздел с локальным паролем → «Скрывать служебный чат Telegram». Выключение пряток и открытие чата (если задан локальный пароль) просят этот пароль. Включить прятки обратно можно без проверки. Это только на устройстве.

Выключено намертво: `b.mad.tg` (бейджи, привязанные аккаунты), `sync.mad.tg` (синхронизация истории), приветствие и changelog с сервера автора, автообновления с релизов madgram/yar2slav, вкладка ИИ/агент, перевод через Google, запасной websocket-прокси. Эти флаги вшиты в сборку (`Offline` / `ServerOff` / `UpdatesOff`), а не просто выключены в меню.

Переписка по-прежнему идёт на серверы Telegram. Это и есть Telegram.

## Публичный или закрытый репозиторий

Сборку запускай в **публичном** репозитории на GitHub. Для публичных репозиториев минуты Windows обычно бесплатные в лимите Actions.

В закрытом репозитории минуты Actions платные и быстро съедают лимит. Одна полная сборка Telegram Desktop легко длится несколько часов.

## Сколько места и времени

На твоём Windows: несколько гигабайт на git clone этого репозитория (это очередь патчей, не весь Telegram). Исходники `tdesktop` и библиотеки качает уже GitHub Actions.

Готовый `mad.exe` — порядка 80–100 МБ (однофайловый). Рядом в артефакте лежит zip-сборка.

На бесплатном Windows GitHub первая сборка часто идёт **2–6 часов** (подготовка библиотек + компиляция). Лимит задания — 6 часов. Повторные запуски быстрее из-за кэша.

## Первые команды

Поставь [Git для Windows](https://git-scm.com/download/win).

1. Заведи бесплатный аккаунт на [github.com](https://github.com).
2. New repository. Имя, например, `ghostgram-desktop`. Пометь **Public**. Галочку «Add a README» не ставь.
3. В PowerShell:

```powershell
git clone АДРЕС_ЭТОГО_РЕПОЗИТОРИЯ ghostgram-desktop
cd ghostgram-desktop
git remote rename origin upstream
git remote add origin https://github.com/ТВОЙ_НИК/ghostgram-desktop.git
git push -u origin HEAD:main
```

Если `git push` просит пароль, на GitHub это Personal Access Token, не пароль от сайта.

## Ключи Telegram и секреты GitHub

1. Открой [my.telegram.org](https://my.telegram.org) и войди по номеру (лучше второму аккаунту).
2. API development tools → Create new application. Запиши **api_id** и **api_hash**. Никому их не отправляй и не клади в git.
3. В своём репозитории: Settings → Secrets and variables → Actions → New repository secret. Создай два секрета:

| Имя | Что внутри |
| --- | --- |
| `TDESKTOP_API_ID` | число с my.telegram.org |
| `TDESKTOP_API_HASH` | строка с my.telegram.org (32 hex-символа) |

Секрет `MAD_UPDATE_KEY` для этой личной сборки **не нужен**: автообновления с чужих релизов выключены, workflow только кладёт exe в Artifacts.

## Запуск сборки

1. В репозитории открой Actions.
2. Слева выбери **Windows exe**. Если GitHub пишет, что workflows выключены, нажми включить.
3. Run workflow, ветка `main`.
4. Жди зелёную галочку.
5. Внизу запуска, Artifacts, скачай `ghostgram-windows-exe`. Внутри `mad.exe` (один файл) и zip.

Windows может ругнуться на неподписанный exe: «Подробнее» → «Выполнить в любом случае». Данные клиента лежат отдельно от обычного Telegram (`%localappdata%/mad-single/profile` для однофайлового exe, либо рядом с exe в zip-сборке).

## Локальная сборка (не обязательно)

Нужен тот же toolchain, что у Telegram Desktop для тега из файла `UPSTREAM`, плюс Python.

```
git clone --branch v7.5.1 --recurse-submodules https://github.com/telegramdesktop/tdesktop.git tdesktop
python tele.py --tdesktop tdesktop apply
python configure-mad.py
python build-mad.py
```

`configure-mad.py` спросит `api_id` и `api_hash`. Подробности в `docs/mad.md`.

## Патч «личное»

Поверх очереди mad добавлен патч `patches/tdesktop/0489-feat-personal-cut-author-servers-and-hide-service-c.patch`: выключает серверы автора и прячет служебный чат 777000.

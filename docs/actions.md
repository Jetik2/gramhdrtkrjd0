# Сборка в Actions

Личная сборка: [.github/workflows/windows-exe.yml](../.github/workflows/windows-exe.yml). Только Windows, без публикации релиза и без подписанного фида обновлений автора.

## Настройка

В форке Actions выключены по умолчанию: включи их во вкладке Actions.

В Settings → Secrets and variables → Actions добавь два секрета: `TDESKTOP_API_ID` и `TDESKTOP_API_HASH` своего приложения с my.telegram.org. Не добавляй их в yaml или исходники.

Секрет `MAD_UPDATE_KEY` для этой личной сборки не нужен: клиент не качает обновления с чужих релизов.

## Запуск

Actions → Windows exe → Run workflow. Номер сборки можно указать вручную или оставить пустым (возьмётся номер запуска).

Результат — artifact `ghostgram-windows-exe` на семь дней: внутри `mad.exe` и zip.

Первая сборка может занять несколько часов. Лимит задания — шесть часов. Кэш библиотек и ccache ускоряют следующие запуски.

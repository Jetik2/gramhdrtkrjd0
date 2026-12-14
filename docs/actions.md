# Сборка в Actions

Workflow: [.github/workflows/windows-exe.yml](../.github/workflows/windows-exe.yml). Только Windows, без публикации релиза автора.

## Настройка

Включи Actions во вкладке Actions.

Секреты **не обязательны**. По умолчанию вшиты публичные ключи Telegram Desktop (`api_id` 2040). Свои можно задать секретами `TDESKTOP_API_ID` и `TDESKTOP_API_HASH`.

## Запуск

Actions → Windows exe → Run workflow.

Artifact `ghostgram-windows-exe` (около семи дней): внутри `mad.exe`.

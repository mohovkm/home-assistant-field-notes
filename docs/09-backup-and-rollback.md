# Копии, обновления, откат

- [ ] Settings → System → Backups: создать копию перед приложениями, integration или dashboard изменениями. Проверить способ восстановления и хранить ключи отдельно.
- [ ] Отдельно сохранить предыдущий dashboard/resource version и карту сущностей приватно.
- [ ] Для Вани фиксировать model revision, хеш каждого артефакта, integration version, frontend version и зависимости. Один manifest version недостаточен.
- [ ] Обновлять по одному слою; сначала source/static/text tests, потом staging, потом отдельное согласованное physical acceptance.
- [ ] Откат — предыдущий согласованный набор backend+weights+frontend, затем restart/reload и повторные проверки. Не смешивать несовместимые поколения.
- [ ] После обновления HA проверить внутренние TimerManager API, STT/TTS и browser audio.

Не коммитить backup archives и secrets. Не считать наличие файла копии доказательством возможности восстановления: проверить на отдельной системе, если возможно.

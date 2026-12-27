# Реестр доказательств

## Live read-only snapshot

При сборке выполнены только GET config/integration status и WebSocket pipeline list. Подтверждено:

- HA Core 2026.12.3; GigaEdge loaded.
- Русский pipeline: `conversation.gigaedge_local` → `stt.faster_whisper` → `tts.silero`, голос `ru_alexandr`; server wake entity отсутствует.
- Отдельный native conversation pipeline: русский, тот же STT entity, Silero `ru_dmitriy`.
- Matter, Thread, Tuya, Dreame, Ring, Google, Met.no, Buienradar присутствовали loaded.
- SmartThings был `setup_retry`; часть старых Wyoming entries — not_loaded. Это snapshot состояния, не обещание исправности всех устройств.

Имена, идентификаторы записей, география, hostname, адреса и аккаунты не сохранены. No device writes. Фактический ASR model за entity `stt.faster_whisper`, frontend pipeline selection и хеши запущенных весов не проверены.

## Local source evidence

| Источник | Что подтверждает | Ограничение |
|---|---|---|
| `GIGAEDGE.md` | История архитектуры и поздние настройки Silero | Несколько поколений prose |
| `ipad-horizon-v1.js`, `ipad-home.json` | Кастомная панель и browser voice code | Есть household bindings, не копировать wholesale |
| `custom_components/gigaedge` | Ранний backend baseline | Не текущая staged версия |
| `vanya-lab/runs/agenda10/ha/gigaedge` | Поздняя staged integration 1.1.0 | Не доказательство текущих live weights |
| `vanya-lab/README.md`, CAMERA9, AGENDA10 | Training и компонентные оценки | Не end-to-end voice accuracy |
| `vanya-lab/perf/RESULTS.md` | Offline VAD experiments | Не тест на реальном iPad |

Все пути относительны исходному workspace, не являются включёнными файлами. Личные данные не переносятся. Source metadata относится к разным этапам; хронология не подменяет проверку runtime.

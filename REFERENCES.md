# Карта источников: что откуда и зачем

Обозначения: **основа** — подтверждено кодом/документацией проекта; **новый reference** — найдено при подготовке руководства, не выдаётся за исторически использованный проект.

| Часть | Источник | Роль |
|---|---|---|
| HAOS | [Официальная установка](https://www.home-assistant.io/installation/raspberrypi/) | Основа сервера и lifecycle |
| Ваня: базовая модель | [GigaEdge-LLM](https://huggingface.co/ai-sage/GigaEdge-LLM) | Подтверждённая основа, русский edge/function calling |
| Runtime модели | [Официальный giga-edge-sdk](https://github.com/salute-developers/giga-edge-sdk) | Публичная отправная точка; наш custom worker был другой реализацией |
| Распознавание | [TinyASR](https://github.com/dkaraush/tinyasr), [модели Telegram](https://huggingface.co/TelegramMessenger/TinyASR), [Wyoming](https://www.home-assistant.io/integrations/wyoming/) | Два запроса к одному серверу |
| Эксперименты с именем | [microWakeWord](https://github.com/OHF-Voice/micro-wake-word), [Vosk Browser](https://github.com/ccoreilly/vosk-browser) | Альтернативы для сравнения |
| Синтез | [Silero](https://github.com/snakers4/silero-models), [HA app](https://github.com/ganiushin/parakeet-stt-silero-tts-addons-haos/tree/main/wyoming_silero_tts) | Подтверждённый поздний TTS |
| Панель | Собственная scenic-разработка и итерации по требованиям | Внешний GitHub-первоисточник не установлен |
| Дизайн-процесс | `frontend-skill` и изложенные в документах принципы | В истории запрошен; перенос skill-файла не требуется |
| Lovelace reference | [matt8707/hass-config](https://github.com/matt8707/hass-config) | Новый reference индивидуальной композиции |
| Готовые UI-компоненты | [Mushroom](https://github.com/piitaya/lovelace-mushroom) | Новая альтернатива ручному frontend |
| Kiosk | [NemesisRE/kiosk-mode](https://github.com/NemesisRE/kiosk-mode) | Новый проверенный вариант скрытия HA chrome |
| HA dashboard API | [Документация dashboards](https://www.home-assistant.io/dashboards/) | Поддерживаемые возможности |
| iPad app | [Companion docs](https://companion.home-assistant.io/docs/getting_started/) | Настройка клиента; отдельный lifecycle от браузерного микрофона |

Не смешивать причину выбора с доказательством производительности. Чужой красивый dashboard — референс дизайна, не гарантия совместимости. Релизы, licenses и iPad/HA версии проверить перед реализацией. Дополнительные integration/network ссылки: [SOURCES.md](research/SOURCES.md).

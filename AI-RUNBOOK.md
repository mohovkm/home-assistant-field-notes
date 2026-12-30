# Передай этот файл своему AI

Ты помогаешь владельцу **новой** установки воспроизвести архитектуру Raspberry Pi + Home Assistant OS + iPad + русский помощник Ваня. Прочитай README, REFERENCES, все docs и reference README до изменений. Действуй по этапам, обновляй чекбоксы в приватной рабочей копии. Этот набор содержит документы и принципы. Сам спроектируй и реализуй систему под владельца; точная копия чужого кода или весов не требуется. Не приписывай новому варианту качество и функции, которые ещё не проверены.

## Правила работы

- Не заимствуй адреса, секреты, личные данные и IDs из чужой установки. Бери их из своей UI/API только по разрешению; реальные значения держи вне Git.
- Сначала read-only inventory. Никаких удалений интеграций/перепривязок/сбросов ради диагностики.
- Разрешение на документацию/дашборд не разрешает включать оборудование. Перед physical test согласуй устройство, действие и безопасные границы.
- Не стирай носитель без подтверждения конкретного диска и backup.
- Не проси платный LLM как обязательное условие. ChatGPT Plus и API — разные продукты.
- Не ставь галочку по mock/text test вместо реального voice test. Записывай «не проверено», если нет доступа.

## 0. Вводные

- [ ] Заполнить `config/INPUTS.md` в приватном файле: плата/RAM, носитель, сеть, iPad, язык/timezone, устройства/модели/протоколы, Thread border router, разрешённые облака, календарь и права.
- [ ] Записать текущие версии; составить безопасный план и rollback.
- [ ] Выбрать минимальный первый результат: HA + одна read-only entity + панель + push-to-talk.

## 1. Система

- [ ] Выполнить `docs/01-raspberry-and-haos.md`, проверить загрузку и backup.
- [ ] Проверить LAN IPv4/IPv6 без отключения протоколов наугад.
- [ ] Зафиксировать реальные аппаратные ограничения; обучение не запускать на Pi по умолчанию.

## 2. Устройства

- [ ] По `docs/02-device-connectors.md` выбрать только нужные интеграции.
- [ ] Для Thread проверить border router и credentials; не путать Matter controller с border router.
- [ ] Добавить устройства, прочитать доступные состояния/единицы/границы.
- [ ] Создать приватную entity map; тестовые fixture names оставить вымышленными.
- [ ] Отдельно подтвердить готовность каждого облачного connector, а не только наличие entry.

## 3. HTTPS

- [ ] Выполнить `docs/03-network-and-https.md`: DNS, certificate, nginx HTTP backend, фактический trusted proxy.
- [ ] Проверить hostname/certificate на iPad, из LAN и снаружи, если внешний доступ нужен.
- [ ] Проверить A/AAAA и все опубликованные маршруты. Не обещать cloud MCP по результату LAN-теста.

## 4. Панель

- [ ] По `docs/04-ipad-dashboard.md` и `reference/dashboard/README.md` предложить layout, visual thesis и взаимодействия; согласовать, затем самостоятельно реализовать новый dashboard.
- [ ] Проверить публичные references из REFERENCES; не объявлять их источником старой панели.
- [ ] Решить, нужен ли Kiosk Mode, по `docs/11-kiosk-and-ipad.md`.
- [ ] Создать свою entity map и подключить реальные данные; проверить forecast types.
- [ ] Проверить крупные часы/дату/outdoor, текущую и целевую температуры, tap всей строки, shopping/calendar.
- [ ] На настоящем iPad проверить landscape, масштаб, theme, resume, reconnect.

## 5. Голос — сначала рабочая база

- [ ] Настроить русский Assist в UI по `docs/05-vanya-voice.md`.
- [ ] Проверить microphone → STT → text → conversation → TTS по отдельности.
- [ ] Записать фактическую ASR-модель из журнала приложения; entity name недостаточно.
- [ ] Проверить native Assist кнопкой; это baseline, ещё не continuous Ваня.

## 6. Локальный Ваня — самостоятельное проектирование

- [ ] Изучить модель и официальный SDK по REFERENCES, понять причину выбора по docs/10-design-decisions.md; выбрать поддерживаемый runtime.
- [ ] Самостоятельно реализовать разрешённые intents и handlers. Не требуется точный legacy формат A–Q, если новая модель/runtime использует другой надёжный контракт.
- [ ] Параметризовать все rooms/entities/calendars/users/device registrations, проверить allowlist действий и bounds.
- [ ] Подключить один TinyASR для двух этапов. Проверить отдельное имя, сигнал готовности, команду, отмену и возврат из фона по [сценарию панели](docs/05-vanya-voice.md).
- [ ] Установить assets из официальных источников, проверить лицензии/хеши. Не копировать скрытые личные каталоги.
- [ ] Прогнать negatives, ambiguous commands, cancellation, permissions, unavailable devices; запретить произвольные service calls от модели.
- [ ] Измерить реальную цепочку речи на Pi/iPad, скрытие страницы, resume и false wakes.
- [ ] Начать с публичной базовой модели и небольшого набора функций. При необходимости обучить свою адаптацию по docs/06-training-and-evaluation.md; чужие private weights не являются prerequisite.

## 7. Дополнительные функции

- [ ] Календарь: собственный test calendar, consent на write, timezone/DST.
- [ ] Покупки: вымышленные тестовые items, дедупликация, ошибки.
- [ ] Alerts: отдельно scheduler, HA notification, Companion push и spoken playback.
- [ ] Thermostat automation: simulator first, границы из реального device, trace, idempotency, reset после restart, failure notification.
- [ ] Camera/Ring: только разрешённые камеры; проверить playback, не публиковать записи.

## 8. Обучение и выпуск

- [ ] Следовать `docs/06-training-and-evaluation.md`: explicit correction → sanitized dataset → holdout → train → compare → manual promotion.
- [ ] Не собирать домашние разговоры автоматически. Не публиковать личные training examples.
- [ ] Сохранить baseline hashes и rollback package; отдельно проверить deterministic handlers.

## 9. Приёмка

- [ ] Backup и понятный способ отката есть.
- [ ] Никаких secrets/PII в tracked и untracked deliverable; проверить документы и историю Git. Проверки реализации подобрать к выбранному стеку.
- [ ] Каждая функция помечена live-tested / component-tested / planned.
- [ ] Пользователь видит UI: Settings → Automations & scenes для automation, Settings → Voice assistants для pipeline, Settings → Dashboards для панели.
- [ ] Дать краткий отчёт: что работает, что остаётся gap, результаты и практические ограничения. Ничего не публиковать без отдельной команды.

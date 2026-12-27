# Что подключать и каким способом

Устанавливайте только строки, соответствующие реальным устройствам. Бренд не определяет протокол: сверяйте точную модель и маркировку.

| Устройство/протокол | Что установить | Требования и зависимость | Проверка без записи |
|---|---|---|---|
| Matter over Wi-Fi | Matter + Matter Server | Совместимый Wi-Fi, локальный IPv6/mDNS; телефон для commissioning | Entity доступна, состояние обновляется |
| Matter over Thread, включая tado° X | Matter + Matter Server; Thread | Thread border router и доступные телефону Thread credentials | Устройство в HA, текущие температура/батарея читаются |
| Zigbee | ZHA **или** Zigbee2MQTT | Совместимый USB/Ethernet coordinator; не использовать один радиомодуль одновременно двумя системами | Обновление сенсора |
| Smart Life / Tuya | Tuya | Свой аккаунт Smart Life/Tuya, облако, поддержка функций зависит от устройства | Статус и setpoint читаются |
| Samsung washer/dryer | SmartThings | Свой Samsung аккаунт, API app/PAT setup и текущий API plan; облако | Текущая программа/статус; remote start отдельно зависит от модели |
| Ring | Ring | Свой аккаунт, MFA, облако; возможности видео зависят от модели/тарифа | Событие звонка и доступные сущности |
| Dreame | Сначала проверить официальную поддержку модели; иначе проверенный community Dreame integration через HACS | Точная модель, регион/аккаунт; часто облачная авторизация | Battery/status/map при поддержке; не запускать уборку в тесте |
| Календарь Google | Google Calendar | Отдельная OAuth-настройка HA; read/write разрешения | Только собственный тестовый календарь |
| Погода | Met.no и/или Buienradar | Локация и доступ к провайдеру | Единицы, timestamp, доступные forecast types |
| Покупки | Shopping List / To-do | Локальный список; другие todo-провайдеры могут быть облачными | Пустой тестовый список |

## Общий маршрут UI

Settings → Devices & services → Add integration → название → выполнить авторизацию/обнаружение → открыть устройство → Entities. Назначить свои Area и понятные имена. Не переименовывать сущности, используемые существующими автоматизациями, без проверки зависимостей.

## Matter и tado° X

1. Settings → Devices & services → Add integration → Matter; установить/подключить Matter Server, если предложено.
2. Для Thread проверить Settings → Devices & services → Thread и доступный border router. Matter controller и Thread border router — разные роли. Не предполагать, что любой Echo с Matter является border router.
3. Через актуальное мобильное Companion app: Settings → Devices & services → Add device → Add Matter device. Для уже добавленного устройства использовать sharing/multi-admin и новый код из текущей платформы; не сбрасывать без необходимости.
4. При проблемах проверить общий LAN, IPv6, multicast/mDNS и Thread credentials. Публичный IPv6 и проброс порта для Matter не нужны.
5. Проверить реальные min/max, режимы и точность setpoint. Classic tado cloud integration не является заменой Matter для tado X.

[Официальный Matter guide](https://www.home-assistant.io/integrations/matter/) объясняет commissioning и shared devices. Остальные ссылки: [Tuya](https://www.home-assistant.io/integrations/tuya/), [SmartThings](https://www.home-assistant.io/integrations/smartthings/), [Ring](https://www.home-assistant.io/integrations/ring/), [Google Calendar](https://www.home-assistant.io/integrations/google/).

Community-компоненты не являются обязательной частью HA. Перед HACS/репозиторием проверить точное имя проекта, поддержку модели, релиз, issues и права. Не устанавливать похожий по названию пакет вслепую.

## Важное изменение SmartThings

Текущая официальная инструкция требует платный SmartThings API plan и setup PAT для создания приложения. Это отдельная стоимость производителя, не требование Вани. Если бюджет исключает платные сервисы, эту интеграцию пропустить до проверки доступных для конкретной модели бесплатных альтернатив; не обещать бесплатное подключение по старой истории. При существующей entry `setup_retry` проверить auth, API plan/quota и журнал.

Для Tuya: Smart Life → Me → Settings → Account and Security → User Code; в HA выбрать Tuya, ввести свой код и отсканировать показанный QR телефоном. Коды и QR не сохранять в repo.

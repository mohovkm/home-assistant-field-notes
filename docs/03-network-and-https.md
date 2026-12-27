# Адреса, HTTPS и доступ

Браузерный микрофон на iPad требует secure context: используйте HTTPS с доверенным сертификатом. Обычный HTTP LAN-адрес этого не обеспечивает. Native Companion Assist имеет другой путь доступа к микрофону. DuckDNS — dynamic DNS, не поисковик DuckDuckGo.

## Понятная схема

`iPad → https://ha.example.com:443 → nginx → HTTP Home Assistant`

Сертификат выпускается на hostname, не на IP. Изменение адреса само по себе не требует нового сертификата. Public IPv4/IPv6 — доступ извне; локальный IPv6 для Matter нужен независимо от него.

1. Создать **свой** DuckDNS hostname. Settings → Apps → Store → Duck DNS → Install. В Configuration заполнить домен/токен; принять Let's Encrypt terms, если согласны. Токен хранить только в приложении.
2. Проверить журнал: обновление DNS и успешная выдача сертификата — разные операции. При timeout TXT challenge проверить `_acme-challenge` и DNS-ответы; ждать сертификат до запуска nginx.
3. Установить NGINX Home Assistant SSL proxy. Указать свой домен и файлы `fullchain.pem`/`privkey.pem`. Для обычного HTTP HA backend установить `use_ssl_backend: false`.
4. Для HA 2026.8+ открыть **Settings → System → Network → HTTP server**: включить **Trust X-Forwarded-For**, в **Trusted proxies** указать фактический внутренний адрес/подсеть nginx. Не копировать чужую сеть и не доверять всем адресам. Это настройки HA, не приложения nginx.
5. Сохранение перезапускает HA; подтвердить новые настройки в течение пяти минут, иначе они откатятся. Сохранить LAN-доступ на случай ошибки. Старые `http:` YAML-настройки импортируются при миграции: проверить Repairs и завершить миграцию по официальной инструкции, не поддерживать две конфликтующие конфигурации.
6. Настроить маршрутизацию/файрвол роутера для нужного HTTPS-доступа. IPv4 NAT и IPv6 allow-rule работают по-разному. Для IPv6 разрешение должно вести к глобальному адресу HA, не к ULA/link-local.
7. Проверить сертификат, доступ с iPad и отдельной внешней сети. Затем Settings → System → Network → Home Assistant URL: свой внешний HTTPS origin. Названия полей могут отличаться по версии.

Для старых выпусков до 2026.8 эти параметры находились в основном `/config/configuration.yaml`: `http.use_x_forwarded_for` и `http.trusted_proxies`. Не вставляйте исторический YAML в новую установку вместо её UI. В HAOS новых выпусков обычный порт HA — 80; у других установок/после конфликтов может быть 8123. Проверяйте фактическое значение.

`real_ip_from` nginx не заменяет `trusted_proxies` Home Assistant. Последний разрешает HA доверять переданному proxy заголовку адреса клиента.

## IPv6 и DNS

HAOS: Settings → System → Network → интерфейс → IPv6. Automatic обычно лучше ручного копирования выданных адресов. Статический global IPv6 не фиксирует префикс провайдера навсегда; ULA и link-local не дают доступ из интернета. Не отключать IPv4 ради устранения MCP-ошибки.

Уточните параметры установленной версии DuckDNS: в исследованной версии поддерживался выбор IPv6 по интерфейсу. После изменения проверьте реальные A и AAAA. Неработающая A-запись может направлять IPv4-клиентов в неверную точку; удаление/обновление записи — отдельное действие. DNS TTL, кэш и отсутствие IPv6 у внешнего клиента — разные причины. Локальная успешная загрузка не доказывает доступность из ChatGPT.

## MCP — необязательная ветка

[Официальный MCP Server](https://www.home-assistant.io/integrations/mcp_server/) предоставляет инструменты внешнему AI. Это не микрофон и не runtime локального Вани. Для официального сервера endpoint `/api/mcp`, авторизация OAuth; community ha-mcp имеет собственную схему, не смешивать endpoints. Не публиковать webhook-secret URL в репозитории. Для внешнего подключения проверить DNS, TLS, HTTP и фактические входящие запросы nginx до изменения OAuth.

Не обещаем IPv6-only совместимость любого облачного клиента. Предпочтителен проверенный адрес на стандартном HTTPS-порту с реально работающими маршрутами для опубликованных DNS-записей.

Источники: [HTTP integration](https://www.home-assistant.io/integrations/http/), [nginx app](https://github.com/home-assistant/addons/tree/master/nginx_proxy), [DuckDNS app](https://github.com/home-assistant/addons/tree/master/duckdns).

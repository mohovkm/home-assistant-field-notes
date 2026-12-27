# Диагностика по слоям

| Симптом | Что проверить |
|---|---|
| Нет сертификата nginx | Сначала DuckDNS/ACME; существует ли certificate file. Успех DNS update не равен выдаче TLS |
| nginx wrong version number к upstream | Не включён ли TLS к plain HTTP backend; `use_ssl_backend` |
| 400 после nginx | Журнал HA: reverse proxy/X-Forwarded-For; фактический internal trusted proxy в HTTP server UI (старые версии — configuration.yaml) |
| 502 | Доступность HA backend, перезапуск, порт/протокол; внешний IPv6 сам по себе не требует IPv6 trusted_proxy |
| MCP network error | A/AAAA, реальный маршрут снаружи, TLS и nginx access log; отсутствие запроса не определяет точную причину |
| OAuth discovery error | Сначала connectivity; затем endpoint/metadata/выбранная схема. Не путать community webhook и official `/api/mcp` |
| Mic не стартует | HTTPS, доверие сертификату, permission, user gesture, audio context; native app и Safari тестировать отдельно |
| Долго слушает | Разделить VAD end, ASR processing, routing и TTS по timestamps; индикатор записи не всегда означает отсутствие end-of-speech |
| Ваня реагирует на ТВ | Wake threshold, prefix gate, negatives, follow-up окно; не обещать идеальную фильтрацию |
| Возврат setpoint не сработал | Trace automation; ошибка раннего mode call могла прервать sequence; проверять setpoint, не room temp |
| Integration setup_retry | Журнал и OAuth/доступ облака; не удалять интеграцию как первый шаг |
| Модель «учится» неправильно | Short history не обучение; сравнить dataset/holdout/model hashes и версию deterministic handlers |

Любой отчёт в общий репозиторий — только обезличенный: не raw access log, не audio, не полный HA diagnostics export.

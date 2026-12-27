# Источники и проверка

Проверено 2026-12-27 UTC, на фоне live HA Core 2026.12.3. Версионные различия нужно сверять заново перед установкой.

HAOS, Matter, model card, HTTP, Tuya, SmartThings и Google Calendar открыты при подготовке набора; остальные — прямые справочные ссылки для проверки выбранных компонентов перед установкой. UI и поддержка моделей меняются.

- [HAOS Raspberry Pi](https://www.home-assistant.io/installation/raspberrypi/) — установка и аппаратные требования.
- [Matter](https://www.home-assistant.io/integrations/matter/) — локальная сеть, commissioning и multi-admin.
- [GigaEdge-LLM model card](https://huggingface.co/ai-sage/GigaEdge-LLM) — модель и MIT license.
- [HTTP integration](https://www.home-assistant.io/integrations/http/) — forwarded headers/trusted proxies; старый docs URL при проверке недоступен, использовать integration URL.
- [Thread](https://www.home-assistant.io/integrations/thread/)
- [NGINX app](https://github.com/home-assistant/addons/tree/master/nginx_proxy)
- [DuckDNS app](https://github.com/home-assistant/addons/tree/master/duckdns)
- [Assist pipeline](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/)
- [Official MCP](https://www.home-assistant.io/integrations/mcp_server/)
- [Community ha-mcp](https://homeassistant-ai.github.io/ha-mcp/)
- [Vosk Browser](https://github.com/ccoreilly/vosk-browser)
- [Vosk models](https://alphacephei.com/vosk/models)
- [Silero models](https://github.com/snakers4/silero-models)
- [Tuya](https://www.home-assistant.io/integrations/tuya/)
- [SmartThings](https://www.home-assistant.io/integrations/smartthings/)
- [Ring](https://www.home-assistant.io/integrations/ring/)
- [Google Calendar](https://www.home-assistant.io/integrations/google/)
- [Buienradar](https://www.home-assistant.io/integrations/buienradar/)

Локальные первичные evidence см. [EVIDENCE.md](EVIDENCE.md). Числа компонентных оценок происходят из локальных отчётов, не из независимого бенчмарка.

Публичные SDK и дизайн/kiosk ссылки, открытые дополнительно при уточнении document-only формата, собраны в [REFERENCES.md](../REFERENCES.md). Они явно отделены от подтверждённого происхождения исторического проекта.

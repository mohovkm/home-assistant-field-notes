# История решений без персональных данных

1. Pi переустановлен под HAOS; первоначально планировался Echo Show 8 gen3.
2. Dashboard, custom Alexa skill и Silk keep-open исследовались. Нет подтверждения установки HAOS на Echo.
3. Подключены классы устройств; для tado X выбран Matter вместо classic cloud tado.
4. DuckDNS/Let's Encrypt/nginx: исправлялись TXT challenge, HTTP/TLS upstream и доверие proxy. Не переносить ошибочные промежуточные configs.
5. Official MCP и community ha-mcp исследовались как отдельный внешний контроль. Public IPv6-only путь не стал универсально доказанным решением.
6. Dashboard развился в iPad scenic panel; native Russian Assist затем дополнен кастомным browser wake и local GigaEdge routing.
7. Обучение вынесено на Mac; inference остаётся на Pi. LoRA, отдельные camera и agenda classifiers, explicit promotion.
8. Проверки расписания выявили отказ цепочки из-за лишнего mode call; исправление требует независимой проверки setpoint и ограниченных повторов.

Вымышленные примеры набора не воспроизводят реальные названия комнат, расписания и календарь. Старые исследования Alexa, Telegram и облачных LLM не означают, что эти варианты входят в текущий локальный runtime.

# Raw evidence — before editorial restructuring

This is a deliberately unpolished evidence ledger, not the installation guide.
It excludes credentials, account identifiers, public hostnames, public addresses,
private recordings and personal calendar/shopping content. Do not copy secrets
from the original chat or local source workspace into this repository.

## Evidence classes

- `CHAT`: directly visible conversation; reliable for actions performed then,
  not proof that the configuration is unchanged today.
- `LOCAL`: source or report found in the user's existing workspace.
- `LIVE`: read-only observation of the running Home Assistant, when reachable.
- `DOC`: publisher documentation checked during this packaging task.
- `UNVERIFIED`: discussed, proposed, stale, or not independently observed.

## Historical baseline (`CHAT`)

- User repurposed an unused Raspberry Pi for Home Assistant OS. Reinstall was
  authorized then. Do not present erasing a friend's card as a harmless action.
- API observations identified Raspberry Pi 4, approximately 4 GB RAM,
  64-bit Home Assistant OS, timezone configured (value omitted).
- Echo Show 8 third generation was the initial display. Browser dashboard,
  custom Alexa skill and keep-Silk-open experiment were explored. There is no
  evidence of Home Assistant OS installed on the Echo or successful flashing.
- Initial native voice pipeline: Russian, built-in HA
  conversation agent, faster_whisper entity, Piper ru_RU-dmitri-medium.
- Later Whisper add-on 3.5.3 with language=ru, model=auto, library=auto selected
  GigaAM according to that version's startup rules. Entity name alone did not
  identify actual ASR model. Observed ~7 seconds after end-of-speech in one run.
- End-of-speech VAD was present; iOS recording indicator could remain active
  while recognition completed. Do not promise zero delay or assume mic failure.
- Five climate zones; original room names omitted.
- Tado X radiators used Matter; one zone used a Smart Life/Tuya thermostat.
  Tado classic-cloud integration raised KeyError 'type' and was the wrong route
  for that X setup. Matter needs IPv6 locally; public IPv6 is a separate issue.
- Samsung washer/dryer, Dreame vacuum and Ring were discussed/integrated to
  varying degrees; final state must be established from local/live evidence.
- Buienradar explicitly added. Daily probabilities available; MET hourly data
  did not expose rain probabilities. Never invent hourly percentages.
- Shopping uses Home Assistant todo.shopping_list.
- Original Echo dashboard was retained; a separate echo-home dashboard was
  created, refined for distance readability, full-row thermostat taps and clock.
- Later user asks for CURRENT iPad custom dashboard, not merely old Echo view.
- DuckDNS (not DuckDuckGo) provides dynamic DNS; nginx terminates HTTPS.
- nginx use_ssl_backend=false when HA backend was plain HTTP on port 80.
- HA trusts the internal nginx proxy; don't trust every public address.
- DuckDNS add-on 2.0.1 supports ipv6: end0 by inspecting host addresses. Dynamic
  address updates make manually freezing the public IPv6 unnecessary.
- HTTPS certificate is for hostname; changing IP does not require a new one.
- IPv6-only public DNS and nonstandard external 8123 were tried for ChatGPT MCP.
  Local success did NOT establish reachability from OpenAI's cloud. No verified
  final cloud-MCP success is established by this chat. Avoid claiming all
  ChatGPT IPv6 or alternate-port behavior is universally unsupported.
- Official MCP then community ha-mcp 8.7.0 / component 2.2.2 were explored.
  Adding another LLM API changed official tool names and could stale caches.
  MCP is optional external control, not the local assistant's speech pipeline.
- ChatGPT Plus is not an API balance. Do not require paid API for local setup.
- A daily thermostat boost window was configured; personal times and targets omitted.
  A Tuya rejection of redundant heat-mode command aborted the original scheduled reset
  action. Fix skips redundant mode change, verifies setpoint, retries <=5 with
  20s waits, posts notification on failure; do not confuse setpoint with room
  temperature or test commands by heating the friend's real equipment.

## Newly discovered current local workspace (`LOCAL`)

The source workspace is NOT a clean shareable repository: root Git has no
commits, many untracked personal files, .giga model/build/runtime material and
possibly private test data. Create a separate sanitized repository; never add
the entire original directory to Git.

- `ipad-home.json` and `ipad-horizon-v1.js`: current candidate dashboard view
  and custom web component; earlier `.before-*` files are history, not defaults.
- `GIGAEDGE.md`: describes later local Vanya implementation on Pi 4 with
  GigaEdge-LLM, custom C Q8 worker, Assist speech, iPad microphone/wake path,
  recipes, reminders, shopping, family calendar and Ring. Needs code corroboration.
- `custom_components/gigaedge/`: manifest name GigaEdge Local, version 1.0.0,
  conversation dependency, no pip requirements in manifest. Includes routing,
  device validation, timers, reminders, shopping, recipes, calendar/questions,
  Ring push and local runtime/model files.
- `worker.c`, `pack.py`, `build.cjs`, `prepare-vosk.py`: model packaging/build
  and speech assets. Inspect licensing and artifacts before choosing what to copy.
- `vanya-lab/`: local LoRA training/evaluation toolchain, route classification,
  rule-based parameter resolution, held-out tests and staging scripts. Read its
  scoped AGENTS.md before modifying that directory; this task need not modify it.
- `01-alexa.md`, `02-comparison.md`, `03-native.md`, `04-telegram.md` include
  design studies/plans; titles and prose alone do not prove deployment.
- Model metadata and prose mention different historical dates and versions.
  Record source metadata honestly rather than forcing everything into the old
  conversation dates. Read current runtime/model hashes and reports.
- `tokens.json` under gigaedge may mean tokenizer vocabulary, NOT automatically
  credentials. Inspect structure without dumping values; use semantic redaction.

## Original follow-up checklist (evidence status now in EVIDENCE.md)

- Exact current Vanya model, deployed route/intent artifact, hashes and license.
- Exact ASR and TTS, wake detection (browser Vosk versus server openWakeWord),
  microphone permission flow, user gesture, HTTPS secure context and iPad limits.
- Actual assistant display name and pipeline selection in dashboard.
- What local code runs on Raspberry versus Mac, whether training is automatic,
  which metrics are measured, and rollback/promotion gates.
- Final dashboard code dependency list and assets; generic per-friend mapping.
- Device/connector matrix: Matter+Thread vs Matter+Wi-Fi, Zigbee, Tuya,
  Samsung SmartThings, Ring, Dreame, Google Calendar, weather and todo.
- Calendar privacy, permissions, timezone and whether ChatGPT calendar connector
  is separate from Home Assistant's Google Calendar integration.
- Source license provenance for models, third-party JS/WASM and custom code.
- Current live versions/integration presence when accessible; never change live
  state while collecting this reference package.

## Initial deliverable requirements (superseded by final clarification below)

Local-only, attractive Git repository. Raw first, then independent structure
review by a subagent. Friend-facing AI Markdown runbook with checkboxes and
explicit inputs/acceptance tests. Dashboard as runnable reference example.
Explain models, routing, training, wake listening, HTTPS/DNS and connection URLs.
Preserve uncertainty and failed paths, but keep them out of the default happy path.

## Итог read-only проверки

HA Core 2026.12.3, GigaEdge loaded; ru pipeline GigaEdge + faster_whisper entity + Silero ru_alexandr. ASR backend model и live weights hashes не установлены. Личные IDs и адреса не экспортировались. См. EVIDENCE.md.

## Коррекции по текущим официальным инструкциям

- В HA 2026.8+ HTTP server/trusted proxies доступны в Settings → System → Network; исторический YAML не является текущим default path. HAOS обычно использует порт 80.
- Нынешняя SmartThings integration требует API plan; старое подключение из истории не является доказательством бесплатности новой установки.
- Старый root GigaEdge baseline отличается от staged agenda10; полный перенос не подменяется извлечённой visual card.

## Окончательное уточнение владельца

Нужны только документы/принципы/источники и задания AI, без переноса точного dashboard/runtime кода. Копирование и параметризация реализации не требуются. Политика исключения любых личных данных сохраняется. Финальная структура отражает это уточнение.

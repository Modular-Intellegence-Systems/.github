# Modular Intellegence Systems

> **Reasoning-first AGI stack.** Мы собираем модульный интеллект, где ядро рассуждает, память хранит опыт, а инструменты исполняют решения — без компромиссов по качеству.

- 🚀 **Mission:** отделить мышление от хранения знаний, чтобы агенты оставались лёгкими, детерминированными и воспроизводимыми.
- 🧠 **Architecture:** Reasoning Core ↔ Memory Brain ↔ Tooling Mesh, управляемые дорожной картой Consciousness Controller.
- 🏁 **Flagship стандарт:** 0 костылей, 0 «быстрых побед», только инженерные практики, которые выдерживают аудит.

## Что мы строим
- **Reasoning Core** — планирование и принятие решений с проверяемыми трассами и golden-тестами.
- **Memory Brain (MindFabric)** — граф-векторное долговременное хранилище опыта, способное подмешивать контекст в real time.
- **Tooling Mesh** — сеть MCP- и HTTP-адаптеров, превращающих решения в действия.
- **CONTEXT/1.2** — общий формат капсул, гарантирующий совместимость между модулями и инфраструктурой партнёров.
- **Consciousness Controller** (roadmap) — управляющий слой, который ставит цели, следит за нагрузкой и удерживает единый курс.

## Flagship требования к инженерии
- **Design:** DDD, Ports & Adapters, Modular Monolith First.
- **Код:** стандарт «0 mocks, 0 fakes, 0 stubs», покрытие ≥85%, видимый cyclone ≤10.
- **Процессы:** `make review` перед каждым merge, документированные ADR, evidence-пакеты в PR.
- **Качество данных:** golden suites, реплики окружений, строгая проверка входов/выходов.

## Активные программы
| Область | Что уже готово | Следующий фокус |
| --- | --- | --- |
| **CONTEXT/1.2** | Спецификация, golden-тесты, CI `goldens.yml`. | Расширение пакета негативных сценариев, публичный Registry. |
| **Memory Brain** | MindFabric с SQLite и OpenAI Vector Store. | Расшаривание в виде облачного сервиса, контроль задержек <150 мс. |
| **Tooling Mesh** | MCP-плагины, HTTP адаптеры. | Каталог действий с SLO и auto-heal playbooks. |
| **Consciousness** | ADR 0001, эксперименты. | MVP контроллера задач, метрики когнитивной нагрузки. |

## Как присоединиться
1. **Прочитай** `AGENTS.md` и roadmap в профильных репозиториях.
2. **Подними окружение:** `make bootstrap` + `make review` → убедись, что golden-тесты зелёные.
3. **Выбери задачу:** issue → короткий design brief → согласование → PR с evidence.
4. **Обсуждение:** GitHub Discussions + еженедельный Flagship sync.

**Контакты:** magraytlinov@gmail.com · Discord/Telegram приглашения выдаём по запросу после короткого intro-call.

## Spotlight
- [`Context`](https://github.com/Modular-Intellegence-Systems/Context) — спецификация и тестовый стек CONTEXT/1.2.
- `Memory Brain` (скоро публично) — MindFabric, интеграции, метрики.
- `Experiments/` — детерминированные прототипы, которые проходят через make review.

## Evidence & отчёты
- ULX Corporate Brief (RU/EN) · Solo Feasibility · Operations Playbooks.
- Roadmap snapshot (ежеквартально) и Flagship metric обзоры (determinism, latency, cost, freshness).
- Все новые релизы сопровождаются changelog + quality digest.

---

Собираем модульный интеллект, который можно аудитировать, масштабировать и доверять. Если разделяешь ценности — присоединяйся и доведи очередной модуль до Flagship уровня.

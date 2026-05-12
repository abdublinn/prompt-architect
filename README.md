# Prompt Architect

> Скил для Claude Code, превращающий «сочинение» промптов в инженерную работу с шаблонами и метриками качества.

Реализует полный конвейер проектирования промптов промышленного уровня: диагностика → уточняющие вопросы → выбор фреймворка → 2–3 варианта → скоринг по 5 критериям.

**English summary:** A Claude Code Skill that runs a 5-step prompt-engineering pipeline (diagnose → ask → recommend → draft → score). Includes 8 frameworks (LangGPT, CO-STAR, CRISPE, RISEN, TIDD-EC, AutoGPT, ReAct, Reflexion), 4 agent design patterns, a quality rubric, and 10 anti-patterns with before/after examples.

---

## Что внутри

```
prompt-architect/
├── SKILL.md                  # Главный файл — 5-шаговый конвейер
└── references/
    ├── templates.md          # 8 фреймворков: LangGPT, CO-STAR, CRISPE, RISEN, TIDD-EC, AutoGPT, ReAct, Universal Agent
    ├── methods.md            # 8 методов: CoT, Few-shot, Role, Self-consistency, Emotional stimuli и др.
    ├── agent-patterns.md     # 4 паттерна агентов + архитектуры (ReAct, RAISE, Reflexion, LATS)
    └── antipatterns.md       # 10 антипаттернов с примерами «до/после» + чеклист ревью
```

## Триггеры

Скил активируется автоматически, когда в запросе встречаются: `промпт`, `prompt`, `system prompt`, `CoT`, `цепочка мышления`, `создай агента`, `prompt engineering`, «напиши инструкцию для ИИ», «сделай промпт для…», «спроектируй агента».

## Установка (Claude Code)

### Способ 1 — клонировать в папку скилов

**Windows (PowerShell):**
```powershell
git clone https://github.com/abdublinn/prompt-architect.git "$env:USERPROFILE\.claude\skills\prompt-architect"
```

**macOS / Linux:**
```bash
git clone https://github.com/abdublinn/prompt-architect.git ~/.claude/skills/prompt-architect
```

После клонирования перезапусти Claude Code — скил подхватится автоматически.

### Способ 2 — скачать ZIP

1. Нажми `Code → Download ZIP` на странице репозитория
2. Распакуй так, чтобы получилась структура `~/.claude/skills/prompt-architect/SKILL.md` (без вложенных папок типа `prompt-architect-main/prompt-architect/`)
3. Перезапусти Claude Code

### Проверка

В Claude Code напиши:
```
/skills
```
В списке должен появиться `prompt-architect`. Триггер: «помоги составить промпт для…» — скил запустит 5-шаговый конвейер.

## Как это работает

Скил **не пишет промпт сразу**. Сначала прогоняет задачу через конвейер:

1. **Диагностика** — тип задачи, глубина, риски, рекомендуемые методы
2. **Вопросы** — 3–7 уточнений: модель, формат вывода, аудитория, ограничения
3. **Стратегии** — 2–4 подходящих фреймворка (RISEN / CO-STAR / LangGPT / TIDD-EC / CRISPE / AutoGPT и др.) с плюсами/минусами
4. **Варианты** — 2–3 готовых промпта: строгий структурированный, гибкий ролевой, многоступенчатый
5. **Скоринг** — оценка каждого варианта по 5 критериям (ясность, специфичность, контекст, полнота, структура) по шкале 0–50

На выходе — рекомендованный вариант с обоснованием и заметками о рисках галлюцинаций.

## Быстрый выбор фреймворка

| Тип задачи | Фреймворк |
|---|---|
| Инструкции, процессы, SOP | **RISEN** |
| Контент, тексты, маркетинг | **CO-STAR** |
| Сложный агент с памятью | **LangGPT Role** |
| Технические задачи | **TIDD-EC** |
| Быстрое прототипирование | **CRISPE** |
| Автономный агент с инструментами | **AutoGPT + Universal Agent** |
| Аналитика, исследование | **LangGPT + CoT** |
| Мультиагентная система | **Universal Agent × N** |

## Оптимизация под модель

| Модель | Рекомендация |
|---|---|
| Claude | XML-теги (`<context>`, `<instructions>`), подробное описание роли |
| GPT-4o / GPT-5 | Markdown-заголовки, нумерованные шаги, явный CoT |
| Gemini | Акцент на задаче, минимум «роли», примеры вывода |
| Llama / локальные | RISEN или CRISPE, короткие промпты, без вложенных структур |

## Источники

Скил синтезирует:

- «Агенты искусственного интеллекта: Руководство по разработке» (Юньчжун Цзяншу и др.) — главы про структурированные промпты, паттерны агентов, разработку SOP
- Anthropic Prompt Engineering Guide
- LangGPT, CO-STAR, CRISPE, RISEN, TIDD-EC — открытые шаблоны сообщества
- ReAct (Yao et al., 2022), Reflexion (Shinn et al., 2023), LATS (Zhou et al., 2023)
- Собственный SuperPrompt Architect — 5-шаговый конвейер

## Лицензия

MIT — см. [LICENSE](LICENSE). Используй, форкай, адаптируй под свои нужды.

## Автор

[@abdublinn](https://github.com/abdublinn) — Александр Дублин, бизнес-аналитик и SAP-консультант.

Если скил пригодился — ⭐ репозиторию или напиши, как ты его применил.

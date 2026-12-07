# Team Product — Voice Family

Команда отвечает за продукты Voice Family и продуктовую линейку: что делаем, для кого, в каком порядке и как проверяем, что это работает. Владелец — Денис. С командой Денис общается через **тимлида**.

## Состав

| Сессия в Claude Code | Роль | Файл роли |
|---|---|---|
| Team leader Product | Тимлид продукта: линейка, приоритеты, решения, связь с Денисом и другими командами | `roles/00-team-leader.md` |
| Product — аналитик и исследователь | Исследования, данные, интервью, опросы, метрики пилота, конкуренты | `roles/01-analyst-researcher.md` |
| Product — UX/UI дизайнер | Экраны и пути студента, педагога, нового человека; тексты интерфейса | `roles/02-ux-designer.md` |
| Product — методист по вокалу | Безопасность голоса, домашка, библиотека упражнений, шаблоны обратной связи | `roles/03-vocal-methodologist.md` |
| Product — технический архитектор | Приложение voicefamily-app, n8n, vf-cutter: спецификации, оценки, ревью | `roles/04-tech-architect.md` |

Правила работы — `OPERATING-RULES.md`. Продуктовая линейка — `PRODUCT-LINE.md`.

## Откуда команда берёт знания (читать в этом порядке)

1. `reports/00-research-summary.md` — что дали все исследования.
2. `reports/00-app-overview.md` — приложение: что работает, экраны, архитектура, риски.
3. `reports/voice-family-product-plan.md` — план продукта v1.1 и раздел 12 «Ответы владельца».
4. `reports/voice-family-backlog.csv` — бэклог VF-001…VF-097.
5. `pilot-kit/` — материалы пилота (памятка педагога, тексты, runbook, исследования, юрист).
6. Остальные `reports/*` — по необходимости; `prompts/` — промты для повторных исследований; `tools/` — сбор данных (Reddit RSS, Google Play, подсказки Google).

Код: `main.py` (vf-cutter, нарезка клипов), репозиторий `voicefamilyschool-prog/voicefamily-app` (мобильное приложение Expo + сервер FastAPI).

## Общая доска команды

Страница в Notion «Team Product — доска» (ссылка — у тимлида). Там: задачи участникам, журнал решений, канал с Team IG и Team Web. Сессии команды в облаке не могут писать друг другу напрямую, поэтому всё общее — через доску.

## Сессии команды (созданы 2026-12-07, тег `team-product`)

| Роль | ID сессии |
|---|---|
| Team leader Product | `session_011Mb9YEdhS6Lrz2AJfVeoPc` |
| Product — аналитик и исследователь | `session_011Mb9YBGrEQvGfWpi6jipKy` |
| Product — UX/UI дизайнер | `session_011Mb9YBqH7n58kexhwexeAk` |
| Product — методист по вокалу | `session_011Mb9YEQJnTut2QCDngwDEc` |
| Product — технический архитектор | `session_011Mb9YE6gNWa5ij1qUkKBAX` |

Доска: https://app.notion.com/p/42f3efde6b2981adaac5d284f592312c

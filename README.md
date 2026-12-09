# fbm — fly by metrics

We build products for social media data: MAX analytics, creator discovery,
audience research, APIs and integrations for AI clients.
**ООО «ФБМ Аналитикс»** is an accredited Russian IT company.

[![Website](https://img.shields.io/badge/Website-fbmdata.ru-4830E6)](https://fbmdata.ru)
[![MaxStat](https://img.shields.io/badge/MAX_analytics-MaxStat-4830E6)](https://maxstat.ru)
[![Telegram](https://img.shields.io/badge/Telegram-@fbmdata-26A5E4)](https://t.me/fbmdata)
[![MAX](https://img.shields.io/badge/MAX-@fbm-000000)](https://max.ru/fbm)

## Products

| Product | What it does |
| --- | --- |
| [MaxStat](https://maxstat.ru) | Search and analyze MAX channels and posts through the website, API and MCP. Set up monitoring in the dashboard. |
| [Persona](https://fbmpersona.ru/home) | Find creators, channels and communities from a brief and a description of your target audience. |
| [fbm API](https://fbmapi.ru) | Structured social media data for research, reports and custom applications. |
| [fbm HUB](https://fbmhub.ru) | Client workspace for fbm API: service access, API keys, usage and documentation. |
| [Портрет](https://fbmapi.social/) | Estimate the audience of a creator, channel or community from its link and public data. |
| [OnLookBot](https://onlookbot.ru) | Publication screenshots, screencasts and social media metrics. **Project paused.** |

## MaxStat and MCP

Find channels and posts, compare audience growth, views, reactions and publishing
activity, and trace forwards.

[MaxStat MCP](https://github.com/fbmdata/maxstat-mcp) connects Codex, Claude Code,
Cursor, Gemini CLI and other AI clients to MaxStat. Its **15 tools** return channel
and post details, audience and engagement histories, forwards, the API plan,
credit balance and usage history. You can also add a public or invite-only
MAX channel to the data collection queue.

The repository contains plugins, skills and client settings. The MCP server runs
on MaxStat. MaxStat is listed in the
[Yandex AI Studio MCP Hub templates](https://aistudio.yandex.ru/ru/docs/ai-studio/concepts/mcp-hub/templates#maxstat).

[Get an API token](https://maxstat.ru/dashboard/api) ·
[Setup and tools](https://github.com/fbmdata/maxstat-mcp#english) ·
[Current index totals](https://github.com/fbmdata/maxstat-mcp#размер-индекса).

### Monitoring and notifications

Create a rule under [Monitoring](https://maxstat.ru/dashboard/monitoring).
Add a recipient under [Notifications](https://maxstat.ru/dashboard/notifications)
and select it in the rule. MaxStat sends matching events to MAX, Telegram or a
public HTTPS webhook. Monitoring requires an active paid plan.
API and MCP cannot manage monitoring rules or recipients.

## Engineering

We build data collection systems, APIs, MCP integrations, dashboards and reports.
We work with ClickHouse and PostgreSQL, connect BI and CRM systems, and deploy
solutions in customer infrastructure.

We are improving Persona search, extending MaxStat channel analytics and
expanding the fbm API client workspace.

## По-русски

fbm (fly by metrics) создаёт продукты для работы с данными социальных медиа:
аналитики MAX, поиска авторов, исследования аудитории, API и интеграций с
AI-агентами. **ООО «ФБМ Аналитикс»** — аккредитованная российская ИТ-компания.

### Продукты

| Продукт | Что делает |
| --- | --- |
| [MaxStat](https://maxstat.ru) | Поиск и аналитика каналов и публикаций MAX через сайт, API и MCP. Мониторинг настраивается в кабинете. |
| [Persona](https://fbmpersona.ru/home) | Поиск авторов, каналов и сообществ по брифу и описанию целевой аудитории. |
| [fbm API](https://fbmapi.ru) | Данные социальных медиа для исследований, отчётов и собственных приложений. |
| [fbm HUB](https://fbmhub.ru) | Кабинет клиентов fbm API: доступные сервисы, API-ключи, расход и документация. |
| [Портрет](https://fbmapi.social/) | Оценка аудитории автора, канала или сообщества по ссылке и публичным данным. |
| [OnLookBot](https://onlookbot.ru) | Скриншоты, скринкасты и метрики публикаций. **Проект на паузе.** |

### MaxStat и MCP

Ищите каналы и публикации, сравнивайте рост аудитории, просмотры, реакции и
активность, находите пересылки.

[MaxStat MCP](https://github.com/fbmdata/maxstat-mcp) подключает Codex, Claude Code,
Cursor, Gemini CLI и другие AI-клиенты к MaxStat. **15 инструментов** возвращают
карточки каналов и публикаций, историю аудитории, просмотров и реакций, пересылки,
тариф API, остаток кредитов и историю списаний. Публичный или доступный по
приглашению канал MAX можно добавить в очередь сбора данных.

В репозитории — плагины, навыки и настройки подключения.
MCP-сервер работает на MaxStat.
MaxStat включён в [шаблоны MCP Hub Yandex AI Studio](https://aistudio.yandex.ru/ru/docs/ai-studio/concepts/mcp-hub/templates#maxstat).

[Получить API-токен](https://maxstat.ru/dashboard/api) ·
[Подключение](https://github.com/fbmdata/maxstat-mcp#быстрый-старт) ·
[Актуальные размеры индекса](https://github.com/fbmdata/maxstat-mcp#размер-индекса).

#### Мониторинг и уведомления

Создайте правило в разделе [«Мониторинг»](https://maxstat.ru/dashboard/monitoring).
Добавьте получателя в разделе [«Уведомления»](https://maxstat.ru/dashboard/notifications)
и выберите его в правиле. MaxStat отправляет подходящие события в MAX, Telegram
или на публичный HTTPS-вебхук. Для мониторинга нужен действующий платный тариф.
Управление правилами и получателями через API или MCP недоступно.

### Разработка и интеграции

Создаём системы сбора данных, API, MCP-интеграции, дашборды и отчёты.
Работаем с ClickHouse и PostgreSQL, подключаем BI и CRM, разворачиваем решения
в инфраструктуре заказчика.

Развиваем поиск Persona, аналитику каналов MaxStat и кабинет клиентов fbm API.

## Contact / Контакты

- Website: [fbmdata.ru](https://fbmdata.ru)
- Email: [info@fbmdata.ru](mailto:info@fbmdata.ru)
- Press: [pr@fbmdata.ru](mailto:pr@fbmdata.ru)
- Telegram: [@fbmdata](https://t.me/fbmdata)
- MAX: [@fbm](https://max.ru/fbm)

**Legal name / Юридическое название:** ООО «ФБМ Аналитикс»

**ИНН:** 9704231353 · **ОГРН:** 1237700900216

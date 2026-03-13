# IA-21 AI Sales Agent

> AI-агент автоматизации продаж для CRM Bitrix24 — маршрутизация лидов, первое касание, дожим сделок.

## Контекст

Проект IA-21 — внутренняя разработка Департамента управления проектами (PMO) компании Azurite Logistics.
Цель: заменить внешнего подрядчика (КП на 2,920,000 тг) собственным решением на базе существующей AI-инфраструктуры.

**Экономия:** ~4,660,000 тг/год по сравнению с подрядчиком.

## Архитектура

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Каналы     │     │   n8n       │     │  Bitrix24   │
│             │     │  Workflows  │     │    CRM      │
│ ▪ WhatsApp  │────▶│             │────▶│             │
│ ▪ Telegram  │     │ ▪ Router    │     │ ▪ Лиды      │
│ ▪ Email     │     │ ▪ Qualifier │     │ ▪ Сделки    │
│ ▪ Web Form  │     │ ▪ Follow-up │     │ ▪ Задачи    │
└─────────────┘     │ ▪ Analytics │     │ ▪ Воронки   │
                    └──────┬──────┘     └─────────────┘
                           │
                    ┌──────▼──────┐
                    │  Claude AI  │
                    │   (LLM)    │
                    │             │
                    │ ▪ Промпты   │
                    │ ▪ Диалоги   │
                    │ ▪ Квалиф.   │
                    └─────────────┘
```

## Модули MVP

| # | Модуль | Описание | Статус |
|---|--------|----------|--------|
| 1 | **Lead Router** | Маршрутизация лидов по UTM/источнику → воронка Б24 | Планируется |
| 2 | **First Touch Agent** | AI-бот первого касания через WhatsApp/Telegram/Email | Планируется |
| 3 | **Deal Follow-up** | Дожим зависших сделок (>24ч без движения) | Планируется |
| 4 | **Deal Mover** | Перемещение сделки по воронке + задача менеджеру | Планируется |
| 5 | **Multilingual** | Русский + английский (авто-определение) | Планируется |
| 6 | **Analytics Dashboard** | Статистика лидов, конверсии, активность агента | Планируется |

## Технологический стек

| Компонент | Технология | Статус |
|-----------|-----------|--------|
| LLM | Claude (Anthropic) | Есть (MAX подписка) |
| Оркестрация | n8n (self-hosted) | Есть (172.16.29.4) |
| CRM | Bitrix24 (коробочная) | Есть (crm.azuritelogistics.com) |
| Telegram | Bot API + long polling | Есть (telegram_agent.py) |
| Email | MS Graph API (Outlook) | Есть (outlook_client.py) |
| WhatsApp | Wazzup / GreenAPI | **Нужно подключить** |
| Web Forms | Bitrix24 CRM-формы | Есть |
| Мониторинг | n8n + Supabase | Есть |

## Стоимость (наш вариант vs подрядчик)

| Параметр | Подрядчик (Marketing Gid) | Мы (Claude + n8n) |
|----------|--------------------------|-------------------|
| MVP разработка | 2,920,000 тг | 0 тг |
| Внутренние ресурсы | 988,654 тг | ~200,000 тг (2-3 нед.) |
| Ежемесячно | ~240,000 тг | ~65,000 тг |
| За первый год | ~7,088,654 тг | ~780,000 тг |
| LLM | YandexGPT (слабый) | Claude (топ) |
| Vendor lock-in | Да | Нет |
| Контроль | Зависимость | Полный |

## Структура репозитория

```
├── README.md                    # Этот файл
├── CLAUDE.md                    # Инструкции для Claude Code
├── docs/
│   ├── analysis/
│   │   ├── kp_risk_analysis.md  # Анализ рисков КП подрядчика
│   │   ├── mvp_specification.md # Спецификация нашего MVP
│   │   └── vendor_comparison.md # Сравнение подрядчиков (из Excel)
│   ├── architecture/
│   │   └── system_design.md     # Архитектура решения
│   └── prompts/
│       ├── first_touch.md       # Промпт первого касания
│       ├── follow_up.md         # Промпт дожима
│       └── qualifier.md         # Промпт квалификации лида
├── workflows/
│   ├── lead_router.json         # n8n: маршрутизация лидов
│   ├── first_touch.json         # n8n: первое касание
│   ├── deal_followup.json       # n8n: дожим сделок
│   └── analytics.json           # n8n: аналитика
├── scripts/
│   ├── whatsapp_client.py       # WhatsApp Business API клиент
│   └── crm_lead_handler.py      # Обработчик лидов Б24
└── data/
    └── funnel_config.json       # Конфигурация воронок и маршрутов
```

## Быстрый старт

```bash
git clone https://github.com/konarov-lab/IA-21-AI-Sales-Agent.git
cd IA-21-AI-Sales-Agent
# Дальнейшие инструкции по мере разработки
```

## Связанные проекты

- [Claude-AI-Project-manager](https://github.com/konarov-lab/Claude-AI-Project-manager) — PMO Knowledge Base (основная база)
- [azurite-mcp-n8n](https://github.com/konarov-lab/azurite-mcp-n8n) — MCP-сервер для n8n

## Лицензия

Внутренний проект Azurite Logistics. Все права защищены.

# CLAUDE.md — IA-21 AI Sales Agent

## Контекст

AI-агент автоматизации продаж для CRM Bitrix24 компании Azurite Logistics (AZL).
Маршрутизация лидов, первое касание, дожим сделок через WhatsApp/Telegram/Email.

**Руководитель:** Бакытжан Конаров (PMO Director)
**Язык общения:** русский

## Стек

| Компонент | Технология |
|-----------|-----------|
| LLM | Claude (Anthropic) |
| Оркестрация | n8n (self-hosted, 172.16.29.4) |
| CRM | Bitrix24 коробочная (crm.azuritelogistics.com) |
| WhatsApp | Wazzup / GreenAPI |
| Telegram | Bot API |
| Email | MS Graph API (Outlook) |

## Связанные проекты

- **PMO Knowledge Base:** `C:\Users\bakytzhan.konarov\Documents\GitHub\.Claude_AI_Project_manager`
  - `scripts/b24_client.py` — Битрикс24 CLI (используем как базу для CRM-интеграции)
  - `scripts/outlook_client.py` — Email интеграция
  - `scripts/teams_client.py` — Teams интеграция
  - `scripts/telegram_agent.py` — Telegram bot (основа для Sales Bot)
  - `scripts/n8n_*.json` — n8n workflow шаблоны

## Ключевые файлы

| Файл | Назначение |
|------|-----------|
| `docs/analysis/kp_risk_analysis.md` | Анализ рисков КП подрядчика |
| `docs/analysis/mvp_specification.md` | Спецификация нашего MVP |
| `docs/analysis/vendor_comparison.md` | Сравнение 7 подрядчиков |
| `docs/prompts/first_touch.md` | Промпт первого касания |
| `docs/prompts/follow_up.md` | Промпт дожима сделок |
| `workflows/*.json` | n8n workflows |

## Б24 CRM API

```bash
# Основные методы для проекта
crm.lead.add          # Создание лида
crm.lead.update       # Обновление лида
crm.deal.add          # Создание сделки
crm.deal.update       # Обновление сделки (стадия, поля)
crm.deal.list         # Список сделок (фильтр по стадии, дате)
crm.lead.fields       # Поля лида
crm.deal.fields       # Поля сделки
crm.status.list       # Справочник стадий воронки
tasks.task.add        # Задача менеджеру
```

## Правила разработки

- Промпты для AI-агента: русский + английский варианты
- n8n workflows: JSON формат, совместимость с n8n v1.60+
- WhatsApp: через Wazzup API или GreenAPI (выбрать при подключении)
- Все секреты в `.env` (gitignored)
- Стиль бота: имитация живого менеджера, без роботизированности

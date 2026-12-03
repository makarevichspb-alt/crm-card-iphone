# Проект-шаблон: Веб-визитка + iPhone PWA CRM («НАШЕ АГЕНТСТВО»)

Готовый комплект для развёртывания экосистемы риэлтора на **iPhone** под единым корпоративным доменом `.ru` (без App Store, без Mac и без 7-дневных переподписей).

## Состав проекта
* `web-card/` — автономная веб-визитка / Telegram Mini App (Black & Gold) + `worker/lead-proxy-worker.js` (защищённый Cloudflare Worker прокси).
* `iphone-crm/` — iPhone PWA CRM (4 вкладки: Клиенты, Скрипты, Ипотека 2026, Визитка; офлайн Service Worker, PIN-код на вход, JSON-бэкап, Excel `.csv`, PDF-расчёт).
* `ПРОМПТ_IPHONE.md` — мастер-промпт для запуска нового риэлтора команды на iPhone за 1 чат.

## Архитектура на домене `.ru`
* Визитка риэлтора: `https://<slug>.<ваш-домен>.ru` (или `https://<ваш-домен>.ru/<slug>`)
* iPhone CRM риэлтора: `https://crm-<slug>.<ваш-домен>.ru` (или `https://<ваш-домен>.ru/crm/<slug>`) — ставится через Safari → «Поделиться» → «На экран „Домой“».
* Прокси-воркер заявок: `https://<slug>-lead-proxy.<subdomain>.workers.dev` (или `https://api.<ваш-домен>.ru`).

# Мастер-промпт: Веб-визитка + iPhone PWA CRM (на домене `.ru`)

Инструкция: скопируйте блок ниже в новый чат, заполните анкету риэлтора, прикрепите портретное фото и отправьте.

---

Создай под ключ защищённую экосистему для риэлтора нашей команды на **iPhone** (Веб-визитка / Telegram Mini App + Cloudflare Worker прокси + iPhone PWA CRM на корпоративном домене `.ru`) в едином стиле Black & Gold.

РАБОТАЙ МАКСИМАЛЬНО АВТОНОМНО:
- Сам придумай латинский `slug`, уникальный канал автосинхронизации `ntfy.sh`, имя Cloudflare Worker (`<slug>-lead-proxy`) и рабочие папки.
- Эталонные исходники бери из `E:\проэкты Антигравити\crm-card-iphone\web-card` и `E:\проэкты Антигравити\crm-card-iphone\iphone-crm`.
- **БЕЗОПАСНОСТЬ ОБЯЗАТЕЛЬНА:** в открытом `web-card/config.js` указывай ТОЛЬКО `leadProxyUrl`. Поля `telegramBotToken`, `telegramChatId` и `crmSyncTopic` должны быть пустыми `""`. Все секреты хранятся строго в зашифрованных **Secrets** Cloudflare Worker.

1. АНКЕТА НОВОГО РИЭЛТОРА (ЗАПОЛНИТЬ ТОЛЬКО ЭТО):
- Корпоративный домен `.ru`: [например: nashe-spb.ru]
- Имя и фамилия: [Имя Фамилия]
- Должность / география: [Эксперт по недвижимости • Все города России]
- Регион / филиал: [Филиал: Санкт-Петербург, ЛО и все города России]
- Телефон: [+7 9XX XXX XX XX]
- Email: [email@example.com]
- Telegram: [@username]
- WhatsApp ссылка: [https://wa.me/79XXXXXXXXX]
- MAX ссылка: [https://max.ru/u/...]
- Telegram-бот: [@bot_username] | Токен: [ТОКЕН_ОТ_BOTFATHER] | Chat ID риэлтора: [CHAT_ID]
- Портрет риэлтора: [прикреплено к этому сообщению]

2. АВТОМАТИЧЕСКИЙ ПАЙПЛАЙН:

ШАГ 1 — Защищённый Cloudflare Worker (`<slug>-lead-proxy`):
- Возьми `web-card/worker/lead-proxy-worker.js`, задеплой Worker в Cloudflare, добавь зашифрованные **Secrets**: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `NTFY_TOPIC` (+ `ALLOWED_ORIGINS` с доменом визитки).
- Проверь `GET` (`status: "ready"`) и тестовый `POST` (`telegram: true, ntfy: true`).

ШАГ 2 — Веб-визитка / Telegram Mini App:
- Обрежь фото в портрет + создай обложку `640x360 px` для `@BotFather`.
- В `web-card/config.js` пропиши контакты риэлтора и `leadProxyUrl`, оставив поля секретов пустыми `""`.
- Опубликуй на домене `.ru`: `https://<slug>.<домен>.ru` (или `https://<домен>.ru/<slug>`).

ШАГ 3 — iPhone PWA CRM (`iphone-crm`):
- Обнови `iphone-crm/config.js` (контакты риэлтора, красивые ссылки на визитку на `.ru`, новый `ntfyTopic`), `manifest.json` (`short_name: "CRM <Имя>"`) и `index.html` (`apple-mobile-web-app-title`).
- Опубликуй на домене `.ru`: `https://crm-<slug>.<домен>.ru` (или `https://<домен>.ru/crm/<slug>`).
- Проверь 0 ошибок JS и автоимпорт тестовой заявки в CRM.

ШАГ 4 — Итоговый отчёт:
- Выдай ссылку визитки на `.ru`, ссылку iPhone CRM на `.ru` (+ памятку установки в Safari «На экран Домой» и включения PIN-кода), прямую ссылку `https://t.me/<bot>/card`, URL Cloudflare Worker и инструкцию для `@BotFather` (`/newapp`).

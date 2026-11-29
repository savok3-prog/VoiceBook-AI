# VoiceBook AI

Веб-сервис для превращения текстов и видео в аудиокниги с помощью ИИ-озвучки.

**Живой демо:** откройте `index.html` или задеплойте на Vercel/Netlify/GitHub Pages.

## Возможности (текущая версия)

- Озвучка текста прямо в браузере (Web Speech API)
- Загрузка видео и файлов (TXT, MD, EPUB, PDF) — демо-режим
- Freemium: 15 000 символов/день бесплатно
- Премиум-тариф 499 ₽/мес с интерфейсом всех способов оплаты
- Адаптивный тёмный UI

## Платежи (интерфейс готов)

В модальном окне Премиум предусмотрены:
- **Stripe** (карты, Apple Pay, Google Pay)
- **PayPal**
- **ЮKassa** (СБП, карты РФ)
- **Crypto** (USDT, BTC, ETH, USDC — через NOWPayments / Coinbase Commerce / Stripe Stablecoin)
- **CloudPayments**
- **Robokassa**

В демо любой способ мгновенно активирует премиум (localStorage). В продакшене замените `pay()` на реальные Checkout-ссылки / SDK.

## Как запустить локально

Просто откройте `index.html` в браузере или:

```bash
npx serve .
```

## Следующие шаги для продакшена

1. **TTS**
   - Локальный: [Kokoro.js](https://github.com/hexgrad/kokoro) + Transformers.js / ONNX Runtime Web
   - Облачный: ElevenLabs, OpenAI TTS, Azure Neural, Google Cloud TTS
2. **Видео**
   - `ffmpeg.wasm` или API (FFmpeg Micro, Shotstack) для извлечения/наложения аудио
3. **Парсинг книг**
   - EPUB: epub.js
   - PDF: pdf.js
4. **Бэкенд**
   - Next.js / SvelteKit + база (Supabase / PlanetScale) для пользователей и подписок
5. **Платежи**
   - Stripe Billing + Customer Portal
   - PayPal Subscriptions
   - ЮKassa / CloudPayments для РФ
   - Crypto: NOWPayments, Coinbase Commerce или Stripe Stablecoins

## Лицензия

MIT — используйте свободно.

---

Сделано для проекта по запросу пользователя. Репозиторий: https://github.com/savok3-prog/VoiceBook-AI

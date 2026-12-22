# Zapret V2 — обход DPI для Windows 10 и Windows 11

**Zapret V2** (автор: [trofimchevv](https://github.com/trofimchevv)) — бесплатная панель управления обходом DPI (Deep Packet Inspection) для Windows 10 и Windows 11. Помогает, когда Discord, YouTube, Roblox, Telegram, Spotify, ChatGPT, Instagram, Facebook, WhatsApp или TikTok не открываются, тормозят или работают частично на российских провайдерах.

[![Скачать Zapret-Setup.exe](https://img.shields.io/badge/Скачать-Zapret--Setup.exe-2ea44f?style=for-the-badge&logo=windows)](https://github.com/trofimchevv/zapret/releases/latest/download/Zapret-Setup.exe)
[![Последний релиз](https://img.shields.io/github/v/release/trofimchevv/zapret?style=for-the-badge&label=Версия)](https://github.com/trofimchevv/zapret/releases/latest)

## Скачать Zapret для Windows

👉 **Актуальная версия:** [Zapret-Setup.exe (последний релиз)](https://github.com/trofimchevv/zapret/releases/latest/download/Zapret-Setup.exe)

1. Нажмите кнопку **Zapret-Setup.exe** — скачается установщик.
2. Запустите его. Если Windows покажет SmartScreen: **«Подробнее» → «Выполнить всё равно»**.
3. Установщик сам поставит Zapret в `D:\zapret` (если диска D нет — в `C:\zapret`), создаст службу и запустит панель. Права администратора нужны один раз.
4. Дальше панель обновляется сама — новые версии Zapret V2 приходят автоматически.

> **Требования:** Windows 10 (x64) или Windows 11, PowerShell 5.1 (встроен в Windows), права администратора для установки службы.

## Возможности Zapret V2

- **Обход DPI одной кнопкой** — включение и выключение обхода, выбор стратегии (general / ALT / SIMPLE FAKE и другие), перезапуск службы.
- **Проверка соединения** — Discord, YouTube, Google, Discord Media, Keepalive: пинг, доступность сайтов, диагностика сети.
- **Разблокировка сервисов по отдельности** — Instagram, Facebook, WhatsApp, TikTok, **Spotify**, **ChatGPT**, **Telegram** (включая `t.me`, веб-версию и клиент на ПК).
- **Свой сервер (туннель xray)** — добавление собственных VLESS / VMess / Trojan / Shadowsocks / Hysteria / JSON-конфигов, списков серверов из панели, выбор основного сервера, выбор сервисов, которые идут через туннель.
- **Telegram через туннель** — маршрутизация доменов Telegram, клиента на ПК и подсетей дата-центров через собственный сервер.
- **Spotify в Discord** — список серверов и Spotify в Discord, блокировка рекламы и трекеров Spotify.
- **Roblox** — отдельный обход DPI для Roblox и его CDN (модели, скины, картинки), чтобы Roblox не зависал на загрузке.
- **Менеджер сайтов** — добавление своих доменов в обход DPI.
- **DNS-менеджер** — выбор публичного DNS (Cloudflare, Google, Quad9, AdGuard, ControlD, NextDNS и др.), авто-выбор и проверка DNS для Roblox/VK.
- **Редактор hosts**, очистка кэша Discord, диагностика сети, глубокий отчёт с логами и отправка отчёта владельцу.
- **Тёмный интерфейс**, живые обои, компактный режим и значок в трее.
- **Автообновление** с проверкой SHA-256. При обновлении ярлык на рабочем столе создаётся только по галочке в окне обновления.

## Скриншоты

Скриншоты интерфейса и новости версий — в разделе [Releases](https://github.com/trofimchevv/zapret/releases) и на странице проекта: [trofimchevv.github.io/zapret](https://trofimchevv.github.io/zapret/).

## Установка и обновление

- Установщик: `Zapret-Setup.exe` (тихая установка/обновление в `D:\zapret` или `C:\zapret`).
- Манифест автообновления: [update.json](https://github.com/trofimchevv/zapret/releases/latest/download/update.json).
- Панель проверяет обновления при запуске и периодически в фоне; установка идёт без консольных окон.
- Настройки, списки доменов, серверы и подписки при обновлении сохраняются.

## Частые вопросы (FAQ)

**Почему Discord не работает / лагает голос?**
Включите обход в панели Zapret V2 и нажмите «Проверить» — панель покажет доступность Discord и Discord Media.

**YouTube не грузит видео или тормозит?**
Выберите рабочую стратегию в разделе «Стратегия обхода» и примените её. В центре управления есть профиль YouTube WS для проблемных провайдеров.

**Roblox не грузит скины, модели или картинки?**
Zapret V2 добавляет CDN Roblox в обход DPI отдельным списком и исключает Roblox из QUIC-фейка, чтобы HTTP/3 не ломал загрузку ассетов. Проверьте DNS в панели: подойдут Quad9, ControlD или DNS.SB.

**Telegram не открывается, не работают ссылки t.me или веб-версия?**
Включите сервис **Telegram** в секретной панели и добавьте свой сервер в разделе «Свой сервер» — домены Telegram, клиент и подсети пойдут через туннель.

**Spotify: реклама и карточка «Listening to Spotify» в Discord**
В секретной панели есть кнопки «Spotify в Discord» и «Реклама Spotify: блок». Для карточки в Discord включите демонстрацию активности в Discord и активность прослушивания в Spotify.

**Почему при обновлении больше не появляется ярлык Zapret?**
Новые версии не создают ярлыки и не закрепляют панель задач при обновлении. Если ярлык нужен — отметьте галочку «Создать ярлык Zapret на рабочем столе» в окне обновления.

**Zapret безопасен? Это вирус?**
Zapret V2 — открытая панель на PowerShell/WinForms для Windows, которая управляет службой обхода DPI `zapret` (winws2/WinDivert). Серверная часть обновлений проверяет подписи и лимиты запросов, панель не доверяет клиентским данным. Антивирус иногда ругается на WinDivert/winws — это стандартный компонент обхода DPI.

## По-английски / English summary

**Zapret V2** is a free GUI control panel for Zapret DPI bypass on Windows 10 and Windows 11. It helps with Discord, YouTube, Roblox, Telegram, Spotify, ChatGPT, Instagram, TikTok and other services blocked or throttled by DPI. Features: one-click bypass, strategy selection, built-in xray tunnel (VLESS/VMess/Trojan/Hysteria), Telegram routing, Roblox CDN fix, Spotify Discord activity, Spotify ads blocking, DNS manager and auto-update.

## Ссылки

- [Релизы и скачать Zapret-Setup.exe](https://github.com/trofimchevv/zapret/releases)
- [Страница проекта (GitHub Pages)](https://trofimchevv.github.io/zapret/)
- [Сообщить об ошибке](https://github.com/trofimchevv/zapret/issues)
- Автор: trofimchevv

**Ключевые слова:** Zapret, Zapret V2, обход DPI, DPI bypass, Zapret скачать, Zapret для Windows 10, Zapret для Windows 11, Discord, YouTube, Roblox, Telegram, Spotify, ChatGPT, обход блокировок, winws2, WinDivert, xray, туннель, свой сервер, Россия, провайдер.

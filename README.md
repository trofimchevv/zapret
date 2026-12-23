# Zapret V2 — обход DPI для Windows 10 и Windows 11

**Zapret V2** (автор: [trofimchevv](https://github.com/trofimchevv)) — панель управления обходом DPI (Deep Packet Inspection) для Windows 10 и Windows 11. Помогает, когда Discord, YouTube, Roblox, Telegram, Spotify, ChatGPT, Instagram, Facebook, WhatsApp или TikTok не открываются, тормозят или работают частично на российских провайдерах. Базовый обход DPI бесплатный; расширенные функции открываются по коду активации (коды в основном платные).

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
- **Telegram через туннель** — маршрутизация доменов Telegram, клиента на ПК и подсетей дата-центров через собственный сервер.
- **Spotify в Discord** — проверка доменов Spotify через туннель/прокси и автоперезапуск Spotify, если он автозапустился раньше Discord (чтобы карточка «Listening to Spotify» появлялась). Блокировка рекламы Spotify: 38 доменов (видео-реклама, баннеры, трекеры) в hosts и в правиле block туннеля.
- **Roblox** — отдельный обход DPI для Roblox и его CDN (модели, скины, картинки), чтобы Roblox не зависал на загрузке. Через свой сервер (Premium) модели, скины и текстуры можно пустить через туннель — переключатель «Roblox через сервер» в окне «СЕРВЕР».
- **Менеджер сайтов** — добавление своих доменов в обход DPI.
- **Инструменты (окно «СЕРВИС»)** — автоподбор стратегии с реальной проверкой YouTube, Discord, Telegram и Roblox (запасная стратегия для автопереключения при сбоях), аварийный рубильник «Вернуть интернет», проверка сайта по этапам, DoH/DoT и проверка утечек DNS, отключение IPv6, блокировка QUIC/HTTP3, профили сети с автопереключением, бэкап/восстановление и починка файлов, поиск конфликтов, живой лог, обмен конфигом кодом без секретов, мастер первого запуска и portable-копия.
- **DNS-менеджер** — выбор публичного DNS (Cloudflare, Google, Quad9, AdGuard, ControlD, NextDNS и др.), авто-выбор и проверка DNS для Roblox/VK.
- **Редактор hosts**, очистка кэша Discord, диагностика сети, глубокий отчёт с логами и отправка отчёта владельцу.
- **Тёмный интерфейс**, живые обои, компактный режим и значок в трее.
- **Автообновление** с проверкой SHA-256. При обновлении ярлык на рабочем столе создаётся только по галочке в окне обновления.
- **Принудительное обновление с админки** — владелец может одной кнопкой обновить Zapret на всех устройствах (устройства сами проверяют официальный установщик на GitHub по SHA-256).

## Бесплатно и премиум-функции

Базовые возможности Zapret V2 доступны всем и бесплатно: обход DPI одной кнопкой, выбор стратегии, проверка соединения, Roblox, редактор hosts, диагностика, автообновление и принудительное обновление.

Расширенные функции **Premium** открываются по коду активации: при первом использовании Premium-функции панель попросит пароль или код. **Коды в основном платные.**

Премиум-функции (по коду):
- **Свой сервер (xray-туннель)** — VLESS / VMess / Trojan / Shadowsocks / Hysteria, подписки, JSON-конфиги и серверы из панели (окно «СЕРВЕР»).
- **Telegram через туннель** — домены, клиент на ПК и подсети дата-центров.
- **Roblox через сервер** — домены Roblox и CDN (модели, скины, текстуры) идут через туннель, пока он включён; переключатель «Roblox через сервер» в окне «СЕРВЕР».
- **Spotify-функции** — «Spotify в Discord» и блокировка рекламы/трекеров Spotify в приложении (окно «СЕРВЕР»).
- **Сервисы** — Instagram, Facebook, WhatsApp, TikTok, ChatGPT, Telegram (блок «Разблокировка» в окне «СЕРВЕР»).
- **DNS, режим приложений и менеджер сайтов** — выбор DNS-сервера, обход только для выбранных программ, свой список сайтов (окно «СЕРВИС»).
- **Приоритетная поддержка и обновления**, доступ к серверам из панели.

Связь по коду активации и оплате — Telegram [@trofimchevv](https://t.me/trofimchevv).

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
Zapret V2 добавляет CDN Roblox в обход DPI отдельным списком и исключает Roblox из QUIC-фейка, чтобы HTTP/3 не ломал загрузку ассетов. Проверьте DNS в панели: подойдут Quad9, ControlD или DNS.SB. Если включён туннель, включите переключатель «Roblox через сервер» в окне «СЕРВЕР» — модели, скины и текстуры пойдут через ваш сервер.

**Telegram не открывается, не работают ссылки t.me или веб-версия?**
Включите сервис **Telegram** в окне «СЕРВЕР» (блок «Разблокировка») и добавьте свой сервер там же — домены Telegram, клиент и подсети пойдут через туннель.

**Spotify: реклама и карточка «Listening to Spotify» в Discord**
В окне «СЕРВЕР» есть кнопки «Spotify в Discord» и «Реклама Spotify: блок». Блокировка рекламы действует и напрямую (hosts), и через туннель xray (38 доменов: видео-креативы video-cf.spotifycdn.com и video-ak*, баннеры sponsored-recommendations.spotify.com, трекеры и рекламные сети). Для карточки «Listening to Spotify» включите «Демонстрацию текущей активности» в Discord и активность прослушивания в Spotify; если карточка не появилась — перезапустите Spotify уже после запуска Discord (панель делает это автоматически, если Spotify запущен раньше Discord и ничего не играет).

**Почему при обновлении больше не появляется ярлык Zapret?**
Новые версии не создают ярлыки и не закрепляют панель задач при обновлении. Если ярлык нужен — отметьте галочку «Создать ярлык Zapret на рабочем столе» в окне обновления.

**Что бесплатно, а что платно? Почему коды платные?**
Обход DPI, Roblox, редактор hosts, диагностика и автообновление — бесплатно. Расширенные функции Premium (свой сервер и xray-туннель, Telegram через туннель, Roblox через сервер, Spotify в Discord и блокировка рекламы Spotify, сервисы, DNS, режим приложений, менеджер сайтов, серверы из панели) открываются по коду активации. Коды в основном платные — так оплачиваются серверы, поддержка и развитие проекта. Напишите в Telegram [@trofimchevv](https://t.me/trofimchevv).

**Zapret безопасен? Это вирус?**
Zapret V2 — открытая панель на PowerShell/WinForms для Windows, которая управляет службой обхода DPI `zapret` (winws2/WinDivert). Антивирус иногда ругается на WinDivert/winws — это стандартный компонент обхода DPI.

## По-английски / English summary

## Скриншоты интерфейса

| Главное окно | Свой сервер и Spotify |
|---|---|
| ![Главное окно](docs/screenshots/main.png) | ![Свой сервер](docs/screenshots/server.png) |
| **Центр управления** | **Инструменты** |
| ![Центр управления](docs/screenshots/service.png) | ![Инструменты](docs/screenshots/tools.png) |
| **Автоподбор стратегии** | **Сеть: DNS, DoH, IPv6, QUIC** |
| ![Автоподбор](docs/screenshots/autobest.png) | ![Сеть](docs/screenshots/network.png) |

**Живой лог:**

![Живой лог](docs/screenshots/livelog.png)


**Zapret V2** is a DPI bypass GUI control panel for Zapret on Windows 10 and Windows 11. It helps with Discord, YouTube, Roblox, Telegram, Spotify, ChatGPT, Instagram, TikTok and other services blocked or throttled by DPI. Core DPI bypass is free. Advanced Premium features are unlocked with an activation code (codes are mostly paid, contact Telegram [@trofimchevv](https://t.me/trofimchevv)): own xray server and tunnel (VLESS/VMess/Trojan/Hysteria), Telegram routing, Roblox via server (models, skins and textures through the tunnel), panel servers, Spotify Discord activity and Spotify ads blocking, services, DNS, app mode and site manager. Also included: Roblox CDN fix, hosts editor, diagnostics and auto-update.

## Ссылки

- [Релизы и скачать Zapret-Setup.exe](https://github.com/trofimchevv/zapret/releases)
- [Страница проекта (GitHub Pages)](https://trofimchevv.github.io/zapret/)
- [Сообщить об ошибке](https://github.com/trofimchevv/zapret/issues)
- Автор: trofimchevv

**Ключевые слова:** Zapret, Zapret V2, обход DPI, DPI bypass, Zapret скачать, Zapret для Windows 10, Zapret для Windows 11, Discord, YouTube, Roblox, Telegram, Spotify, ChatGPT, обход блокировок, winws2, WinDivert, xray, туннель, свой сервер, Россия, провайдер.

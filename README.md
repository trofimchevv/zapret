# Zapret Aegis

Панель управления Zapret + канал автообновления.

## Скачать

https://github.com/trofimchevv/zapret-aegis/releases/latest/download/Zapret-Setup.exe

## Автообновление

Панель при запуске читает манифест:

https://github.com/trofimchevv/zapret-aegis/releases/latest/download/update.json

Если версия в манифесте новее установленной, обновление скачивается,
проверяется по SHA-256 и ставится тихо. Ручная кнопка обновления — в шапке панели.

## Выпуск новой версии

1. Поднять версию в `install.ps1` и `build-20.ps1`.
2. Собрать установщик.
3. Запустить `publish-release.ps1` (зальёт setup + update.json в новый релиз).
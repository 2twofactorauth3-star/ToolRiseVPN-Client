# ToolRiseVPN Client

[**1.3.0 beta 5**](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/tag/v1.3.0-beta.5) · [Бот в Telegram](https://t.me/toolrisevpn_bot?start=connect) · [Расширения для браузеров](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions)

Выберите страну вручную или включите **Умный выбор**. В одном подключении можно назначить разные страны отдельным приложениям.

## Скачать · сборка 13005

| Система | Файл | Запуск |
| --- | --- | --- |
| Windows 10/11 x64 | [Установщик EXE](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3.0-beta.5/ToolRiseVPN-Windows-x64-Setup.exe) | Установите и откройте ярлык ToolRiseVPN |
| Android 8+, Android TV и Google TV | [Универсальный APK](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3.0-beta.5/ToolRiseVPN-Android-TV.apk) | Откройте APK и разрешите создание VPN |
| Linux x64 и Steam Deck | [Архив TAR.GZ](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3.0-beta.5/ToolRiseVPN-Linux-x64.tar.gz) | Распакуйте и запустите `./run.sh` в графическом режиме |

[Контрольные суммы SHA-256](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3.0-beta.5/SHA256SUMS.txt) · [Манифест](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3.0-beta.5/release.json) · [Подпись](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3.0-beta.5/release.sig)

## Как подключиться

1. Нажмите **Войти через Telegram**. Сверьте код в приложении и в боте и подтвердите устройство.
2. Вернитесь в ToolRiseVPN. Приложение сразу проверит подтверждение входа.
3. Оставьте **Умный выбор** или выберите страну и нажмите **Подключить**.

На телефоне **Другие способы входа** открывают QR-код и вход по одноразовому коду. Получите код командой `/connect` у [@toolrisevpn_bot](https://t.me/toolrisevpn_bot?start=connect). Код действует пять минут. Для отзыва всех копий замените ключ устройства в боте.

В разделе **Скорость** можно сравнить страны и получить рекомендацию. Тест расходует примерно 0,5 МБ на страну плюс служебный трафик.

**Бета-версия.** Подключение проверено на телефоне с Android 15. В Windows проверены интерфейс и тест маршрутов. Системный туннель Windows, Linux и Android TV ещё требуют проверки на устройствах. APK подписан прежним тестовым ключом. У установщика Windows нет подписи издателя. Архивы GitHub «Source code» содержат только документацию.

## Маршруты по приложениям

На компьютере откройте Smart Routing и укажите по одному процессу на строку.

```text
Discord.exe=FI
Telegram.exe=SE
chrome.exe=AUTO
steam.exe=DIRECT
```

Доступны DE, FI, RU, SE, AUTO и DIRECT. Правило действует на процесс целиком. На Android 10+ выберите приложение и страну в списке. На Android 8–9 можно включить приложение в VPN или исключить его. Все маршруты используют общие лимиты выбранного устройства.

## Установка и обновление

- **Windows** требует прав администратора для сетевого адаптера. Ctrl + Alt + V переключает VPN, Ctrl + M сворачивает окно до мини-виджета.
- **Linux и Steam Deck** требуют Python 3.10+, Tk, venv, pip, iproute2, polkit с pkexec и TUN. Для Kill Switch нужен nftables. Распакуйте архив в личную папку, недоступную другим на запись. При первом запуске нужны зависимости из PyPI. На Steam Deck используйте Desktop Mode.
- В настройках можно включить загрузку обновлений. Клиент проверяет подпись манифеста и SHA-256 файла. Установку нужно подтвердить вручную.
- На Android постоянный VPN и блокировку трафика без VPN нужно включить в системных настройках. В Windows и Linux при переключении или остановке ядра трафик может идти напрямую.

## Предыдущие версии

[1.3.0 beta 4 · сборка 13004](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/tag/v1.3.0-beta.4) · [1.3 beta · сборка 13001](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/tag/v1.3-beta) · [1.0 beta](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/tag/v1.0-beta)

Архивные пакеты macOS и OpenWrt остались в сборке 13001.

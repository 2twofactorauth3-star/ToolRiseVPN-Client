# ToolRiseVPN Client

[**1.3 beta**](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/tag/v1.3-beta) · [Предыдущая 1.0 beta](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/tag/v1.0-beta) · [Расширения для браузеров](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions)

Выберите страну или включите **Умный выбор**. Можно назначить разные страны отдельным приложениям в рамках одного устройства подписки.

## Скачать 1.3 beta

| Система | Файл | Запуск |
| --- | --- | --- |
| Windows 10/11 x64 | [Установщик](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/ToolRiseVPN-Windows-x64-Setup.exe) | Установите и откройте ярлык ToolRiseVPN |
| Android 8+, Android TV и Google TV | [Универсальный APK](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/ToolRiseVPN-Android-TV.apk) | Откройте APK и разрешите создание VPN |
| Linux x64 и Steam Deck | [Архив](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/ToolRiseVPN-Linux-x64.tar.gz) | Распакуйте и запустите `./run.sh` в графическом режиме |
| macOS · Apple Silicon | [Архив ARM64](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/ToolRiseVPN-macOS-arm64.tar.gz) | Запустите `./Launch.command` из Терминала |
| macOS · Intel | [Архив x64](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/ToolRiseVPN-macOS-x64.tar.gz) | Запустите `./Launch.command` из Терминала |
| OpenWrt | [Скрипты для роутера](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/ToolRiseVPN-OpenWrt.tar.gz) | Сначала прочтите README.txt в архиве |

[Контрольные суммы SHA-256](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/SHA256SUMS.txt) · [Манифест](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/release.json) · [Подпись](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.3-beta/release.sig)

**Это тестовый выпуск.** Проверены сборка, целостность пакетов и логика клиента. Полный цикл подключения на реальных устройствах всех перечисленных платформ ещё не проверен. Windows без сертификата издателя, APK с тестовой подписью, macOS без подписи Apple и нотариального заверения. В архивах GitHub «Source code» находится документация.

## Вход

1. Нажмите **Войти через Telegram** или откройте **QR-код для входа** и отсканируйте его с телефона.
2. Сверьте символы в приложении и в Telegram. Подтвердите своё устройство в боте.
3. Выберите страну и нажмите **Подключить**.

Ещё можно запросить одноразовый код командой `/connect` у [@toolrisevpn_bot](https://t.me/toolrisevpn_bot?start=connect). Код действует пять минут. Для отзыва всех копий доступа замените ключ устройства в боте.

## Маршруты

На компьютере откройте Smart Routing и укажите по одному процессу на строку.

```text
Discord.exe=FI
Telegram.exe=SE
chrome.exe=AUTO
steam.exe=DIRECT
```

Доступны DE, FI, RU, SE, AUTO и DIRECT. Правило действует на процесс целиком. Для Android 10+ выберите приложение и страну в списке. На Android 8–9 доступны включение и исключение приложений. Распознавание процессов зависит от системы. Все маршруты используют общие лимиты выбранного устройства. При переключении возможен обрыв текущих соединений.

## Перед запуском

- **Windows** требует прав администратора для сетевого адаптера. На компьютере Ctrl + Alt + V переключает VPN, Ctrl + M сворачивает окно до мини-виджета. Глобальная комбинация подключения предусмотрена в Windows.
- **Linux и Steam Deck** требуют Python 3.10+, Tk, venv, pip, iproute2, polkit с pkexec и TUN. Используйте Desktop Mode на Steam Deck. Для macOS нужны Python 3.10+, Tk, venv, pip и доступ к sudo. Распакуйте в личную папку, недоступную другим на запись. При первом запуске нужны зависимости из PyPI.
- **OpenWrt** требует отдельной сети br-vpn, правил межсетевого экрана и установленного Xray с TUN. Это экспериментальный пакет для ручной настройки. Не запускайте его в сети управления роутером.

## Ограничения беты

- На Android постоянный VPN и блокировку трафика без VPN нужно включить в системных настройках. В Windows и Linux защита ограничена временем работы ядра или управляющего процесса. После их остановки трафик может идти напрямую. На macOS Kill Switch отсутствует.
- Режимы игр и стриминга учитывают задержку, её разброс и сбои HTTPS. Тест сети проверяет выход, DNS и IPv6 и загружает до 1 МБ для оценки скорости. Он не исключает все возможные утечки DNS и не измеряет потери отдельных пакетов.
- При недоступности основного сервиса у действующего сеанса есть резервное обновление и локальный кэш до часа. Для первого входа нужен работающий бот.
- Загрузку новых версий можно включить в настройках. Клиент проверяет подпись манифеста и SHA-256 файла. Установку нужно подтвердить вручную.

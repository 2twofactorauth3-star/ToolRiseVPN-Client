# ToolRiseVPN Client

Выберите страну вручную или включите **Умный выбор**. Приложения, которые должны работать без VPN, можно добавить в исключения до подключения.

## Скачать 1.0 beta

| Система | Файл | Размер |
| --- | --- | ---: |
| Android 8 и новее · ARM64 | [Скачать APK](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.0-beta/ToolRiseVPN-Android-arm64.apk) | 11,8 МиБ |
| Windows 10 и 11 · x64 | [Скачать ZIP](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.0-beta/ToolRiseVPN-Windows-x64.zip) | 33,2 МиБ |
| Linux · x86_64 | [Скачать TAR.GZ](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.0-beta/ToolRiseVPN-Linux-x64.tar.gz) | 13,4 МиБ |

[Контрольные суммы SHA-256](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.0-beta/SHA256SUMS.txt) · [Все версии](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases) · [Расширения для браузеров](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions)

Тестовые сборки. Проверка на устройствах ещё не завершена. В архивах GitHub **Source code** лежит только документация.

## Как подключиться

1. Установите приложение для своей системы по инструкции ниже.
2. Откройте [@toolrisevpn_bot](https://t.me/toolrisevpn_bot?start=connect) и нажмите **Запустить** или отправьте команду `/connect`.
3. Выберите активную подписку и устройство. Скопируйте одноразовый код. Он действует **5 минут**.
4. Вставьте код в приложение и нажмите **Подключить**.

Приложение получает настройки при запуске подключения и обновляет их раз в час. Для отзыва доступа на всех копиях устройства замените его ключ в боте.

## Android

Откройте скачанный APK и подтвердите установку. Сборка подписана тестовым ключом. При первом подключении разрешите создание VPN-соединения. Для быстрого доступа добавьте виджет ToolRiseVPN или плитку в быстрые настройки.

## Windows

Нажмите правой кнопкой мыши на архив и выберите **Извлечь всё**. В распакованной папке откройте `ToolRiseVPN.exe`. Оставьте остальные файлы рядом с приложением. Для создания виртуального адаптера нужны права администратора.

Сборка без подписи издателя. Сверьте хеш архива с [SHA256SUMS.txt](https://github.com/2twofactorauth3-star/ToolRiseVPN-Client/releases/download/v1.0-beta/SHA256SUMS.txt). В PowerShell из папки с архивом выполните

```powershell
Get-FileHash .\ToolRiseVPN-Windows-x64.zip -Algorithm SHA256
```

## Linux

Нужны графический сеанс, Python 3.10 или новее, Tkinter, venv, `pkexec`, агент polkit и `/dev/net/tun`. Распакуйте архив в свою домашнюю папку. Из каталога со скачанным файлом выполните

```sh
tar -xzf ToolRiseVPN-Linux-x64.tar.gz
cd ToolRiseVPN
./run.sh
```

Запускайте приложение от обычного пользователя. При первом запуске зависимости загружаются с PyPI. При подключении polkit запросит права для модуля туннеля. Используется системный DNS.

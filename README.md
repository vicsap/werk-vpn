# WERK VPN для Mac, Windows и Android

**[Скачать WERK VPN 0.31](https://vicsap.github.io/werk-vpn/WERK-VPN-0.31.zip)** · Mac с Apple Silicon или Intel, macOS 13 или новее

**[Скачать для Windows](https://github.com/vicsap/werk-vpn/releases/tag/windows-0.31)** · тестовая версия, Windows 10 или 11 (x64 и ARM), как установить — на странице загрузки

**[Скачать для Android](https://github.com/vicsap/werk-vpn/releases/tag/android-0.31)** · тестовая версия, Android 8 или новее, как установить — на странице загрузки

Клиент для подписок и серверов VPN: VLESS, VMess, Trojan, Shadowsocks, WireGuard, AmneziaWG и другие. Своих серверов в приложении нет, нужна подписка или сервер вашего провайдера.

## Установка на Mac

1. Откройте скачанный архив и перенесите WERK VPN в «Программы».
2. Запустите программу. Она пока не проверена Apple, поэтому macOS её остановит.
3. Откройте «Системные настройки → Конфиденциальность и безопасность», прокрутите вниз и нажмите «Всё равно открыть».

Дальше программа обновляется сама. После обновления macOS может спросить доступ к записи `local.werk.vpn` в Связке ключей: там хранятся ваши серверы.

Хотите получать новые версии раньше других? Включите «Серверы → Получать тестовые версии».

## Важно знать

На Windows и Android через VPN идёт трафик всех программ. На Mac — только тех, которые учитывают системный прокси: Safari, Chrome и большинство обычных программ. Остальные идут напрямую, Kill Switch пока нет.

## In English

Windows (10/11, x64 and ARM): get the test version from its [release page](https://github.com/vicsap/werk-vpn/releases/tag/windows-0.31). Android: get the test APK from its [release page](https://github.com/vicsap/werk-vpn/releases/tag/android-0.31). Mac: download the archive above, move WERK VPN to Applications and open it. The app is not notarized by Apple yet, so allow it in System Settings → Privacy & Security → Open Anyway. It updates itself after that. Only apps that respect the system proxy go through the VPN; there is no kill switch yet.

## Используемые программы

[Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0), [amneziawg-go](https://github.com/amnezia-vpn/amneziawg-go) (MIT), [Sparkle](https://github.com/sparkle-project/Sparkle) (MIT). Тексты лицензий лежат внутри приложения.

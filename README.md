# WERK VPN для Mac и Android

**[Скачать WERK VPN 0.24](https://vicsap.github.io/werk-vpn/WERK-VPN-0.24.zip)** · Mac с Apple Silicon, macOS 14 или новее

**[Скачать для Android](https://github.com/vicsap/werk-vpn/releases)** · тестовая версия, Android 8 или новее, как установить — на странице загрузки

Клиент для подписок и серверов VPN: VLESS, VMess, Trojan, Shadowsocks, WireGuard, AmneziaWG и другие. Своих серверов в приложении нет, нужна подписка или сервер вашего провайдера.

## Установка на Mac

1. Откройте скачанный архив и перенесите WERK VPN в «Программы».
2. Запустите программу. Она пока не проверена Apple, поэтому macOS её остановит.
3. Откройте «Системные настройки → Конфиденциальность и безопасность», прокрутите вниз и нажмите «Всё равно открыть».

Дальше программа обновляется сама. После обновления macOS может спросить доступ к записи `local.werk.vpn` в Связке ключей: там хранятся ваши серверы.

Хотите получать новые версии раньше других? Включите «Серверы → Получать тестовые версии».

## Важно знать

На Mac через VPN идут программы, которые учитывают системный прокси: Safari, Chrome и большинство обычных программ. Остальные идут напрямую, Kill Switch пока нет.

## In English

Android: get the test APK from the [Releases page](https://github.com/vicsap/werk-vpn/releases). Mac: download the archive above, move WERK VPN to Applications and open it. The app is not notarized by Apple yet, so allow it in System Settings → Privacy & Security → Open Anyway. It updates itself after that. Only apps that respect the system proxy go through the VPN; there is no kill switch yet.

## Используемые программы

[Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0), [amneziawg-go](https://github.com/amnezia-vpn/amneziawg-go) (MIT), [Sparkle](https://github.com/sparkle-project/Sparkle) (MIT). Тексты лицензий лежат внутри приложения.

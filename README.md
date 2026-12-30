# ArcaneON DPI `0.4.10` для Windows

**Интернет на твоих условиях.**  
Бесплатное портативное приложение с адаптивным системным подключением, отдельным Telegram-модулем и интерфейсом Liquid Glass на Rust.

[![Скачать Windows x64](https://img.shields.io/badge/Скачать-Windows_x64-29D8C5?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/rollin2k13/ArcaneON-DPI/releases/download/v0.4.10/ArcaneON-DPI-0.4.10-Windows-x64.exe)  [![Скачать Windows x86](https://img.shields.io/badge/Скачать-Windows_x86-375B59?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/rollin2k13/ArcaneON-DPI/releases/download/v0.4.10/ArcaneON-DPI-0.4.10-Windows-x86-LEGACY.exe)

**x64 — рекомендуется для Windows 10/11.** x86 Legacy — только для 32-битной Windows 10.

[![Release](https://img.shields.io/github/v/release/rollin2k13/ArcaneON-DPI?color=29D8C5&label=Release)](https://github.com/rollin2k13/ArcaneON-DPI/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-29D8C5?logo=windows)](https://github.com/rollin2k13/ArcaneON-DPI/releases)
[![Rust](https://img.shields.io/badge/Rust-native-29D8C5?logo=rust)](https://www.rust-lang.org/)
[![Downloads](https://img.shields.io/github/downloads/rollin2k13/ArcaneON-DPI/total?color=29D8C5)](https://github.com/rollin2k13/ArcaneON-DPI/releases)

---

ArcaneON DPI — бесплатная портативная программа для обхода DPI в Windows 10 и 11 с графическим интерфейсом для zapret2. Она автоматически подбирает рабочий способ подключения для YouTube и Discord. Для Telegram Desktop предусмотрен отдельный локальный прокси. Программа не требует регистрации, подписки или установки.

## Что нового в `v0.4.10`

- Восстановление медиа-соединений Telegram при сбое, ограничение зависших операций и плавная отправка крупных блоков.
- Убрана прямоугольная подложка за скруглёнными углами кнопки обновления.
- Основные профили и компоненты YouTube и Discord не изменены.

### Изменения в `v0.4.9`

- Встроенное обновление с заменой текущего EXE и сохранением пути. При ошибке предусмотрен откат.
- Последняя подтверждённая стратегия хранится между запусками; подключение всегда проверяется заново.

- Восстановлена зелёная галочка Discord при подтверждении доступности. Рабочие маршруты 0.4.7 оставлены без изменений.

### Возможности подключения и обновления

- Дополнительные TLS/QUIC-профили YouTube.
- Обработка голосовых соединений Discord отдельно от HTTPS, честная индикация проверки сайта.
- Telegram: отдельное подключение медиа и исправление одностороннего тайм-аута.
- Кнопка «Проверить обновления» позволяет обновиться через GitHub с проверкой SHA-256 и заменой текущего EXE с сохранением имени и пути.


### Интерфейс

- Стеклянные карточки, объёмная кнопка питания, мягкие блики и фирменные бирюзовые акценты ArcaneON.
- Нативное рисование на Rust и GDI+; без Electron, захвата рабочего стола и дополнительных графических компонентов.
- Точечный фон в стиле [arcaneon.app](https://arcaneon.app/).
- Плавные индикаторы доступности сайтов: зелёная галочка означает успешную HTTPS-проверку.
- Компактный Telegram-блок с понятным состоянием подключения и диагностикой ошибок.

### Подключение

- Автоматический выбор стратегии и параллельные проверки YouTube и Discord. Повторное включение сначала проверяет ранее подтверждённый рабочий вариант, в том числе после перезапуска.
- Отдельный локальный Telegram-прокси с автоматическим открытием Telegram Desktop при первом подключении.
- Для Telegram используется шлюз ArcaneON на Cloudflare Workers с ограничением только направлениями Telegram; содержимое сообщений остаётся зашифрованным протоколом MTProto. Доступность зависит от сети и лимитов шлюза.

### Работа в фоне

- При закрытии окна приложение сворачивается в системный трей; соединение сохраняется.
- Зелёная или красная точка на значке показывает состояние основной системной обработки.
- Графические анимации при скрытом окне не отрисовываются.
- Полный выход через меню трея завершает принадлежащие приложению процессы.

---

## Скачать

| Версия | Система | Файл |
| --- | --- | --- |
| **x64** (рекомендуемая) | Windows 10 / 11, 64-bit | [ArcaneON DPI x64](https://github.com/rollin2k13/ArcaneON-DPI/releases/download/v0.4.10/ArcaneON-DPI-0.4.10-Windows-x64.exe) |
| **x86 Legacy** | Windows 10, 32-bit | [ArcaneON DPI x86](https://github.com/rollin2k13/ArcaneON-DPI/releases/download/v0.4.10/ArcaneON-DPI-0.4.10-Windows-x86-LEGACY.exe) |

[Все релизы](https://github.com/rollin2k13/ArcaneON-DPI/releases) · [SHA-256](https://github.com/rollin2k13/ArcaneON-DPI/releases/download/v0.4.10/SHA256SUMS.txt)

> [!IMPORTANT]
> Обновление с 0.4.8 и старше один раз создаст и запустит новый EXE рядом. Начиная с 0.4.9 обновлятор содержит замену текущего файла. EXE пока не подписан сертификатом издателя. Стандартное разрешение Windows UAC необходимо для системной обработки.

## Как пользоваться

1. Запустите официальный EXE для своей архитектуры.
2. Нажмите круглую кнопку питания и дождитесь завершения проверок.
3. Для Telegram нажмите «Включить» в его карточке и подтвердите добавление прокси в Telegram Desktop, если появится запрос.
4. Закройте окно, чтобы оставить программу в трее. Для остановки отключите нужный режим или выберите «Закрыть ArcaneON DPI». При выключении Telegram-модуля при необходимости отключите локальный прокси в настройках Telegram.

---

## Совместимость и проверка

- Основная версия предназначена для x64. x86 Legacy экспериментальна, включает архивный Cygwin 3.3.6-1 без текущих обновлений безопасности и не проверена на реальной 32-битной системе.
- 0.4.7: 88 автоматических тестов на каждой архитектуре; работа YouTube и голосового канала Discord подтверждена владельцем на Windows. 0.4.8: 46 тестов интерфейса и упаковки на каждой архитектуре, сетевые компоненты 0.4.7 сохранены побайтово. 0.4.9: 62 теста на каждой архитектуре; профили, драйвер и Telegram сохранены. Реальная замена EXE на Windows, работа у других провайдеров и передача файлов Telegram требуют проверки.
- Доступность на всех провайдерах, работа всех функций Telegram и совместимость с FACEIT AC/другими античитами не гарантируются.
- Системная обработка основана на неизменённом zapret2 / winws2 и штатном подписанном драйвере WinDivert. Приложение не отключает защиту Windows или античиты.

---

## Лицензия

© 2026 ArcaneON. Все права защищены. [Лицензия ArcaneON](LICENSE.txt).

Собственный интерфейс, контроллер, загрузчик и Telegram-модуль ArcaneON распространяются как бесплатные готовые сборки с закрытым исходным кодом. Репозиторий предназначен для загрузок и обратной связи.

Сторонние компоненты сохраняют оригинальные лицензии и авторство: [zapret2](https://github.com/bol-van/zapret2) (MIT), [WinDivert](https://reqrypt.org/windivert.html), Cygwin, LuaJIT, RustCrypto и шрифты. При разработке Telegram-модуля изучен проект [tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) (MIT). Соответствующие сторонние исходники и уведомления о лицензиях приложены к релизу в отдельных архивах.

[Официальный сайт](https://arcaneon.app/) · [Сообщить об ошибке](https://github.com/rollin2k13/ArcaneON-DPI/issues)

---

## English

ArcaneON DPI is a free portable DPI bypass utility for Windows with a native Rust zapret GUI powered by zapret2. It features a Liquid Glass interface, adaptive connectivity for YouTube and Discord, and a separate Telegram proxy for Windows. Download the x64 build for 64-bit Windows 10/11, or the experimental x86 Legacy build only for 32-bit Windows 10. Standard administrator approval is required; no installer or subscription is needed. Proprietary ArcaneON code is closed-source; original third-party licensing and attribution are preserved in the release archives.

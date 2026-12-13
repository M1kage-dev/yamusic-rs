<div align="center">

<img src="docs/logo.png" width="96" height="96" alt="">

# Яндекс Музыка RS — сборка для macOS

**Неофициальный клиент Яндекс Музыки на Rust и Slint. Этот форк добавляет macOS:
родное окно, медиаклавиши, значок в строке меню и автозапуск.**

![macOS 11+ arm64](https://img.shields.io/badge/macOS-11%2B%20arm64-2b2b30?labelColor=1c1c1f)
[![GPL-3.0](https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-GPL--3.0-2b2b30?labelColor=1c1c1f)](LICENSE)
[![upstream](https://img.shields.io/badge/upstream-SpolzerMod%2Fyamusic--rs-2b2b30?labelColor=1c1c1f)](https://github.com/SpolzerMod/yamusic-rs)

[Что это](#что-это) · [Что добавлено](#что-добавлено-для-macos) · [Состояние](#состояние) ·
[Установка](#установка) · [Ограничения](#ограничения) · [Сборка](#сборка-и-проверки) ·
[English](#english)

</div>

> [!NOTE]
> Это форк [SpolzerMod/yamusic-rs](https://github.com/SpolzerMod/yamusic-rs). Основной репозиторий
> публикует [сборки для Windows, Linux и Android](https://github.com/SpolzerMod/yamusic-rs/releases/latest).
> Этот форк добавляет macOS и выпускает универсальный `.dmg` для Apple Silicon и Intel.

## Что это

Приложение рисует окно само, на процессоре: Rust, Slint и Skia, без Electron и Chromium.
Замеры автора upstream на Windows: один процесс и около 65 МБ памяти против 850 МБ и семи
процессов у официального клиента, 26 МБ на диске против 356 МБ. Полное описание возможностей,
замеры, FAQ и таблица систем — в
[README основного репозитория](https://github.com/SpolzerMod/yamusic-rs#readme);
снимок старой версии лежит в [docs/upstream-readme-v1.1.2.md](docs/upstream-readme-v1.1.2.md).

На macOS тот же подход: программный рендерер Skia, без Metal и драйверов видеокарты.

Из апстрима 1.2.x в этой сборке есть «Классика» — скин в духе Яндекс Музыки 4.54,
страницы подкастов и книг с вкладкой «О подкасте», FLAC при «Превосходном» качестве,
горячие клавиши как в официальном приложении и продолжение трека с того же места через Ynison.

Нужен аккаунт Яндекса, для полных треков — подписка Плюс. Проект не связан с Яндексом,
товарные знаки принадлежат их владельцам.

## Что добавлено для macOS

| | |
| --- | --- |
| Окно | Системная рамка, прозрачный заголовок, контент заходит под него, родной «светофор». Свои кнопки окна на macOS не рисуются, кнопка мини-плеера остаётся |
| Токен | Файл `secrets.json` рядом с настройками, права `0600`. Связку ключей не используем: её ACL привязан к сборке и спрашивал доступ после каждого обновления |
| Медиа | Медиаклавиши, AirPods и «Исполняется» в Пункте управления — `MPRemoteCommandCenter` и `MPNowPlayingInfoCenter`, с обложкой |
| Тема | «Как в системе» переключается на ходу: winit присылает `ThemeChanged`, опрос не нужен |
| Автозапуск | LaunchAgent `~/Library/LaunchAgents/ru.devcv.yamusic-rs.plist`; запускается бандл через `open -a`, а не файл внутри `Contents/MacOS` |
| Трей | Значок в строке меню (`NSStatusItem` на objc2, системный символ): показать/скрыть окно, играть/пауза, соседние треки, выход |
| Обновления | Приложение само скачивает `.dmg` из релиза, сверяет SHA-256, проверяет подпись и подменяет `.app` после выхода. История — в [CHANGELOG.md](CHANGELOG.md) |
| Диалоги | Выбор картинки и папки через `osascript`, буфер обмена через `arboard` |
| Мелочи | Ссылки открываются только по `https://`, память возвращается системе через `malloc_zone_pressure_relief`, мини-плеер встаёт по видимой области экрана — без строки меню и Dock |

## Состояние

Проверено на macOS 27.2.1, Apple Silicon:

- сборка и запуск `.app`: окно с «светофором», страницы, шрифты с music.yandex.ru, экран входа с кодом устройства;
- `cargo test --locked` (138 тестов, 5 сетевых помечены `ignored`) и `cargo clippy --locked --all-targets -- -D warnings`;
- `plutil -lint` и `codesign --verify --deep --strict` для бандла;
- запись, чтение и удаление секрета в файле с правами `0600` (тест `roundtrip_through_file`).

Вживую ещё не проверено — нужен вход в аккаунт и играющий трек: сохранение токена из интерфейса,
медиаклавиши и Пункт управления, скрытие «светофора» в мини-плеере, автозапуск после перезагрузки.
Срез Intel собирается в CI; на физическом Mac с Intel приложение не проверяли.

## Установка

Готовый `.dmg` — в [релизах](https://github.com/M1kage-dev/yamusic-rs/releases/latest)
(универсальный: Apple Silicon и Intel, SHA-256 в описании релиза).
Если вы установили наш `.exe` или пакет Linux версии 1.0.7 либо раньше, один раз вручную
установите [версию из основного репозитория](https://github.com/SpolzerMod/yamusic-rs/releases/latest):
старый клиент ищет обновления в этом форке и сам на другой репозиторий не переключится.

Сборка на macOS из исходников:

```bash
git clone https://github.com/M1kage-dev/yamusic-rs
cd yamusic-rs
cargo build --release
tools/macos-app.sh
open "target/macos/Яндекс Музыка RS.app"
```

`tools/macos-app.sh` собирает бандл: `Info.plist`, значок из `icons/app.svg`, ad-hoc подпись.
Бандл можно перенести в `/Applications` — автозапуск найдёт его по новому пути.

Первый запуск: macOS спросит про сеть (Tiny Shield или системный фаервол), затем приложение
скачает шрифты и иконки с music.yandex.ru. Вход по коду: приложение показывает код, вы вводите его
на [ya.ru/device](https://ya.ru/device) в любом браузере.

Если бандл скачан из интернета, а не собран локально, macOS повесит на него карантин:

```bash
xattr -dr com.apple.quarantine "/Applications/Яндекс Музыка RS.app"
```

То же самое делает «Системные настройки → Конфиденциальность и безопасность → Всё равно открыть».

### Где что лежит

| Что | Путь |
| --- | --- |
| Настройки | `~/Library/Application Support/yamusic-rs/config.json` |
| Шрифты и иконки из веб-версии | `~/Library/Caches/yamusic-rs/assets` |
| Скачанные треки | `~/Music/Яндекс Музыка` (меняется в настройках) |
| Токен | `~/Library/Application Support/yamusic-rs/secrets.json` (права `0600`) |
| Автозапуск | `~/Library/LaunchAgents/ru.devcv.yamusic-rs.plist` |
| Журнал | `~/Library/Application Support/yamusic-rs/log.txt` |

## Ограничения

- **Закрытие окна закрывает приложение**: значок в строке меню даёт быстрый доступ к окну
  и плееру, но окно в трей не прячется.
- **Интерфейс в основном русский**: словарей en/uz/kk в самом приложении нет — они берутся из
  установленной официальной Яндекс Музыки (`app.asar`). Если её нет, язык интерфейса остаётся
  русским, а при первом запуске выбранный системный язык просто не применяется.
- **Подпись не от Apple**: сборка подписана ad-hoc и не нотаризована. Скачанный `.dmg` требует
  «Всё равно открыть» один раз; на обновления это не влияет — их ставит само приложение.
- **Intel** не проверялся.

## Сборка и проверки

Нужны Xcode Command Line Tools (`xcode-select --install`) и Rust 1.95+.
Проект — workspace: приложение в корне, общий код в `crates/core`.

```bash
cargo build --locked --release   # бинарь под текущую архитектуру
cargo test --locked              # 138 тестов, 5 сетевых и системных помечены ignored
cargo clippy --locked --all-targets -- -D warnings
tools/macos-app.sh --skip-build        # бандл из готового бинаря
tools/macos-app.sh --universal --dmg   # arm64 + x86_64 одним бинарём и .dmg
```

GitHub Actions запускает тесты и Clippy на Windows и Linux x86-64, не упаковывая приложения.
По тегу `v*` релиз зависит только от проверки и сборки macOS; в него попадает один `.dmg` с SHA-256.

`cargo fmt` не включён: стиль upstream шире стандартного, массовый реформат сломал бы слияния
с основным репозиторием.

## Связь с основным репозиторием

```bash
git remote add upstream https://github.com/SpolzerMod/yamusic-rs
git fetch upstream && git merge upstream/main
```

Мерж, а не ребэйз: история остаётся общей с upstream. С версии 1.2 апстрим перестроил проект:
общий код в `crates/core`, GUI разбит на `src/gui/*`, платформенный слой — в `src/platform/*`.
Наш macOS-слой лежит там же: `src/platform/sys/macos.rs`, `sys/unix.rs`, `nowplaying.rs`,
`tray_macos.rs`, `update_macos.rs`; упаковка — `tools/macos-app.sh`. Общие файлы правятся
маленькими `cfg`-блоками. `README.md` в форке свой: при конфликте остаётся наша версия —
не переносите сюда README апстрима, он про Windows и Android.

## Версии

Номер — своя линия, база апстрима — в метаданных: `X.Y.Z+upstream.A.B.C`.

| Версия | Что внутри |
| --- | --- |
| `1.1.2` | первый релиз порта (до введения схемы) |
| `1.0.1+upstream.1.1.2` | первая сборка по схеме: наша линия 1.0.1, внутри апстрим 1.1.2 |
| `1.0.2+upstream.1.1.2` | наше исправление на той же базе |
| `1.0.13+upstream.1.1.11` | последняя сборка на структуре до перестройки (один крейт) |
| `1.0.14+upstream.1.2.1` | порт на workspace: `crates/core`, `src/platform`, `src/gui` |

Что изменилось в каждой версии — [CHANGELOG.md](CHANGELOG.md); его раздел для тега становится
описанием релиза, без раздела релиз не собирается.

Порядок сравнивается только по первой тройке (`crates/core/src/update.rs`): хвост
`+upstream.A.B.C` — метаданные, они говорят, какой апстрим внутри, и на обновления не влияют.
Поэтому каждый релиз поднимает сам номер. В Finder и «О программе» macOS показывает номер
сборки: `CFBundleShortVersionString` требует только цифры и точки, база апстрима лежит
в отдельном ключе `YMUpstreamVersion`, а полная строка — в `Cargo.toml` и описании релиза.

Первая сборка по схеме численно меньше уже выпущенной `1.1.2`, поэтому её ставят вручную
один раз: тоста «Доступна версия» не будет. Со следующей (`1.0.2`) всё работает как обычно.

## Лицензия и благодарности

GPL-3.0, как и upstream: изменённая версия распространяется под той же лицензией и с исходным
кодом. Автор исходного проекта — [Spolzer](https://github.com/SpolzerMod). Шестерёнка в логотипе —
логотип Rust от Rust Foundation (CC-BY 4.0). Схема медиаклавиш повторяет порт из
[PR #11](https://github.com/SpolzerMod/yamusic-rs/pull/11) (jkolobok).

## English

Fork of [SpolzerMod/yamusic-rs](https://github.com/SpolzerMod/yamusic-rs) that adds macOS.
The same Rust + Slint + Skia client: native window frame, menu bar item, media keys and Now Playing,
live system theme, LaunchAgent autostart. This fork publishes only the universal macOS DMG.
For Windows, Linux and Android, use [upstream releases](https://github.com/SpolzerMod/yamusic-rs/releases/latest).
Users of older Windows or Linux builds from this fork must switch to upstream manually.

```bash
git clone https://github.com/M1kage-dev/yamusic-rs
cd yamusic-rs
cargo build --release && tools/macos-app.sh
open "target/macos/Яндекс Музыка RS.app"
```

Verified on macOS 27.2.1 (Apple Silicon): the `.app` builds and launches, pages load, web fonts
download, device-code login screen, `cargo test`, `clippy -D warnings`, token-file roundtrip.
Not verified yet: login from the UI, media keys on a playing track, autostart after reboot.
UI is Russian unless the official Yandex Music app is installed (its dictionaries add en/uz/kk).
Ad-hoc signature, not tested on an Intel Mac. Updates are installed by the app
itself: it downloads the `.dmg`, verifies SHA-256 and replaces the bundle after quitting. The
Yandex token lives in `secrets.json` with `0600` permissions (the Keychain was asking for access
after every build). Requires Xcode Command Line Tools and Rust 1.95+ (workspace: the app in the root,
shared code in `crates/core`, the platform layer in `src/platform`). GPL-3.0.

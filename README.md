# ZMK config for beekeeb Toucan2 — ветка `alt-base`

Форк [beekeeb/zmk-keyboard-toucan2](https://github.com/beekeeb/zmk-keyboard-toucan2) с собственной раскладкой: привычки перенесены с Dilemma (QMK/Vial), добавлены приёмы из [urob/zmk-config](https://github.com/urob/zmk-config) и слой символов [Pascal Getreuer](https://getreuer.info/posts/keyboards/symbol-layer/index.html).

![keymap](keymap-drawer/toucan.svg)

Схема перерисовывается автоматически при каждом push (см. [Сборка](#сборка)).

## Слои

| # | Слой | Как включается | Что внутри |
|---|------|----------------|------------|
| 0 | BASE | всегда | QWERTY, home row mods, края `` ` `` Shift Ctrl / `[` `'` `]` |
| 1 | NAV | удержание Space | цифры, стрелки, Home/PgDn/PgUp/End, PrtSc, Ins, Bluetooth, Studio |
| 2 | SYM | удержание Bspc | слой символов Гетройера |
| 3 | ADJ | Space + Bspc одновременно (tri-layer) | F1–F12, громкость |
| 4 | MOU | касание трекпада | клики мыши на thumbs |
| 5 | NUM | удержание Esc или Del, Numword | цифровой блок справа |
| 6–7 | extra_2/3 | — | зарезервированы для ZMK Studio |

Thumbs: `Esc/NUM  Space/NAV  Tab/GUI | Enter  Bspc/SYM  Del/NUM`. Tab, Esc, Space, Enter, Bspc, Del есть только на thumbs.

## Что использовано и зачем

### Home row mods — «timeless» (urob)
GUI/Alt/Shift/Ctrl на `A S D F` и зеркально на `J K L ;`. Решение «буква или модификатор» принимается не по таймеру, а по следующему нажатию:
- `require-prior-idle-ms = 150` — клавиша, нажатая сразу после другой, всегда буква (нет ложных модов при быстрой печати);
- `flavor = "balanced"` — если другая клавиша нажата и отпущена, пока HRM держится, — это модификатор, ждать таймер не нужно;
- positional hold-tap + `hold-trigger-on-release` — модификатор срабатывает, только если следующая клавиша на другой руке или thumb; несколько модов одной рукой работают;
- `tapping-term-ms = 280` — запасной таймер: мод + буква той же рукой — подержать мод ~0,3 с.

Запасной «классический» вариант (`&mt`, `tap-preferred`, 220 мс) собирается тем же коммитом — см. [Сборка](#сборка).

### Слой символов Гетройера (SYM)
Символы сгруппированы (сравнения `! < > =`, арифметика `- + / *`, скобки), частые пары набираются перекатом пальцев: `!=`, `<=`, `+=`, `/*`, `->`, `=>`, `()`. Отличия от оригинала: `→` заменён на `\`, на правом краю — `Ctrl+Bspc` (удалить слово), `?`.

### Комбо (только на BASE)
| Клавиши | Результат |
|---------|-----------|
| E + R | `-` |
| U + I | `_` |
| C + V | Leader |
| M + , | Numword |

### Leader key — модуль [urob/zmk-leader-key](https://github.com/urob/zmk-leader-key)
C+V, затем последовательность букв:

| Последовательность | Действие |
|--------------------|----------|
| `B A` / `B S` / `B D` / `B F` / `B G` | Bluetooth-профиль 0–4 |
| `C L E A R` | очистить текущий BT-профиль |
| `U S B` / `B L E` | куда отправлять нажатия |
| `B O O T` | загрузчик (левая половина) |
| `R E S E T` | перезагрузка |
| `S T U D` | разблокировать ZMK Studio |
| `C A P S` | Caps Word |

### Numword — модуль [urob/zmk-auto-layer](https://github.com/urob/zmk-auto-layer)
M+, включает слой цифр, который сам выключается на первой не-цифре (пробел, Enter, буква левой руки). Bspc, `.`, `,`, `-`, `+`, `*`, `/`, `=` его не выключают.

### Повтор и прочее
- Тап, затем сразу удержание thumb-клавиши (≤175 мс) — повтор: Bspc, Del, Space, Esc (`quick-tap-ms`).
- Прокрутка двумя пальцами инвертирована (переопределение `trackpad_listener` в keymap).
- Из ADJ upstream убраны две ошибочные привязки (`&mo TAB`, `&bt LSHFT`).

## Сборка

GitHub Actions ([.github/workflows/build.yml](.github/workflows/build.yml)) на каждый push:
- **build** — прошивки: `toucan_left_timeless.uf2`, `toucan_left_classic.uf2`, `toucan_right`, `settings_reset`. Вариант HRM выбирается флагом `-DDTS_EXTRA_CPPFLAGS=-DHRM_TIMELESS` в [build.yaml](build.yaml).
- **draw** — [keymap-drawer](https://github.com/caksoylar/keymap-drawer) рисует `keymap-drawer/toucan.svg` и коммитит в ветку (ботом), плюс артефакт `drawings`. Подписи — [keymap_drawer.config.yaml](keymap_drawer.config.yaml), геометрия — [config/toucan.json](config/toucan.json).

Перед своими правками — `git pull` (бот добавляет коммит со схемой).

## Прошивка
- Раскладка живёт на **левой** половине (central) — после правок keymap достаточно прошить левую.
- Правую (peripheral) — только при смене версии ZMK или настроек трекпада/железа правой.
- Вход в загрузчик: двойной RST или leader `B O O T` → скопировать `.uf2` на диск `XIAO-BOOT`.
- **Если новый слой не работает после прошивки:** ZMK Studio хранит порядок слоёв в памяти, и он важнее прошивки. https://zmk.studio (Chrome, USB) → разблокировать → **Restore Stock Settings**. Bluetooth-пары не сбрасываются.
- Изменения, сохранённые в ZMK Studio, перекрывают keymap — главный источник раскладки — файл [config/toucan.keymap](config/toucan.keymap).

## Файлы
- **Keymap**: [config/toucan.keymap](config/toucan.keymap)
- **Модули**: [config/west.yml](config/west.yml) (ZMK `v0.3`, `zmk-leader-key v0.3`, `zmk-auto-layer v0.3`)
- **General configs**: [boards/shields/toucan/toucan_left.conf](boards/shields/toucan/toucan_left.conf) and [boards/shields/toucan/toucan_right.conf](boards/shields/toucan/toucan_right.conf)
- **Swipe shortcuts**: the `swipe_button_mapper` node in [boards/shields/toucan/toucan.dtsi](boards/shields/toucan/toucan.dtsi)
- **Trackpad settings**: the `tps43_trackpad` node in [boards/shields/toucan/toucan_right.overlay](boards/shields/toucan/toucan_right.overlay)

---

# Upstream: ZMK config for beekeeb Toucan2 Keyboard

[The beekeeb Toucan2 Keyboard](https://beekeeb.com/introducing-toucan2/) is a wireless split 42-key column‑stagger keyboard that a display and a trackpad, with an aggressive stagger on the pinky columns.

# License

The code in this repo is available under the MIT license.

The included shield nice_view_gem is modified from https://github.com/M165437/nice-view-gem licensed under the MIT License.

The linked trackpad module is based on https://github.com/geeksville/zmk_driver_azoteq

ZMK code snippets are taken from the ZMK documentation under the MIT license.

The embedded font QuinqueFive is designed by GGBotNet, licensed under under the SIL Open Font License, Version 1.1.

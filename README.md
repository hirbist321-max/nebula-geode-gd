**Owner This Mod Is Russian!!!**
**Владелец Проекта Русский!!!**

**VirusTotal - https://www.virustotal.com/gui/file/c04ea1232f4d945799e9f36b7a5bf1c1cc38ba773d91e6d5440870165cb02322?nocache=1**

**Русский**
# NEBULA Ultimate v1.0.0

Практика- и чистый визуальный тулкит для Geometry Dash 2.2091 (Windows x64), Geode SDK 6.1.0.

> Все читерские функции в Safe Mode помечают попытку как **TEST** — игра сама покажет это на экране.
> NEBULA не подделывает онлайн-рекорды, звёзды и таблицы лидеров.

## Установка

1. Установите Geode (если ещё нет) и запустите Geometry Dash один раз.
2. В Geode: **Mods → Install from file** — выберите `NEBULA.geode`.
3. Перезапустите игру. Меню открывается клавишей **F6**.

Подробно: `INSTALL_RU.md`.

## Меню

- Открытие/закрытие: **F6**. Пока меню открыто, игровой ввод заблокирован (клики по меню не вызывают прыжки).
- Окно перетаскивается за шапку, размер меняется за угол в правом нижнем углу; позиция и размер сохраняются.
- Слева — категории, справа — функции текущей категории с поиском по всем функциям.
- `*` слева от функции добавляет её в **Favorites** (быстрый доступ), список **Recent** показывает недавно использованные.
- Подпись справа от названия функции — горячая клавиша (настраивается в Geode: Mods → NEBULA → Settings).
- Внизу: версия, статус (уровень/практика/реплей), измеренный FPS и частота монитора.

## Профили (вкладка Profiles)

| Профиль | Что делает |
|---|---|
| **CLEAN SLAYER** | Отключает частицы, вспышки, пульсы, молнии, тряску, декоративные эффекты и громкие звуки. Трейлы игрока и волны сохраняются. |
| **PRACTICE** | Auto Practice, StartPos + память позиции, авто-чекпоинты, хитбоксы, счётчики, Frame Stepper. |
| **MAX TRAINER** | Noclip, Speedhack, Jump Hack, автокликер, FPS/TPS bypass, траектории, вся диагностика. |
| **DEFAULT** | Все игровые функции выключены (Safe Mode включён). |

Свой профиль сохраняется кнопкой *Save Custom Profile* (в конфиг подгружаются все настройки).

## Конфигурация и макросы (файлы в папке сохранения мода)

Папка сохранения: откройте свойства мода в Geode — там отображается путь save dir (`%LOCALAPPDATA%\Geode\...` внутри profile).

- `nebula-config.ini` — экспорт/импорт всей конфигурации (импорт сначала делает копию в `nebula-config-backup.ini`).
- `custom-profile.ini` — пользовательский профиль.
- `favorites.ini`, `recent.ini` — избранное и недавние функции меню.
- `startpos.ini` — запомненные стартовые позиции по уровням.
- `macros/<slot>.csv` — макросы. Имя слота: Mods → NEBULA → Settings → *Macro Slot Name* (по умолчанию `last`).
  - Экспорт макроса: кнопка *Export Macro* создаёт `export-<slot>.csv` в корне папки сейва.
  - Импорт: положите файл как `import-<slot>.csv` туда же и нажмите *Import Macro*.

## Безопасность и честность

- Safe Mode включён по умолчанию: любая читерская функция помечает попытку TEST.
- Никаких сетевых запросов: мод не отправляет данные наружу.
- Часть функций из исходного ТЗ помечена **Unsupported** в меню и в `FEATURES_RU.md` с объяснением причин — они не являются фальшивыми переключателями.

## Сборка из исходников

См. `INSTALL_RU.md`, раздел «Сборка».

## Лицензия

Оригинальный код NEBULA — см. `LICENSE.txt`. Сторонняя совместимость и правила платформ соблюдаются.

**English**
# NEBULA Ultimate v1.0.0

A practice and clean-visual toolkit for Geometry Dash 2.2091 (Windows x64), built for Geode SDK 6.1.0.

> All cheating features used in Safe Mode mark the attempt as **TEST** — the game displays this indicator on screen.
>
> NEBULA does not falsify online records, stars, or leaderboard results.

## Installation

1. Install Geode (if you haven't already) and launch Geometry Dash once.
2. In Geode, go to **Mods → Install from file** and select `NEBULA.geode`.
3. Restart the game. Open the menu by pressing **F6**.

For detailed instructions, see `INSTALL_RU.md`.

## Menu

- Open/close: **F6**. While the menu is open, game input is blocked (clicking menu elements will not trigger jumps).
- The window can be dragged by its header. Its size can be changed using the handle in the bottom-right corner. Position and size are saved automatically.
- The left panel contains categories, while the right panel displays the features in the selected category, with a search function covering all features.
- Click the `*` next to a feature to add it to **Favorites** for quick access. The **Recent** list displays recently used features.
- The label to the right of each feature name shows its hotkey. Hotkeys can be customized in Geode: Mods → NEBULA → Settings.
- The bottom bar displays the version, current status (level/practice/replay), measured FPS, and monitor refresh rate.

## Profiles (Profiles tab)

| Profile | Description |
|---|---|
| **CLEAN SLAYER** | Disables particles, flashes, pulses, lightning, screen shake, decorative effects, and loud sound effects. Player and wave trails are preserved. |
| **PRACTICE** | Auto Practice, StartPos + position memory, automatic checkpoints, hitboxes, counters, and Frame Stepper. |
| **MAX TRAINER** | Noclip, Speedhack, Jump Hack, Auto Clicker, FPS/TPS Bypass, trajectories, and all diagnostic features. |
| **DEFAULT** | All gameplay modifications are disabled (Safe Mode enabled). |

Save your own profile using the **Save Custom Profile** button. All settings are stored in the configuration.

## Configuration and Macros (files in the mod's save directory)

Save directory: Open the mod's properties in Geode to see the save directory path (inside `%LOCALAPPDATA%\Geode\...` for the active profile).

- `nebula-config.ini` — exports/imports the complete configuration. Importing first creates a backup named `nebula-config-backup.ini`.
- `custom-profile.ini` — user-created profile.
- `favorites.ini`, `recent.ini` — menu favorites and recently used features.
- `startpos.ini` — saved start positions for individual levels.
- `macros/<slot>.csv` — macro files. The slot name can be configured in Mods → NEBULA → Settings → **Macro Slot Name** (default: `last`).
  - **Export a macro:** The **Export Macro** button creates `export-<slot>.csv` in the root of the save directory.
  - **Import a macro:** Place the file in the save directory as `import-<slot>.csv`, then click **Import Macro**.

## Safety and Fair Play

- Safe Mode is enabled by default: every cheating feature marks the attempt as **TEST**.
- No network requests: the mod does not send any data externally.
- Some features from the original specification are marked **Unsupported** in the menu and in `FEATURES_RU.md`, with explanations of why they cannot be implemented. These are not fake or non-functional toggles.

## Building from Source

See `INSTALL_RU.md`, section **Building**.

## License

The original NEBULA code is covered by the license specified in `LICENSE.txt`. Third-party compatibility requirements and platform rules are respected.

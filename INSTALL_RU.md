# Установка и сборка NEBULA v1.0.0

## Требования

- Geometry Dash **2.2091** (Windows x64)
- Geode loader (любой профиль)
- Для сборки из исходников: Geode SDK **6.1.0**, CMake ≥ 3.29, Ninja, Visual Studio 2022 (Build Tools, workload «Desktop development with C++», Windows SDK)

## Установка готового мода (рекомендуется)

1. Откройте Geometry Dash → Geode → **Mods**.
2. **Install from file** → выберите `NEBULA.geode` из этого релиза.
3. Перезапустите игру.
4. Меню: клавиша **F6**. Горячие клавиши остальных функций: Geode → Mods → NEBULA → Settings (по умолчанию F1–F12 для основных).

Удаление: Geode → Mods → NEBULA → Uninstall. Настройки в папке сохранения мода при желании можно удалить вручную.

## Проверка установки

- После перезапуска в подвале меню видно `NEBULA v1.0.0 | Geode 6.1.0 | GD 2.2091`.
- Включите *Safe Mode* (по умолчанию включён): читерские функции пометят попытку как TEST — это нормально и видно в игре.

## Сборка из исходников (Windows)

```bat
:: 1. Установите Geode SDK и укажите путь (пример):
set GEODE_SDK=C:\Users\user\Documents\Geode

:: 2. Настройка (нужен генератор Ninja и компилятор MSVC x64)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo

:: 3. Сборка — на выходе build\NEBULA.geode (имя из mod.json/setup_geode_mod)
cmake --build build
```

Подробнее про установку SDK: `geode sdk install` (Geode CLI) ставит SDK и привязки подтягиваются при конфигурации CMake автоматически.

> Если локально нет MSVC/Windows SDK: используйте официальный Geode Docker образ или GitHub Actions (в проекте есть workflow `.github/workflows/build-windows.yml`).

## Установка собранного локально .geode для теста

```bat
geode profile install-mod <profile> build\*.geode
:: или через UI: Geode -> Mods -> Install from file
```

Имена профилей: `geode profile list`.

## Известные особенности

- FPS Bypass меняет только целевой интервал кадров; выше частоты монитора FPS не будет.
- TPS Bypass — экспериментальный: на слабых CPU возможны просадки; защита от «спирали смерти» ограничивает работу.
- Макросы чувствительны к TPS/speedhack: записывайте и воспроизводитесь в одинаковых условиях.
- Кастомные хитбоксы для повёрнутых объектов — приближение; встроенный debug точнее.

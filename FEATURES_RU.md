# NEBULA v1.0.0 — матрица функций

Статусы: **Реализовано** — есть действующий код на проверенных API SDK 6.1.0 / GD 2.2091.
**Частично** — работает с оговорками (указаны). **Unsupported** — в меню отключено с причиной, переключателя-обманки нет.

## Gameplay

| Функция | Статус | Примечание |
|---|---|---|
| Noclip | Реализовано | Пропуск `destroyPlayer`, кроме античит-шипа |
| Safe Noclip | Реализовано | При смертельном ударе возврат на последнюю «земляную» позицию |
| Accuracy Noclip | Реализовано | Как Noclip + счётчик «должен был умереть» с процентами (оверлей) |
| No Death | Реализовано | Отключает даже античит-шип |
| Speedhack 0.1x–5.0x | Реализовано | Масштаб CCScheduler во время уровня |
| Speedhack presets | Реализовано | Вкладка Level Tools: 0.5/1.0/1.5/2.0 + цикл по F9 |
| Instant Complete | Реализовано | Штатное завершение, попытка помечается TEST |
| Start Position Switcher | Реализовано | F2/F3, список StartPos-объектов уровня |
| StartPos Memory | Реализовано | Позиция на уровень в `startpos.ini` |
| Practice Mode Tools | Реализовано | Переключение практики кнопкой/хоткеем |
| Auto Practice | Реализовано | При входе в уровень |
| Jump Hack | Реализовано | Форсирование флагов земли перед прыжком (экспериментально) |
| Death Counter | Реализовано | Оверлей |
| Completion Statistics | Реализовано | Сессия: попытки/смерти/лучший %/прыжки |
| Attempt Counter | Реализовано | Оверлей (сессионный) |
| Progress Display | Реализовано | Оверлей % |
| Reset on Death | Реализовано | Мгновенный `resetLevel` при смерти |
| Auto Retry | Реализовано | После смерти — с начала (в практике чекпоинты сбрасываются) |
| Auto Checkpoint | Реализовано | `markCheckpoint` по таймеру в практике |
| Level Progress Tracker | Реализовано | Сессионный лучший процент + текущий % |
| Player Position/State Info | Реализовано | Оверлей (вкладка Player) |
| Platformer Practice Tools | Реализовано | Авто-чекпоинты в платформенных уровнях при включённой опции |

## Player

| Функция | Статус |
|---|---|
| Разделение P1/P2, дуал-инфо | Реализовано (позиция P2, автокликер P2, хитбоксы P2) |
| Хитбоксы игрока | Реализовано (OBB в кастомном оверлее и встроенном debug) |
| Wave trajectory | Реализовано (точные 45°) |
| Ship trajectory | Частично: симуляция по скорости и гравитации, тяга при удержании — приближение |
| Cube jump indicators | Реализовано (точки прыжков P1) |
| Позиция/поворот/скорость/гравитация | Реализовано (оверлей) |
| Collision diagnostics | Реализовано (последний объект удара, debug-статус, число чекпоинтов) |

## Visuals — Clean Slayer

| Функция | Статус | Примечание |
|---|---|---|
| No Particles | Реализовано | Пропуск `CCParticleSystemQuad::draw` в уровне |
| No Death Effect | Реализовано | `PlayerObject::playDeathEffect` |
| No Death Particles | Реализовано | Тот же хук (эффект неотделим от частиц) |
| No Respawn Flash | Реализовано | `PlayerObject::playSpawnEffect` |
| No Glow | Реализовано | `GameObject::playShineEffect` + скрытие glow-спрайтов игрока |
| No Dash Fire | Реализовано | Скрытие `m_dashFireSprite`/`m_dashParticles` с восстановлением |
| No Robot Fire | Реализовано | Скрытие `m_robotBurstParticles` |
| No Swing Fire | Реализовано | Скрытие swing-fire спрайтов |
| No Orb Effects / No Orb Rings | Реализовано | `PlayerObject::spawnCircle` (круговые волны орб) |
| No Portal Effects / Circles | Реализовано | `PlayerObject::spawnPortalCircle` |
| No Portal Lightning | Реализовано | `GJBaseGameLayer::lightningFlash` (8-arg) |
| No Camera Shake | Реализовано | `shakeCamera` |
| No Camera Rotation | Реализовано | `GJBaseGameLayer::updateScreenRotation` |
| No Extra Level Effects | Реализовано | Глиттер + фейерверки + эффект завершения |
| No Pulse | Реализовано | `GJEffectManager::runPulseEffect` → nullptr |
| No Background/Ground Flash | Реализовано | `PlayLayer::updateColor`: мгновенная смена цвета BG(1000)/Ground(1001) |
| No Explosion Effects | Реализовано | Смерть-эффект + эффект завершения |
| No Screen Flash | **Unsupported** | `GJBaseGameLayer::playFlashEffect` в 2.2091 — inline-функция; Geode прямо запрещает хукать такие методы (static_assert в modify-заголовке) |
| No Transition Effects | Реализовано | Длительность `CCTransitionFade` = 0 |
| No Trigger Effects | Реализовано | `spawnParticleTrigger(int,...)` |
| No Text Popups | **Unsupported** | Нет стабильного публичного API всплывающего текста триггеров в 2.2091 |
| No Level Notifications | **Unsupported** | Внутриуровневых уведомлений в GD нет; Geode-уведомления принадлежат другим модам |
| No Decorative Effects | Реализовано | Глиттер + фейерверки + завершение |
| No Mirror | Реализовано | `toggleFlipped` |
| Disable All Extra Effects | Реализовано | Кнопка: все No-* визуалы = ON; трейлы не затрагиваются |

## Hitboxes

| Функция | Статус |
|---|---|
| Built-in debug hitboxes | Реализовано (штатная отладочная отрисовка) |
| Hitboxes on Death | Реализовано (обе системы) |
| Custom overlay: Player (OBB) | Реализовано |
| Custom overlay: Objects/Hazards/Orbs/Portals/Solids/Triggers | Реализовано (классификация по `m_objectType` + `isTrigger()`, прямоугольники `getObjectRect()`) |
| Цвет (индекс 0–7), Opacity, Thickness | Реализовано |
| Visibility Distance | Реализовано |
| Collision Debug Mode | Реализовано (диагностика на экране) |

Ограничение: кастомный оверлей рисует прямоугольники в координатах родителя объектов; для сильно повёрнутых объектов это приближение (встроенный debug точнее).

## FPS / TPS

| Функция | Статус |
|---|---|
| FPS Bypass + Custom FPS (60–360) | Реализовано (`setAnimationInterval`, восстановление при выключении) |
| FPS Counter | Реализовано (EMA по dt) |
| TPS Bypass + Custom TPS (240–1000) | Экспериментально реализовано (подшаги с лимитом 14 мс/64 шага за кадр) |
| TPS Counter | Реализовано |
| Frame Stepper / Frame Advance | Реализовано (1 тик = 1/240 или 1/TPS) |
| Frame Freeze | Реализовано |
| Delta/Frame Time Display | Реализовано |
| Timing Diagnostics | Реализовано (оверлеи FPS/TPS/ms) |
| Refresh Rate Information | Реализовано (Win32 `EnumDisplaySettingsW`, подвал и About) |

Реальный FPS не может превышать возможности монитора/GPU — мод меняет только целевой интервал кадров.

## Automation

| Функция | Статус |
|---|---|
| Auto Clicker (P1/P2, dual) | Реализовано |
| CPS / Min / Max / Randomized | Реализовано |
| Auto Hold / Release | Реализовано |
| Click Delay (ticks) | Реализовано |
| Input Visualizer | Реализовано |
| Macro Recorder | Реализовано (тик-точные события `handleButton`, слоты `macros/<slot>.csv`) |
| Macro Playback / Save / Import / Export | Реализовано (файлы в папке сейва, см. README) |
| Replay Pause/Resume, Speed, Step | Реализовано |
| Replay Timeline | Частично: статус реплея в подвале меню; отдельной шкалы времени нет |
| Click History | Реализовано (счётчик кликов/прыжков сессии) |
| Click Between Frames | **Unsupported** | Требуется прогноз физики за пределами кадра; корректного API в SDK нет |

Макрос — это воспроизведение записанного ввода, а не самостоятельное прохождение уровня.

## Practice

| Функция | Статус |
|---|---|
| StartPos Manager (Save/Load/Multiple) | Реализовано |
| Checkpoint Manager/Browser | Реализовано (поставить/удалить/очистить/загрузить; счётчик в диагностике) |
| Practice Speed Presets | Реализовано (Level Tools) |
| Practice Death Statistics | Реализовано |
| Segment Practice | Реализовано (StartPos) |
| Practice Session Timer | Реализовано |
| Progress/Attempt Comparison | Реализовано (лучший % сессии) |

## Audio

| Функция | Статус |
|---|---|
| Mute Death Sound | Реализовано (`explode_11.ogg`) |
| Mute Extra SFX / Level SFX | Реализовано (`playEffect` в уровне; музыка не трогается) |
| Mute Level Effect Audio | Реализовано (`activatedAudioTrigger`) |
| Individual SFX Volume | Реализовано для эффектов с параметром громкости (`sfx-volume`) |
| Music Volume | Реализовано (`setBackgroundMusicVolume` с восстановлением исходной) |
| Mute Respawn Sound | **Unsupported** — нет стабильного имени/категории файла |
| Mute Portal/Orb/Dash SFX | **Unsupported** — SFX-библиотека GD состоит из числовых ID (`sXXXX.ogg`) без категорий |

## Settings / Profiles / Прочее

| Функция | Статус |
|---|---|
| Хоткеи функций, режим Toggle | Реализовано (keybind-настройки Geode; F6/F1–F12 по умолчанию, остальные можно назначить) |
| Hold-режим хоткеев | Частично: Geode keybind API даёт down/up события, но все привязки мода — toggle по нажатию |
| Conflict detection | Частично: Geode показывает конфликты при назначении в своём UI; собственная проверка дублей в меню не делается |
| Custom keybind editor | Реализовано средствами Geode Settings |
| Save / Auto Save | Реализовано (Geode сохраняет настройки сам) |
| Reset / Import / Export / Backup | Реализовано (INI в папке сейва; автобэкап при импорте) |
| Profile Manager (+Rename/Duplicate/Delete) | Реализовано в объёме: 4 пресета + 1 пользовательский профиль (Save/Load). Полноценного менеджера нескольких профилей с переименованием нет — **частично** |
| Theme / UI Scale / Transparency | Реализовано |
| Menu Position/Size | Реализовано (drag + resize, сохранение) |
| Search Settings | Реализовано (поиск по функциям меню; поиск по настройкам Geode — штатными средствами) |
| Search All / Favorites / Recently Used / Quick Toggle | Реализовано (поиск, * Favorites, Recent) |
| Cosmetics: Tint / Visual Scale | Экспериментально реализовано (только визуал иконки P1) |
| Debug Console | Частично: *Copy Debug Info to Geode Log* пишет диагностику в лог Geode; отдельной консоли нет |
| Error Notifications | Реализовано (Notification мода при ошибках действий) |
| Mod/SDK/Game Version Info | Реализовано (About) |
| Feature Compatibility Status | Частично: статусы Unsupported показаны прямо в меню |

## Технический статус сборки

- `.geode` собирается локально (MSVC 2022 + Geode SDK 6.1.0, CMake + Ninja) и проверяется установкой в Geode и запуском игры.
- Если конкретная функция требует API, отсутствующего в заголовках 2.2091, она помечена Unsupported выше, а не оставлена «фальшивым» переключателем.

# CHANGELOG

## v1.0.0 — 2026-12-19

Полная переработка NEBULA (на базе v0.6.0) в модульный мод с большим меню в стиле Mega Hack
(собственная реализация интерфейса, без чужих ресурсов).

### Меню
- Плавающее перетаскиваемое окно с изменением размера, сохранением позиции/размера, прозрачностью, масштабом и тремя темами.
- Категории: Gameplay, Player, Visuals, Hitboxes, FPS/TPS, Automation, Practice, Level Tools, Audio, Cosmetics, Settings, Profiles, About + Favorites/Recent.
- Поиск по всем функциям, избранное, недавние, подписи горячих клавиш, описания, подвал со статусом/FPS/частотой монитора.
- Игровой ввод блокируется при открытом меню.

### Новые функции
- Safe Noclip, Accuracy Noclip (счётчик would-die %), No Death, Reset on Death, Auto Retry.
- Speedhack 0.1x–5.0x и пресеты скорости.
- Оверлеи: смерти, попытки, прогресс, статистика сессии, FPS, TPS, время кадра, ввод, позиция/скорость/поворот/гравитация, диагностика столкновений.
- Траектории волны (точная 45°) и корабля (приближённая), индикаторы прыжков куба.
- Кастомный хитбокс-оверлей с фильтрами по типам объектов, цветом, прозрачностью, толщиной и дистанцией.
- Clean Slayer визуалы: No Dash/Robot/Swing Fire, No Orb Rings/Effects, No Portal Effects/Circles/Lightning, No Camera Rotation, No Pulse, No BG/Ground Flash, No Explosion/Screen Flash, No Trigger Effects, No Decorative Effects, кнопка Disable All Extra Effects.
- Frame Freeze, FPS/TPS счётчики, отображение времени кадра и частоты монитора.
- Автокликер: Min/Max/Random CPS, P1/P2 раздельно, Click Delay, Auto Hold.
- Макросы: именованные слоты, Export/Import через файлы, Replay Pause/Step/Speed.
- Practice: авто-чекпоинты (и платформенные), менеджер чекпоинтов, таймер сессии, сравнение прогресса, память StartPos по уровням.
- Audio: Mute SFX-триггеров, SFX Volume, Music Volume с восстановлением.
- Cosmetics: Tint P1 и визуальный масштаб иконки (экспериментально).
- Конфигурация: Export/Import с бэкапом, Reset, пользовательский профиль, Debug Info в лог Geode.
- Профили: CLEAN SLAYER, PRACTICE, MAX TRAINER, DEFAULT.

### Честные ограничения (Unsupported)
- No Text Popups, No Level Notifications, Click Between Frames, гранулярные мьюты Respawn/Portal/Orb/Dash SFX — помечены Unsupported в меню и FEATURES_RU.md с причинами (нет стабильного API / числовые ID звуков).

### Исправления относительно v0.6.0
- Код разбит на модули: `src/nebula.hpp`, `src/main.cpp` (движок и хуки), `src/menu.cpp` (UI).
- Расширены диапазоны настроек (скорость до 5.0x), синхронизация ключей C++ ↔ mod.json проверяется скриптом.
- Восстановление громкости музыки, косметики и fire-спрайтов при выключении функций и выгрузке мода.

## v0.6.0 (предыдущий релиз)
- Базовое ядро: Noclip, Speedhack, FPS/TPS bypass, автокликер, хитбоксы, макросы, пресеты, StartPos switcher, Clean Slayer (базовый).

# Hyprland config

Личная конфигурация Hyprland (проверено на **Hyprland 0.57.2**). Основной конфиг написан на **Lua** (`hyprland.lua`). Обои — шейдерные, через `hyprglaze` (по экземпляру на монитор). Воркспейсы разделены по мониторам с помощью Lua-пакета **split-monitor-workspaces**.

## Файлы

| Файл | Назначение |
| --- | --- |
| `hyprland.lua` | Основной конфиг: загрузка локальных настроек, автозапуск, ввод, оформление, бинды, правила окон |
| `hyprland.conf` | Пустой файл-заглушка Hyprland 0.57 (вся конфигурация — в `hyprland.lua`) |
| `local.lua` | Локальные настройки машины: переменные окружения и мониторы (в git не попадает) |
| `local.lua.example` | Шаблон для `local.lua` |
| `hyprglaze.toml` | Настройки шейдерных обоев (`hyprglaze`; в git не попадает) |
| `hyprlock.conf` | Экран блокировки (`hyprlock`): фон, часы, поле пароля, индикатор раскладки |
| `plugins/split-monitor-workspaces/` | Lua-пакет `split-monitor-workspaces` — независимые воркспейсы на каждом мониторе (в git не попадает) |

При первом запуске на новой машине создайте локальный конфиг из шаблона:

```bash
cp ~/.config/hypr/local.lua.example ~/.config/hypr/local.lua
```

`local.lua` и `plugins/` находятся в `.gitignore`, поэтому правки мониторов и окружения
не попадают в репозиторий, а пакет `split-monitor-workspaces` устанавливается отдельно
(см. раздел «Воркспейсы»).

## Мониторы

Мониторы задаются в `local.lua` (поле `monitors`). Порядок записей определяет
приоритет мониторов для `split-monitor-workspaces`. Текущая конфигурация:

| Выход | Режим | Позиция | Масштаб |
| --- | --- | --- | --- |
| `HDMI-A-1` | `1920x1080@60` | `0x0` | 1 |
| `DP-1` | `1920x1080@75` | `1920x0` | 1 |

## Воркспейсы (split-monitor-workspaces)

Вместо глобальных воркспейсов Hyprland используется Lua-пакет
[`split-monitor-workspaces`](https://github.com/zjeffer/split-monitor-workspaces):
на каждом мониторе свой набор из **10 воркспейсов** с независимой нумерацией.

Для текущей конфигурации:

- `HDMI-A-1` → воркспейсы `1–10`
- `DP-1` → воркспейсы `11–20`

Подключение в `hyprland.lua` (приоритет берётся из порядка мониторов в `local.lua`):

```lua
package.path = package.path .. ";./?.lua;./?/init.lua"
local smw = require("plugins.split-monitor-workspaces")

local priority = localconf.monitor_priority or {}
if #priority == 0 then
    for _, m in ipairs(localconf.monitors or {}) do
        priority[#priority + 1] = m.output
    end
end

smw.setup({
    workspace_count = 10,
    monitor_priority = priority,
    enable_persistent_workspaces = true,
    keep_focused = true,
})
```

Если нужно задать приоритет, отличный от порядка записей в `monitors`, укажите
`monitor_priority` в `local.lua` явно.

Установка / обновление пакета:

```bash
# установка (ветка должна соответствовать мажорной версии Hyprland)
mkdir -p ~/.config/hypr/plugins
git clone -b release/0.57.x https://github.com/zjeffer/split-monitor-workspaces \
  ~/.config/hypr/plugins/split-monitor-workspaces

# обновление
git -C ~/.config/hypr/plugins/split-monitor-workspaces pull
```

> C++-версия плагина через `hyprpm` в Hyprland ≥ 0.57 устарела и не используется.

## Окружение

Переменные окружения задаются в `local.lua` (поле `env`) и применяются через `hl.env`:

```lua
env = {
    LIBVA_DRIVER_NAME         = "nvidia",
    __GLX_VENDOR_LIBRARY_NAME = "nvidia",
    NVD_BACKEND               = "direct",
    XCURSOR_SIZE              = "24",
},
```

- `LIBVA_DRIVER_NAME=nvidia`, `__GLX_VENDOR_LIBRARY_NAME=nvidia`, `NVD_BACKEND=direct` — аппаратное ускорение и корректная работа на NVIDIA.
- `XCURSOR_SIZE=24` — размер курсора.

После изменения `local.lua` выполните `hyprctl reload` — переменные применятся только
к процессам, запущенным после перезагрузки конфига.

## Автозапуск

При старте Hyprland (`hyprland.start`) запускаются:

- `systemctl --user start hyprpolkitagent` — агент аутентификации Polkit;
- `mako` — демон уведомлений;
- `hyprglaze --output <монитор>` — шейдерные обои, отдельный экземпляр на каждый монитор
  из `localconf.monitors` (с задержкой 1 с, чтобы Hyprland успел подняться);
- `~/.config/eww/scripts/start.sh <монитор> <индекс>` — виджеты (отдельный бар на каждый монитор).

При старте (через таймер 1 с) и при смене фокуса монитора (`monitor.focused`) в `eww`
отправляется переменная `active_monitor` с именем активного монитора.

## Ввод

- Раскладки: `us,ru`, переключение — `Win+Space` (`grp:win_space_toggle`).
- NumLock включён по умолчанию.
- Мышь: чувствительность `-0.2`, профиль ускорения `flat` (без акселерации).

## Оформление

- Толщина границ — 2, внутренние отступы — 5, внешние — 10.
- Активная граница — `rgb(d6acff)`, неактивная — `rgb(392b4d)`.
- Скругление углов — 10.
- Анимации `layersIn` (popin 90%) и `layersOut` (fade).

## Горячие клавиши

Основной модификатор — `SUPER` (`mainMod`).

| Комбинация | Действие |
| --- | --- |
| `SUPER + Q` | Терминал (`kitty`) |
| `SUPER + R` | Меню приложений (`~/.config/wofi/launch.sh`) |
| `SUPER + C` | Закрыть окно |
| `SUPER + L` | Заблокировать экран (`hyprlock`, см. «Экран блокировки») |
| `SUPER + P` | Скриншот области экрана в буфер обмена (`hyprshot`, см. «Скриншоты») |
| `SUPER + F` | Полноэкранный режим (toggle) |
| `SUPER + V` | Плавающее окно (toggle) |
| `SUPER + SHIFT + E` | Выйти из Hyprland |
| `SUPER + ←/→/↑/↓` | Перемещение фокуса |
| `SUPER + 1..0` | Воркспейс 1..10 на активном мониторе |
| `SUPER + SHIFT + 1..0` | Переместить окно на воркспейс 1..10 активного монитора (без смены фокуса) |
| `SUPER + Mouse5` | Предыдущий воркспейс на активном мониторе |
| `SUPER + Mouse4` | Следующий воркспейс на активном мониторе |
| `SUPER + ЛКМ` (drag) | Перетаскивание окна |
| `SUPER + ПКМ` (drag) | Ресайз окна |

## Скриншоты

`SUPER + P` запускает `hyprshot` в режиме выделения области:

```bash
hyprshot -m region --clipboard-only
```

- экран затемняется — выделите область мышью, снимок сразу попадает в буфер обмена;
- `Esc` или ПКМ во время выделения отменяют захват, буфер не меняется;
- файл на диск не сохраняется (`--clipboard-only`);
- после копирования `mako` показывает уведомление.

`hyprshot` использует `grim`, `slurp` и `wl-copy`, поэтому работает нативно под Wayland.

## Правила окон

Для всех окон (`class = ".*"`) подавляется событие `maximize` — окна не разворачиваются по «максимизации».

## Обои

Обои рисует **`hyprglaze`** — демон шейдерных/динамических обоев. Запускается из
`hyprland.lua` отдельным процессом на каждый монитор (`hyprglaze --output <монитор>`).
Настройки читаются из `~/.config/hypr/hyprglaze.toml` (если файла нет — используются
значения по умолчанию); файл локальный и в репозиторий не входит. Эффект задаётся в
конфиге или флагом `--effect`, тема — `--set-theme` (сохраняется в конфиг), изменения
подхватываются на лету.

Мониторы берутся из `localconf.monitors` в `local.lua`: если монитора нет в списке или
он подключён после старта Hyprland, отдельный экземпляр `hyprglaze` для него не
запустится, и фон на нём останется пустым. Статичной подложки (например, `hyprpaper`)
больше нет.

## Экран блокировки

`SUPER + L` запускает `hyprlock`, который читает `hyprlock.conf`:

- фон — `path = screenshot` (снимок текущего рабочего стола, включая шейдерные обои),
  с блюром, затемнением (`brightness = 0.55`) и вибрацией; запасной цвет — `rgba(191724ff)`;
- часы (обновление раз в секунду) и дата (`ru_RU.UTF-8`), шрифт `JetBrainsMono Nerd Font`;
- поле пароля с сообщениями о неверном пароле и включённом Caps Lock;
- индикатор раскладки `$LAYOUT[EN,RU]` — клик по нему переключает раскладку
  (`hyprctl switchxkblayout all next`).

## Перезагрузка конфига

```bash
hyprctl reload                # перечитать конфиг
hyprctl configerrors          # показать ошибки, если что-то не применилось
```

При `reload` также перечитывается `local.lua`. Если в нём синтаксическая ошибка,
причина выводится в лог Hyprland, а конфиг продолжает работать без локальных настроек.

`hyprglaze` перечитывает `hyprglaze.toml` на лету. Если нужно перезапустить экземпляры
(например, после смены набора мониторов), завершите старые процессы и запустите заново:

```bash
pkill hyprglaze
hyprglaze --output HDMI-A-1 &
hyprglaze --output DP-1 &
```

## Зависимости

`hyprland`, `hyprglaze` (AUR `hyprglaze-git` или сборка из исходников;
требует Hyprland 0.55+ с `hyprland.lua`), `hyprlock`, `kitty`, `wofi`, `mako`, `eww`,
`hyprpolkitagent` (через systemd-пользовательский сервис),
`hyprshot` (снимки области в буфер обмена; подтягивает `grim`, `slurp`, `wl-clipboard`,
`jq` и `libnotify`), шрифт `JetBrainsMono Nerd Font` (для `hyprlock`), а также `git` — для установки
Lua-пакета `split-monitor-workspaces`.

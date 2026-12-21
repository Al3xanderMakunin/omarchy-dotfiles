# Настройки Omarchy

Снимок пользовательских настроек Omarchy 4.6.1-1. Тема не фиксируется, обои — [`wallpapers/libregate-light.png`](wallpapers/libregate-light.png).

В `.config/` сохранены настройки Hyprland, панели и меню Omarchy, раскладки XKB, хуки смены темы и шрифта, плагин эмодзи с русским поиском, конфигурации терминалов, btop, Lazygit и Starship.

## Восстановление

Сделайте резервную копию соответствующих файлов на целевой машине и перенесите нужные файлы из `.config/` в ваш каталог `~/.config/`. Проверьте настройки мониторов в `hypr/monitors.lua`, `omarchy/shell.json` и `omarchy/station/config.json` перед переносом на компьютер с другими дисплеями. Для переключения раскладок через Caps Lock и Compose через Shift + Caps Lock нужны оба файла из `.config/xkb/`.

Перед применением настроек панели установите нужные сторонние плагины из `bar.layout` и `plugins` в `omarchy/shell.json`. Снимок использует Lock Explorer вместо встроенного экрана блокировки. Ссылка на панель Superwhisper рассчитана на установку приложения в `/opt/superwhisper`.

Для сочетаний клавиш Spaces установите плагин `com.t4t5.spaces`. Его установщик создаёт ссылку `hypr/omarchy-spaces.lua`. Для настроек Station понадобится плагин `yakumy.station`.

Чтобы применить обои, выполните из корня репозитория:

```sh
mkdir -p ~/Pictures/Wallpapers
cp wallpapers/libregate-light.png ~/Pictures/Wallpapers/
omarchy theme bg set ~/Pictures/Wallpapers/libregate-light.png
```

В Station включено следование теме. Локальные пути к кэшу закреплённых обоев и профилей исключены из снимка. Хук `10-owe-sync` использует `socat` и обращается к сокету работающего демона `owe`. Хуки `omazed` требуют установленного пакета `omazed`. Пункты меню Help, Package и AUR используют команды `omarchy-help` (из плагина Archy, `io.github.respira-crece-lidera.archy`) и `omarchy-pkg-browse`; в снимок они не входят.

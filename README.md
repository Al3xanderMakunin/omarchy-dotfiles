# Настройки Omarchy

Снимок пользовательских настроек Omarchy 4.6.0-1. Активная тема — Catppuccin Latte, фон — `1-color-fade.webp`.

В `.config/` сохранены настройки Hyprland, панели и меню Omarchy, раскладки XKB, пользовательский хук смены темы, конфигурации терминалов, btop, Lazygit и Starship.

## Восстановление

Сделайте резервную копию соответствующих файлов на целевой машине и перенесите нужные файлы из `.config/` в ваш каталог `~/.config/`. Проверьте настройки мониторов в `hypr/monitors.lua`, `omarchy/shell.json` и `omarchy/station/config.json` перед переносом на компьютер с другими дисплеями. Для переключения раскладок через Caps Lock и Compose через Shift + Caps Lock нужны оба файла из `.config/xkb/`.

Перед применением настроек панели установите Station (`yakumy.station`), OmaDeploy (`makunin.omadeploy`), OmaLauncher (`io.github.simonschubert.omalauncher`), Radar (`com.omastorm.radar`), OmaControl (`io.github.twiking.omacontrol`), OmaCast (`typecraft.omacast`), Lock Explorer (`io.github.sirjul1337.lock-explorer`) и OmAlt-Tab (`io.github.codesmith28.omalt-tab`). В этом снимке Lock Explorer заменяет встроенный `omarchy.lock`. Ссылка на панель Superwhisper рассчитана на установку приложения в `/opt/superwhisper`.

Чтобы применить тему и фон, выполните:

```sh
omarchy theme set "Catppuccin Latte"
omarchy theme bg set "$(omarchy theme dir catppuccin-latte)/backgrounds/1-color-fade.webp"
```

В Station включено следование теме. Локальные пути к кэшу закреплённых обоев и профилей исключены из снимка. Хук `10-owe-sync` использует `socat` и обращается к сокету работающего демона `owe`.

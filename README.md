# Panel World Clock (Lite) — GNOME 50 fork

Fork of [Nei/gnome-shell-extension-panel-world-clock-lite](https://gitlab.gnome.org/Nei/gnome-shell-extension-panel-world-clock-lite)
(EGO [#946](https://extensions.gnome.org/extension/946/panel-world-clock-lite/)), v34.

Only change vs upstream: `"50"` added to `shell-version` in `metadata.json` so it
loads on GNOME Shell 50, which upstream hasn't marked supported yet. No code changes.

## Install
```
UUID=world_clock_lite@ailin.nemui
DEST=~/.local/share/gnome-shell/extensions/$UUID
git clone <this-repo> "$DEST"
glib-compile-schemas "$DEST/schemas"
# log out/in (Wayland), then:
gnome-extensions enable $UUID
```
Requires `gnome-clocks` (not the Flatpak/Snap build).

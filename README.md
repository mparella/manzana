# Manzana

![Manzana Global Menu Bar on Wayfire](docs/screenshot.png)

A macOS-style horizontal **Global Menu Bar** for **Wayland / Wayfire 0.11**, built as two lightweight patches for **Cairo-Dock 3.7.0** (`cairo-dock-core` + `cairo-dock-plug-ins`).

Works end-to-end on native Wayland (no XWayland required) with **both**:
- **Qt / KDE apps** (`kde-appmenu` / DBusMenu)
- **GTK apps** (`appmenu-gtk-module` and `gtk-shell` / `GMenuModel`)
- **All other apps** (clickable bold **App Name** window-control menu even when an app has no menu bar)

## What's Included

1. **`core/wayfire-appmenu-notify.patch`** (for `Cairo-Dock/cairo-dock-core` 3.7.0)
   - Fixes an async race on Wayfire where newly opened windows had `Global Menu` check for menus before Wayfire's IPC reply (`kde-appmenu-*` / `gtk-shell-*`) arrived. Re-notifies `NOTIFICATION_WINDOW_ACTIVATED` when menu properties arrive for the active window.
2. **`plugins/manzana-global-menubar.patch`** (for `Cairo-Dock/cairo-dock-plug-ins` 3.7.0)
   - Adds a transparent `gtk-layer-shell` `OVERLAY` strip (`namespace: manzana`) anchored to the top-left (`exclusive_zone = -1`, `keyboard_mode = NONE`) with a configurable System menu, bold interactive App Name window-control menu, and native horizontal `GtkMenuBar`.
   - Supports both KDE/DBusMenu (`libdbusmenu-gtk3`) and GNOME/GTK (`gtk_menu_bar_new_from_model` + `GDBusActionGroup`).
   - Pre-warms lazy submenus (`AboutToShow`) so first hover is never empty.
   - Skips no-op rebuilds on submenu `layout-updated` events so hovering dynamic submenus never breaks the Wayland grab.
   - Works around `appmenu-gtk-module` ignoring `com.canonical.dbusmenu.EventGroup` by calling `com.canonical.dbusmenu.Event` directly for `/menus/dbusmenu/` paths so native Wayland GTK3 menu clicks actually fire.
3. **`plugins/status-notifier-hidpi-scale.patch`** (for `Cairo-Dock/cairo-dock-plug-ins` 3.7.0)
   - Fixes an upstream HiDPI bug in `Status-Notifier` where tray icons (such as `nm-applet`) were double-downscaled to 1/4 area on scaled Wayland displays because `cairo_image_surface_get_width/height` wasn't divided by `cairo_surface_get_device_scale`.

---

## Install on Arch Linux (Recommended)

```bash
cd core && makepkg -si
cd ../plugins && makepkg -si
```

## Install from Source (Any Linux Distro)

Make sure you have `gtk-layer-shell`, `libdbusmenu-gtk3`, `libevdev`, `json-c`, `libsecret`, `extra-cmake-modules`, `wayland-protocols`, and (for classic GTK3 apps) `appmenu-gtk-module` installed.

```bash
# 1. Build & install patched cairo-dock-core 3.7.0
git clone --branch 3.7.0 --depth 1 https://github.com/Cairo-Dock/cairo-dock-core.git
cd cairo-dock-core
git apply ../core/wayfire-appmenu-notify.patch
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr -Denable-desktop-manager=False
cmake --build build -j"$(nproc)"
sudo cmake --install build
cd ..

# 2. Build & install patched cairo-dock-plug-ins 3.7.0
git clone --branch 3.7.0 --depth 1 https://github.com/Cairo-Dock/cairo-dock-plug-ins.git
cd cairo-dock-plug-ins
git apply ../plugins/manzana-global-menubar.patch
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

---

## Required Wayfire & Session Configuration

### 1. `~/.config/wayfire.ini`

Enable the required Wayfire 0.11 plugins (`ipc`, `ipc-rules`, `kde-appmenu`, `ext-toplevel`, `foreign-toplevel`), set `app_id_mode = full` so Wayfire exposes `wf-ipc-<id>` on toplevel handles, and launch Cairo-Dock **without** `appmenu-gtk-module` so it doesn't hide Manzana's own `GtkMenuBar`:

```ini
[core]
plugins = ... ipc ipc-rules kde-appmenu ext-toplevel foreign-toplevel ...

[workarounds]
app_id_mode = full

[autostart]
dock = env -u GTK_MODULES UBUNTU_MENUPROXY=0 cairo-dock
```

### 2. Wayfire Session Environment

Export these in your Wayfire session wrapper (so Qt/KDE and GTK3 apps publish their menus):

```bash
export QT_QPA_PLATFORMTHEME=kde
export GTK_MODULES=appmenu-gtk-module
export UBUNTU_MENUPROXY=1
```

### 3. Configuration (`~/.config/manzana.ini`)

Enable the **Global Menu** applet in Cairo-Dock. On first launch, Manzana auto-generates a clean distro-agnostic config file at **`~/.config/manzana.ini`**:

```ini
[Bar]
enabled=true
margin_left=10
margin_top=4
font_size=13
text_color=#f0f0f0
app_title_color=#ffffff
hover_bg=rgba(255, 255, 255, 0.18)
nerd_icons=false
hide_dock_icon=true
menu_font_family=sans-serif
# Dropdown menu theme: cairo (match Cairo-Dock) or gtk (system GTK3 theme)
menu_style=cairo

[SystemMenu]
enabled=true
label=☰
font_family=sans-serif
font_size=15

[SystemMenuItems]
# Order is preserved. Use value "-" for a separator.
About This Computer=...
Compositor Settings...=wcm
Applications...=fuzzel
sep1=-
Lock Screen=swaylock -f
Sleep=systemctl suspend
sep2=-
Log Out...=pkill -TERM -x wayfire
Restart...=systemctl reboot
Shut Down...=systemctl poweroff
```

- **App Name menu (all apps)**: Every focused window—even apps without a global menu—gets a clickable bold **App Name** menu with Minimize, Maximize/Unmaximize, Fullscreen, Keep Above / Normal Layer, Close, and Force Quit.
- **Nerd Font icons**: Set `nerd_icons=true`, `menu_font_family=Inter` (with `ttf-nerd-fonts-symbols` enabled in fontconfig), and customize `[SystemMenu]` `label` (e.g. `󰣇`) and `[SystemMenuItems]` labels with Nerd Font glyphs.
- **Hot-reload**: Edits to `[SystemMenuItems]` in `~/.config/manzana.ini` apply immediately on next click without restarting Cairo-Dock.

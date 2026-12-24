# linux

## gnome

### trackpad gestures

Trackpad gestures are configured using [libinput-gestures](https://github.com/bulletmark/libinput-gestures) and [ydotool](https://github.com/ReimuNotMoe/ydotool). To prevent Gnome's built in three finger swiping from conflicting, change `GESTURE_FINGER_COUNT` from 3 to 5 in `/usr/lib64/gnome-shell/libshell-18.so`.

### menu bar

Install the `gnome-terminal` and `gnome-shell-extension-user-theme` packages, reboot, enable the extension, and select `mytheme` in the extension prefs.

```
sudo dnf install gnome-shell-extension-user-theme gnome-terminal
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
gnome-extensions prefs user-theme@gnome-shell-extensions.gcampax.github.com
```

Examples:
- [Reddit thread that helped me get started](https://www.reddit.com/r/gnome/comments/1201ghg/top_bar_customization/)
- [Gist that lists all available options](https://gist.github.com/lidgnulinux/afa745d81004a051aee4ca93f12ecb6c)
- [Another custom gnome-shell.css](https://github.com/cmanallen/gnome-shell/blob/master/themes/refined-shell/gnome-shell.css)

#### tray icons

Tray icons were removed from a recent version of Gnome. To re-enable tray icons, install the `gnome-shell-extension-appindicator` package.

```
sudo dnf install gnome-shell-extension-appindicator
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
gnome-extensions prefs appindicatorsupport@rgcjonas.gmail.com
```

### keybindings

Running `~/dotfiles/linux/gnome/gsettings.sh` will configure most keybindings. To switch focus between windows and monitors, install the [focus changer](https://github.com/martinhjartmyr/gnome-shell-extension-focus-changer) gnome shell extension.

```
git clone https://github.com/martinhjartmyr/gnome-shell-extension-focus-changer.git $HOME/.local/share/gnome-shell/extensions/focus-changer@heartmire
gnome-extensions enable focus-changer@heartmire
gnome-extensions prefs focus-changer@heartmire
```

## proton-vpn

Launch Proton VPN automatically at login by symlinking `com.protonvpn.www.desktop` file to the autostart directory.

```
mkdir -p ~/.config/autostart
ln -s /var/lib/flatpak/app/com.protonvpn.www/current/active/export/share/applications/com.protonvpn.www.desktop ~/.config/autostart/
```

## applications

### steam

Use the following launch option to force a game to launch on the secondary monitor (only works for some games)

```
-sdl_displayindex 1
```

### runelite

Increase the size of the RuneLite menu when running on a 4k display.

```
flatpak run --env=GDK_SCALE=2 net.runelite.RuneLite
```

### discord

Prevent Discord from auto-updating by adding the following to `~/.config/discord/settings.json`.

```
{
  "SKIP_HOST_UPDATE": true
}
```

## casting

To prevent Wayland from dropping unfocused windows to 1 fps, launch google chrome with the following args.

```
--args --disable-gpu-vsync --disable-frame-rate-limit
```

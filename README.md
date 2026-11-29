# xdph-focused-picker

Press Discord's **Toggle Go Live** keybind on Hyprland and it streams the window you're focused on, with no picker popup. That's how it works on Windows.

It's a small custom picker for [xdg-desktop-portal-hyprland](https://github.com/hyprwm/xdg-desktop-portal-hyprland) (XDPH). When an app asks to share your screen, XDPH runs the picker. This one checks which window has focus and selects it automatically.

- **Focused window is a game, browser, etc.** → that window is shared right away.
- **Focused window is Discord** (you clicked *Share Your Screen* yourself) → your normal picker opens as usual.
- **Anything unexpected** (no focused window, window not shareable, missing tools) → your normal picker opens.

This only changes which window gets picked. Stream audio is handled by Discord itself.

## Requirements

- Hyprland with `xdg-desktop-portal-hyprland` (tested on XDPH 1.5.0, Hyprland 0.57.2)
- `bash`, `jq`
- Discord (stable, PTB, Canary, Flatpak) or Vesktop/Legcord, with keybinds working through the GlobalShortcuts portal (see below)

## Install

1. Put the script on your `PATH`:

   ```sh
   install -Dm755 xdph-focused-picker ~/.local/bin/xdph-focused-picker
   ```

2. Point XDPH at it in `~/.config/hypr/xdph.conf`. XDPH doesn't expand `~`, so use the full path:

   ```
   screencopy {
       custom_picker_binary = /home/YOU/.local/bin/xdph-focused-picker
   }
   ```

3. Restart XDPH, **then restart Discord**:

   ```sh
   systemctl --user restart xdg-desktop-portal-hyprland
   ```

   > ⚠️ Restarting XDPH silently drops Discord's registered keybinds. Discord doesn't re-register them, so the keybind just does nothing until you restart Discord. You only need to do this once. Later edits to the script take effect without restarting anything.

## Setting up the Discord keybind

On Wayland, Discord registers its keybinds with the GlobalShortcuts portal. Hyprland only triggers them through a `global` bind.

1. In Discord: **User Settings → Keybinds → Add a Keybind → Toggle Go Live Streaming**.
2. Find the shortcut id Discord registered:

   ```sh
   hyprctl globalshortcuts
   # discord-ptb:discord-toggle-go-live-streaming -> Toggle Screen Share
   ```

3. Bind a key to it in your Hyprland config, using the id from step 2.

   Lua config (`hyprland.lua`):

   ```lua
   hl.bind("CTRL + SHIFT + L", hl.dsp.global("discord:discord-toggle-go-live-streaming"))
   ```

   Classic config (`hyprland.conf`):

   ```
   bind = CTRL SHIFT, L, global, discord:discord-toggle-go-live-streaming
   ```

Join a voice channel, focus a game, and press the key.

## Configuration

Optional environment variables, set in the environment XDPH runs in (e.g. with `systemctl --user set-environment`):

| Variable | Default | Purpose |
|---|---|---|
| `XDPH_FOCUSED_PICKER_FALLBACK` | `hyprland-preview-share-picker` if installed, else `hyprland-share-picker` | Picker to show when not auto-selecting |
| `XDPH_FOCUSED_PICKER_DISCORD_CLASSES` | Discord, PTB, Canary, Flatpak, Vesktop, Equibop, Legcord, ArmCord, WebCord | Regex (case-insensitive) of window classes that open the normal picker |

## Troubleshooting

Every decision is logged to `~/.cache/xdph-focused-picker.log`:

```
14:09:15 request args=[] active=0x55acd9ab9da0 class=steam_app_2357570
14:09:15 selected handle=1888961712 (steam_app_2357570)
```

- **Keybind does nothing, and nothing new appears in the log:** run `hyprctl globalshortcuts`. If Discord's shortcuts aren't listed, restart Discord. XDPH probably restarted, and XDPH updates restart it too. If they are listed, check that your Hyprland `global` bind uses the exact id.
- **The picker shows up when you expected auto-select:** the log says why. `focused window not in sharing list` after an XDPH update probably means the sharing-list format changed (see below).

## How it works

XDPH runs the picker with the list of shareable windows in `XDPH_WINDOW_SHARING_LIST`:

```
<handle>[HC>]<class>[HT>]<title>[HE>]<window address, decimal>[HA>]...
```

The script gets the focused window's address from `hyprctl activewindow -j`, finds the matching entry, and prints `[SELECTION]/window:<handle>`. The `r` flag is added when XDPH passes `--allow-token`.

This format is an XDPH internal, not a stable API. If a future XDPH release changes it, the script falls back to the normal picker rather than sharing the wrong window. Issues and PRs welcome.

## Uninstall

Remove the `custom_picker_binary` line from `~/.config/hypr/xdph.conf`, restart XDPH, restart Discord, and delete `~/.local/bin/xdph-focused-picker`.

## License

MIT

# clipdeck

[Deutsch](README.md) | **English**

Clip recorder for Linux: clipdeck continuously records into a replay buffer in the background. One key press
(default: **F8**) saves the last few seconds as a video file, ideal for gaming highlights.

- Hardware encoding via [gpu-screen-recorder](https://git.dec05eba.com/gpu-screen-recorder/about/) (AMD, Intel, NVIDIA)
- Works on **Wayland** (through xdg-desktop-portal) and on X11
- Desktop audio and microphone
- GTK4/libadwaita interface and CLI
- GNOME hotkey is set up automatically
- Runs as a systemd user service, optionally with autostart

> clipdeck is an independent project and is not affiliated with Medal.tv or other clip services.

<img src="docs/img/screenshot.png" width="360" alt="clipdeck main window">

## Installation

### Arch Linux

```bash
git clone https://github.com/bonbon08/clipdeck.git
cd clipdeck
yay -S gpu-screen-recorder   # dependency from the AUR
makepkg -si
```

### Other distributions

Requires `bash`, `gpu-screen-recorder`, `python3`, PyGObject, GTK 4 and libadwaita ≥ 1.5.

```bash
sudo make install            # PREFIX=/usr is the default
```

## Setup

Once, as a normal user:

```bash
clipdeck setup
```

This creates `~/.config/clipdeck/config`, enables autostart and sets up the hotkey. Alternatively, just open
the **clipdeck** app.

On first start the desktop asks which screen to record. The choice is saved. Clips are stored in
`~/Videos/Clips` by default.

## Usage

| Command | Function |
|---|---|
| `clipdeck-gui` | graphical interface |
| `clipdeck start` / `stop` | start / stop the replay buffer |
| `clipdeck clip` | save the last N seconds (assigned to the hotkey) |
| `clipdeck status` / `logs` | service status / live log |
| `clipdeck open` | open the clip folder |
| `clipdeck hotkey` | set the GNOME hotkey again after changing it |
| `clipdeck reset` | remove autostart and hotkey |

## Configuration

`~/.config/clipdeck/config` (shell syntax, also editable in the GUI):

```bash
CLIP_SECONDS=30                       # buffer length
FPS=60
OUTPUT_DIR="$HOME/Videos/Clips"
QUALITY=very_high                     # medium | high | very_high | ultra
CODEC=auto                            # auto | h264 | hevc | av1
CONTAINER=mp4                         # mp4 | mkv
CAPTURE=portal                        # portal (Wayland) | screen | <monitor name>
AUDIO="default_output|default_input"  # "" = no sound
HOTKEY=F8                             # GNOME format, e.g. "<Alt>F10"
```

## Notes

- **Other desktops (KDE, Hyprland, Sway …):** assign a global shortcut to the command `clipdeck clip`.
- **Hotkey does nothing in a game:** some full-screen games block global shortcuts. GNOME then asks whether the
  game may do that. Choose "Deny" in that case.
- **Flatpak version of gpu-screen-recorder:** recording works, but clips are not renamed and there is no
  notification, because the save script is outside the sandbox.

## License

MIT

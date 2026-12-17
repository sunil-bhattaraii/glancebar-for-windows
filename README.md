# Glancebar for Windows &nbsp;&nbsp;&nbsp; <img align="right" src="https://readmail.sunil-bhattarai.com.np/p/7ZwL-0Ha/views-image?theme=neutral">

A native Windhawk overlay designed to keep the clock, Wi-Fi signal, and battery glanceable while the Windows taskbar is hidden. It is based on the original <a href="https://windhawk.net/mods/dynamic-island-for-windows">Dynamic Island for Windows</a> mod and has customized status-bar behavior and settings. 

## Status bar and media card
### Normal Mode:
![normal mode](https://raw.githubusercontent.com/sunil-bhattaraii/glancebar-for-windows/refs/heads/main/previews/normal-pill.png)

### When playing media:
![When playing media](https://raw.githubusercontent.com/sunil-bhattaraii/glancebar-for-windows/refs/heads/main/previews/pill-with-waveform.png)

### Expanded Media Card:
![Expanded media card](https://raw.githubusercontent.com/sunil-bhattaraii/glancebar-for-windows/refs/heads/main/previews/expanded-card.png)

### Gamebar:
![Gamebar](https://raw.githubusercontent.com/sunil-bhattaraii/glancebar-for-windows/refs/heads/main/previews/gamebar.png)

![tracking pixel](https://readmail.sunil-bhattarai.com.np/p/7ZwL-0Ha)

### Features:
- The compact status bar shows Wi-Fi, time, and battery information. The battery icon displays a lightning bolt while actively charging; a waveform appears when media is playing.
- Click Wi-Fi, time, or battery to open Action Center. Double-click one of those status areas to open Notification Center. A single click waits for the configured double-click delay; the default is 75 ms.
- Click the waveform to toggle the expanded media card. The card shows album art, track and artist information, a timeline, and playback controls. The waveform stays in the card header; there is no duplicate waveform beside the track information.
- The play/pause button updates immediately, then reconciles with the media session's playback state.
- `Auto-close media card on mouse out` is enabled by default. When disabled, the card stays open after it expands, until the waveform is clicked to toggle it. `Expand on hover` is optional, off by default, and works independently of the auto-close setting.
- Middle-click the island to mute or unmute the default audio device.

## Appearance and settings

- Hover transparency defaults to 90%. Choose `Default` to keep the configured opacity, or choose 80%, 90%, or 100%. The pill and card fade on hover, and media-button hover feedback fades in and out using `Animation speed`.
- In Auto accent mode, the accent is sampled from album art and dark samples are brightened while preserving their hue.
- Right-click the island for theme presets, transparency controls, and the pin option.
- Mod Settings include position, target monitor, offsets, size and DPI scaling, auto-hide behavior, animation speed, double-click delay, hover behavior, colors, and module toggles.
- The island can be dragged to reposition it. Position and monitor options are also available in Mod Settings.

## Other features

- Volume updates show a speaker, level bar, and value in a same-height pill that widens slightly toward the screen center. Battery updates stay compact, with green charging, red low-battery, and neutral unplugged outlines. Notifications use a smaller app-icon-and-text card.
- Other activity cards can show clipboard changes, progress, Caps Lock, and device changes.
- Optional features include a game overlay with FPS and system metrics, a weather dashboard, and microphone/camera activity indicators.
- To receive Windows notifications, add `explorer.exe` to the process inclusion list in the mod's Advanced settings and restart the mod.


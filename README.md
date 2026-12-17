# Glancebar for Windows

A native Windhawk overlay designed to keep the clock, Wi-Fi signal, and battery glanceable while the Windows taskbar is hidden. It is based on the original <a href="https://windhawk.net/mods/dynamic-island-for-windows">Dynamic Island for Windows</a> mod and has customized status-bar behavior and settings.

## Status bar and media card
### Normal Mode:
<img width="175" height="62" alt="image" src="https://github.com/user-attachments/assets/9f90ca8f-662c-4a15-809f-5241c8954ec4" />

### When playing media:
<img width="206" height="60" alt="image" src="https://github.com/user-attachments/assets/b1607055-adcb-4754-955d-a4e86b6304aa" />

### Expanded Media Card:
<img width="397" height="238" alt="image" src="https://github.com/user-attachments/assets/0cfa4e60-5f1d-4f69-a4d8-ab675fe2fa55" />

### Gamebar:
<img width="359" height="77" alt="image" src="https://github.com/user-attachments/assets/ca50e8d9-9cab-416a-a659-4dd88e655d40" />

### Features:
- The compact status bar shows Wi-Fi, time, and battery information. When media is playing, it also shows a waveform.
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

- Activity cards can show media, clipboard changes, notifications, volume changes, low battery, progress, Caps Lock, and device changes.
- Optional features include a game overlay with FPS and system metrics, a weather dashboard, and microphone/camera activity indicators.
- To receive Windows notifications, add `explorer.exe` to the process inclusion list in the mod's Advanced settings and restart the mod.

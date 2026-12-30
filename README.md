![Firefly](docs/banner.jpg)

# Firefly

A light taskbar for Windows 10 (2004 or later) and 11, with a Liquid Glass look.
Native Rust and Win32: a single 4 MB program, no embedded browser.

<p align="center">
  <a href="https://github.com/W4L0KI/Firefly/releases/latest/download/Firefly-Setup.exe"><img src="docs/download.png" width="460" alt="Download Firefly for Windows"></a>
</p>

1. Click the button above. The file `Firefly-Setup.exe` goes to your **Downloads** folder.
2. Double-click it.
3. If Windows shows a blue "Windows protected your PC" window, click **More info**, then **Run anyway**. It appears because the installer is not signed yet.

On some Windows 11 PCs, **Smart App Control** blocks Firefly instead, with no "Run anyway" button. Windows does not let you make an exception for one app, so Firefly cannot be installed there until it is signed. We suggest leaving that protection on and coming back later.

That's it: Firefly starts by itself.

![Firefly's bar with the weather panel open](docs/screenshot.png)

> Firefly is in beta. Its interface is in English and French, chosen in Settings, General.

## Features

- **Liquid Glass**: refraction, blur, tint and reflections, all adjustable. Or a plain style in any colour, opacity and outline you like, with panels that grow out of the bar.
- **Free layout**: drag any element or group exactly where you want it, separately on each screen.
- **Two screens**: choose what each bar shows. Clicking an app opens its window on that screen, and hovering previews only that screen's windows.
- **Start menu, search and media player**, with the album art's colours.
- **Quick settings**: Wi-Fi, Bluetooth, brightness of each screen, volume, audio output, a per-app mixer, dark mode, night light and a colour picker, in five layouts.
- **App menu**: right-click an app in the bar, Start or search to uninstall it, run it as administrator, open its file location, or pin and unpin it.
- **Icon styles** for the Settings window: Simple, Firefly, Bare and Preview.
- **Window effects** when minimising and restoring: Genie, Zoom, Slide, Fade, Spring, Curtain, CRT, Blinds and Pixels.
- **Widgets**: weather, prayer times, CPU, memory, network, graphics card, storage, device batteries, notifications, Discord calls (mute, deafen, volume, hang up), incoming WhatsApp messages (from Windows notifications), timer and Pomodoro, notes, days left, calendar (iCal), clipboard, crypto prices, microphone, screenshot, screen time, ping, calculator (units and currencies), word of the day, file shelf, Recycle Bin, and Claude and Codex quotas. A widget you have not added uses nothing.

## Update and uninstall

Firefly installs for the current user, without administrator rights. The apps pinned to the Windows taskbar appear in the same order, and later changes made there are followed (this can be turned off).

Firefly looks for a new version once a day and when you open Settings, and tells you. It installs only when you click **Install** in Settings, About, and your settings are kept. The download is checked against a signature before it runs. To uninstall, use Windows Settings, Apps.

**Ctrl + Alt + Shift + F** quits Firefly and brings back the Windows taskbar. It also comes back by itself if Firefly crashes, and Firefly then restarts. As a last resort, run `Firefly.exe --restore`.

## Useful gestures

| Gesture | Result |
| --- | --- |
| Right-click an element | Separate it, show it on the other screen, remove it or add another one |
| Drag an element | Drop it on a group to join it, or anywhere else to leave it there |
| Long press, or Shift, then drag | Move the whole group |
| Hover an app | Live preview of its windows |
| Hover storage | Free space on each drive |
| Hover CPU, memory, graphics or network | The 3, 5 or 10 busiest programs |
| Middle-click an app | New window |
| Drop a file or shortcut on the bar | Pin it |
| Drop a file on the shelf | Keep it at hand, then drag a copy out |
| Scroll over the sound icon | Volume |

## Device batteries

| Source | Devices |
| --- | --- |
| Windows | Bluetooth devices that report their level, Xbox controllers |
| Logitech HID++ | Wireless mice, keyboards and headsets, by USB receiver, cable or Bluetooth |
| Sony | DualShock 4, DualSense and DualSense Edge, by USB or Bluetooth |
| Nintendo | Joy-Con and Switch Pro Controller, by Bluetooth |
| Razer, SteelSeries, Corsair, HyperX | Some wireless models only |

Most of these protocols were written from public documentation and have not been tried on every model. If yours is missing or wrong, report its exact name and how it is connected.

Over Bluetooth, a PlayStation controller only reports its level in its full mode, so Firefly asks first. A few old games may not recognise the controller until it is reconnected.

## Privacy

Firefly has no account and no telemetry.

- Once a day, and when you open Settings, it reads the latest version number from GitHub. You can turn this off in Settings, About.
- Suggestions are sent only when you click **Send**: your text, your email if you give it, and Firefly's version and language. They go through a small relay to a private Discord channel.
- Weather sends the chosen city's position, rounded to about 1 km, to Open-Meteo.
- Crypto prices are read from Coinbase's public API.
- The calculator reads exchange rates from Frankfurter when you open its currency page, at most once a day. The amounts you type stay on your PC.
- Word of the day asks Wiktionary for the day's word when you open its panel.
- Ping sends a small signal to Cloudflare (1.1.1.1), or to the address you choose, every five seconds, and every second while its panel is open.
- Screen time is counted and kept on your PC only, for 31 days. You can erase it at any time.
- Calendar only contacts the link you paste. The link stays in `config.json` on your PC.
- Web search opens Google in your browser.
- The clipboard history is kept in memory only, and skips entries from password managers.
- Claude and Codex quotas are read locally. For Claude, Firefly can add itself as the status line of Claude Code, and may run `claude -p /usage`. It never reads a password or token.

Settings are stored in `%APPDATA%\Firefly\config.json`.

## Known limits

- Apps started as administrator before Firefly do not send it their tray icon. On Windows 11 Firefly finds the icon again, but only its click works.
- Windows only lists Wi-Fi networks when location is turned on.
- Genie draws with the graphics card: it copies the window's image from the screen, keeps it in graphics memory for at most six windows, and never saves or sends it. Pick another effect and all of that is freed. If the graphics card cannot do it, Zoom plays instead.
- Restoring a window with Alt + Tab does not play the window effect. Windows still animates new windows itself.
- Brightness needs a screen that accepts commands through its cable (DDC/CI, sometimes turned off in the screen's own menu) or a laptop screen.
- Windows offers no function for night light: Firefly changes its stored setting. If its format is unknown, the button opens the Windows page instead.
- With the default glass mode, an animated wallpaper is not followed frame by frame. The "live" mode follows it, but uses more power and hides the bar from screenshots.
- Per-app network use is an estimate: an exact figure needs administrator rights.
- Prayer times are calculated on the PC. Compare them with your mosque's, and shift them in the widget's settings if needed.

## Credits

Cities come from [GeoNames](https://www.geonames.org) (CC BY 4.0) and weather from [Open-Meteo](https://open-meteo.com). Exchange rates come from [Frankfurter](https://frankfurter.dev) and full definitions from [Wiktionary](https://www.wiktionary.org) (CC BY-SA). The font is derived from [Inter](https://rsms.me/inter/) (OFL, see [license](Inter-LICENSE.txt)).

The battery protocols were understood thanks to [Solaar](https://github.com/pwr-Solaar/Solaar), [HeadsetControl](https://github.com/Sapd/HeadsetControl), [rivalcfg](https://github.com/flozz/rivalcfg), [OpenRazer](https://github.com/openrazer/openrazer) and the Linux kernel's PlayStation driver. No code was copied from them.

Firefly is not affiliated with any of the brands it mentions.

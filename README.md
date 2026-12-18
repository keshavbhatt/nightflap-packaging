<p align="center"><img src="screenshots/banner.png" alt="Nightflap, a flip clock for your desk"></p>

# Nightflap: flip clock and screensaver for Linux and Windows

Nightflap is a flip clock for the Linux and Windows desktop: the time on split-flap cards that really flip
when a digit changes. Keep it in a window, in a small desk window or full screen, and let it
take over the screen as a clock screensaver when the computer is idle. A countdown timer and a
focus (pomodoro) timer run on the same cards.

<p align="center">
  <a href="https://snapcraft.io/nightflap"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://github.com/keshavbhatt/nightflap-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
  <a href="https://apps.microsoft.com/detail/9NZLVKC7KNSJ?mode=direct"><img src="screenshots/badges/microsoft-store.png" alt="Get it from the Microsoft Store" height="56"></a>
</p>

## Install on Linux

On any Linux distribution with [snap](https://snapcraft.io/docs/installing-snapd):

```sh
sudo snap install nightflap
```

To try the newest build before it is released:

```sh
sudo snap install nightflap --edge     # or, when already installed:
sudo snap refresh nightflap --edge
```

Start it from the applications menu, or run `nightflap`. Updates arrive by themselves.

### AppImage

For a distribution without snap, download `nightflap-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/nightflap-packaging/releases/latest), then:

```sh
chmod +x nightflap-*-x86_64.AppImage
./nightflap-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update
itself: download the new file when a release appears.

## Install on Windows

Get Nightflap from the [Microsoft Store](https://apps.microsoft.com/detail/9NZLVKC7KNSJ?mode=direct)
(Windows 10 and 11, x64). The Store keeps it up to date. To start it when you sign in, turn on
"Start when I log in" in its settings.

![The clock with seconds and the date](screenshots/store/01-clock.png)

## Features

- **Flip clock** with a real flip animation, optional seconds and a date line, in a 12 or 24
  hour format.
- **Screensaver mode:** after the idle time you set, the clock takes over every display. Any
  key or pointer movement puts it away. Press L to start it yourself.
- **Countdown:** press C, pick a duration, and the cards count down to zero, with a
  notification when the time is up.
- **Focus timer:** focus and break rounds shown under the clock.
- **Sleep sounds:** press M for forest rain, distant thunder, brown noise or a slow cello that
  composes itself. They fade out after the time you choose while the clock dims.
- **Desk window:** a small frameless clock for a corner of the screen.
- **Your look:** twelve themes (including paper white and a true black for OLED screens) or
  your own colours, seven typefaces or any installed font, digit size, card corners and more.
- **Kind to the screen:** brightness, night dimming and a slow pixel shift.
- **Stays out of the way:** a tray icon, start when you log in, and a clock that redraws only
  when a digit changes.

| | |
|---|---|
| ![A click on the clock shows the main actions](screenshots/store/02-bar.png) | ![The countdown](screenshots/store/03-countdown.png) |
| ![The Paper theme, one of twelve](screenshots/store/04-light.png) | ![Themes and typefaces in Settings](screenshots/store/05-settings.png) |
| ![Sleep sounds, with the notes under the clock](screenshots/store/06-sleep.png) | |

## Help

- [Guide](GUIDE.md): every mode and key.
- [Changes](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/nightflap-packaging/issues).

## Licence

See [LICENSE](LICENSE). This repository holds the guide, the screenshots and the issue
tracker; the application's source is not published here.

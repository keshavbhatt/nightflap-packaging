# Changelog

All notable changes to Nightflap are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - unreleased

First development build.

### Added
- **Countdown**: press C, pick a duration, and the cards count down to zero, with a notification when the time is up.
- A click on the clock shows a bar with the main actions: countdown, focus timer, screensaver, desk window, full screen and settings.
- In the 12 hour format, AM or PM has a small card of its own beside the minutes.
- Twelve themes, including a true black one for OLED screens, and seven typefaces for the digits in any weight.
- **Focus timer**: focus and break rounds shown under the clock, with a notification when a round ends. Space starts and pauses, N skips, R resets.
- **Desk window**: a small frameless clock for a corner of the screen; press W. It stays on top where the desktop allows it (X11 and Windows; on Wayland, use the window menu's Keep Above Others).
- Tray icon, keep running when the window is closed, and start when you log in.
- **Screensaver mode**: the clock takes over every display when the computer has been idle for the time you set, and any key or pointer movement puts it away. Start it yourself with L.
- Settings window with a live preview: themes, your own colours, any installed font and its weight, digit size, card corners, one card per digit or per pair, hinge line, seconds at half or full height.
- **Flip clock**: the time on split-flap cards that flip when a digit changes, with optional
  seconds and date, in a 12 or 24 hour format, windowed or full screen.

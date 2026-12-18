# Changelog

All notable changes to Nightflap are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.1.0] - 2026-12-19

Sleep sounds, and a calmer full screen.

### Added
- **Sleep sounds**: press M for sounds to fall asleep to. Forest rain in three kinds, distant thunder, brown noise, and a slow cello that composes itself as it plays, alone or mixed, each with its own loudness. You hear each one while you choose.
- The sounds fade out and stop after the time you choose, or play all night. Meanwhile the clock dims when nobody has touched the computer for two minutes, and brightens when you move the pointer.
- The cello's notes drift under the clock as they play, or behind the cards if you prefer. Shape its sound with four ready sounds and six sliders.
- A Sleep sounds page in Settings for the notes, the thunder, the night brightness and the fade, one click away through Settings... on the Sleep sounds sheet.
- **Keep the screen awake in full screen**: a new switch in Settings, Screen care, off at first.

### Changed
- Esc leaves full screen, and in full screen the bar has an Exit full screen button.
- In Settings, options that have no effect at the moment are grey, the preview and the night times follow your 12 or 24 hour format, and numbers line up.
- When a countdown ends, the line under it shows the time now as well as the time it ended.

### Fixed
- In full screen the pointer hides after three seconds at rest and is back as soon as you move it.
- The bar no longer stays for good when the pointer is left lying on it.
- Holding a key down no longer switches its option on and off again and again.
- Scroll bars react at the very edge of a maximized window, and switches that are off are easier to see.

## [1.0.0] - 2026-12-04

The first release.

### Added
- **Flip clock**: the time on split-flap cards that flip when a digit changes, with optional
  seconds and a date line, in a 12 or 24 hour format, in a window or full screen. In the 12
  hour format, AM or PM has a small card of its own.
- **Screensaver mode**: the clock takes over every display when the computer has been idle for the time you set, and any key or pointer movement puts it away. Start it yourself with L.
- **Countdown**: press C, pick a duration, and the cards count down to zero, with a notification when the time is up.
- **Focus timer**: focus and break rounds shown under the clock, with a notification when a round ends. Space starts and pauses, N skips, R resets.
- **Desk window**: a small frameless clock for a corner of the screen; press W. It stays on top where the desktop allows it (on Wayland, use the window menu's Keep Above Others).
- **Themes and typefaces**: twelve themes, including a true black one for OLED screens, or your own colours; seven typefaces for the digits or any installed font, in any weight.
- **Your layout**: digit size, card corners, one card per digit or per pair, a hinge line, and seconds at half or full height, all with a live preview in Settings.
- **Screen care**: brightness, night dimming and a slow pixel shift for OLED and older panels.
- A click on the clock shows a bar with the main actions; every action also has a key, listed with F1.
- Tray icon, keep running when the window is closed, and start when you log in.

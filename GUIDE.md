# Nightflap guide

## The clock

Nightflap shows the time on flip cards. Click the clock once and a bar with the main actions
slides up from the bottom; it goes away by itself. A right click opens the full menu, and
every action has a key (press F1 for the list).

| Key | What it does |
|---|---|
| F11, F or a double click | Full screen |
| Esc | Put the bar away, then leave full screen |
| L | Start the screensaver now |
| W | Desk window |
| C | Start or stop the countdown |
| Space | Start or pause the focus timer |
| N, R | Next focus round, reset the focus timer |
| M | Sleep sounds; while they play, Space pauses them |
| S | Seconds on or off |
| D | Date on or off |
| H | 12 or 24 hour format |
| Ctrl+, | Settings |
| F1 | All keyboard shortcuts |

In the 12 hour format, AM or PM is shown on a small card beside the minutes.

In full screen the pointer hides after three seconds at rest; move it and it is back.

## Screensaver mode

Turn on "Show the clock when idle" in Settings, Screensaver, and choose the idle minutes. When
the computer has been idle that long, the clock takes over every display. Any key or pointer
movement puts it away. It does not lock the screen.

Two things to know:

- Set your desktop's own screen blank or lock delay **longer** than the clock's idle time, or
  the screen goes dark before the clock appears.
- The clock has to be running to show itself. With the tray icon on, closing the window keeps
  it running; "Start on login" in Settings, General starts it with your session.

On a desktop that does not tell apps when the computer is idle, the clock cannot start by
itself. Press L to start it by hand.

## Countdown

Press C (or use the bar or the menu), pick 5, 10, 15, 25, 45 or 60 minutes or type any value
from 1 to 600, and press Start. The cards count down, and the line under them shows the time
now and the time it ends. At zero you get a notification and the digits change colour; any key
or click brings the clock back. Press C again to stop a running countdown.

The countdown and the focus timer do not run at the same time.

## Focus timer

Space starts a focus round; the line under the clock shows the time left and the round. When a
round ends a break follows, with a notification if that is switched on in Settings. N skips to the next round, R resets.
The lengths of rounds and breaks are in Settings, Focus timer.

## Sleep sounds

Press M (or use the bar or the menu) and switch on what you want to hear: a slow cello that
composes itself, forest rain in three kinds, distant thunder, brown noise, or several at once.
You hear each sound as you change it. Choose when it stops, or All night, and press Start. The last choice is remembered, so M and
then Enter is enough.

While it plays, click the clock for pause, volume, 15 minutes more and stop. Press M again to
change the sounds. The cello's notes drift under the clock; "Shape the sound..." has four
ready sounds and six sliders, heard as you move them.

The clock dims after two minutes without a key or the pointer and brightens when you are back.
The sound fades out over the last five minutes. The notes, the thunder, the night brightness
and the length of the fade are in Settings, Sleep sounds.

The screen stays on while the clock is in view. If the computer is suspended, the sounds do not
start again by themselves.

## Desk window

Press W for a small frameless clock. Drag it by the clock, resize it by the bottom right
corner, and click it for the bar. Press W again to go back to the normal window.

On X11 the desk window stays above other windows. On Wayland an app cannot ask for that: use
your window manager's own "Keep Above Others" from the window menu (in KDE: Alt+F3, More
Actions).

## Looks

Settings, Appearance has the themes, your own colours, the typeface and its weight, digit
size, card corners, one card per digit or per pair, and the hinge line. Settings, Clock has the
time format, seconds at half or full height, the date and its format, and the clock's size.

## Screen care

Settings, Screen care has the brightness, night dimming between two times of day, and a slow
pixel shift that moves the clock by a pixel every minute to protect OLED and older panels. "Keep
the screen awake in full screen" stops the computer from blanking or locking its screens by
itself while the clock fills one.

## Command line

```
nightflap --fullscreen     start full screen
nightflap --saver          start the screensaver at once
nightflap --background     start hidden in the tray
nightflap --settings       open Settings
nightflap --quit           close the running clock
```

## Problems

- **The idle clock never appears:** check the two points under Screensaver mode.
- **No tray icon:** some desktops need an extension for tray icons (GNOME: AppIndicator
  support). Without a tray, closing the window quits the clock.
- **Something else:** [open an issue](https://github.com/keshavbhatt/nightflap-packaging/issues)
  and attach the text from About, Report a bug.

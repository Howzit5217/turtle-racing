# Turtle Racing

**Play it in the browser: https://howzitstudio.com/turtleracing/**, in [Howzit Studio](https://howzitstudio.com/)'s game library.

The old addresses (this page's and turtleracinggame.com) still work: they bring your saved progress along and take you there.

A turtle racing game drawn entirely by turtles. Forty-eight courses, from gentle to
fiendish (twelve where the road splits into two or three routes, one of them inside a whale), twelve cups and a Grand Tour of them all,
twelve turtles to race as (four in every race), eighteen items, and four courses under the sea where you swim
up and down. Grand Prix, single race, time trial, rooms of up to
thirty-two friends (a six-digit code), raced for points or as a tournament down to a one-on-one final (with one
life each, or two), and Race Anyone: one button finds a race with turtles from anywhere, and your Tide rating rises
and falls with how you finish against real players (the top 50 are on its screen).
In a Grand Prix you start each race where you finished the last, against rivals of
different levels, with turtle items like the Fishing Hook, Fishing Line and Hatchlings.
Every cup has a trophy of its own, every turtle its own emblem, and a statistics page
keeps your whole career. Race at 50cc, 100cc or 150cc, and on four courses bounce across
the water from one toadstool, lily pad or sweet to the next for a big shortcut, if you can.
It plays on a computer or on a phone or tablet.

**Computer versions** (also the download tile on the title screen). Their rooms find friends on the same Wi-Fi with
no internet needed, and they update themselves when a new version is out. The first time you host or join a room,
let it through the firewall (a Mac asks to find devices on your local network: allow it).

- **Windows:** [TurtleRacing.exe](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing.exe). Windows may say it does not know the program yet: choose
  More info, then Run anyway.
- **Mac:** [TurtleRacing-Mac.zip](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing-Mac.zip), for Apple chips and Intel, macOS 11 or newer. Open the
  zip and move Turtle Racing into Applications. The first time, the Mac stops it: open System Settings, Privacy &
  Security, and click Open Anyway.
- **Linux:** [TurtleRacing-Linux.tar.gz](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing-Linux.tar.gz), for 64-bit Linux with a desktop. Unpack it
  and run TurtleRacing.

**Chromebook, phone or tablet:** keep the page like an app. On a Chromebook, choose Install in Chrome (at the end of
the address bar, or in the menu); on Android, Add to Home screen or Install app in Chrome's menu; on an iPhone or
iPad, Share, then Add to Home Screen in Safari.

| Key | What it does |
| --- | --- |
| Mouse | Click any button, or your item to use it |
| Arrows or WASD | Steer and brake (your turtle goes by itself); under water Up and Down swim |
| Shift | Hold with an arrow to drift, let go for a boost; in the air, with an arrow, a barrel roll |
| Space | Use your item |
| C | Change the camera |
| Esc or P | Pause, with every setting |
| F11, M | Full screen, sound |
| On a touch screen | Drag left and right to steer (all the way to drift), flick up to use your item (down to throw it back), tap to hop, tap the buttons for the rest |

This repository holds the computer versions' downloads and the page that sends this old address on (by way of
turtleracinggame.com, which hands saves over to the game's home at howzitstudio.com/turtleracing/).

The `py` folder is [Pyodide](https://github.com/pyodide/pyodide) 314.0.8, used under the
Mozilla Public License 2.0. The page also carries the Python standard library, used under
the [Python Software Foundation License](https://docs.python.org/3/license.html).
The computer versions are packed with [PyInstaller](https://pyinstaller.org) and carry Python and Tcl/Tk, each under
its own license.

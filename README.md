# Turtle Racing

**Play it: https://howzit5217.github.io/turtle-racing/**

A turtle racing game drawn entirely by turtles. Thirty-two courses from one star to
six, nine cups, twelve turtles to race as (four in every race), thirteen items, and four
courses under the sea where you swim up and down. Grand Prix, single race and time trial.
In a Grand Prix you start each race where you finished the last, against rivals of
different levels, with turtle items like the Fishing Hook, Fishing Line and Hatchlings.
Every cup has a trophy of its own, every turtle its own emblem, and a statistics page
keeps your whole career. Race at 50cc, 100cc or 150cc, and on four courses bounce across
the water from one toadstool, lily pad or sweet to the next for a big shortcut, if you can.
It plays on a computer or on a phone or tablet.

**Windows version:** [TurtleRacing.exe](https://github.com/Howzit5217/turtle-racing/releases/latest/download/TurtleRacing.exe)
(also the download tile on the title screen, or Play With Friends). Its rooms find friends on the same Wi-Fi with no
internet needed, and it updates itself when a new version is out. Windows may say it does not know the program yet:
choose More info, then Run anyway. The first time you host or join a room, let it through the firewall.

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

This repository holds only the playable build of the game.

The `py` folder is [Pyodide](https://github.com/pyodide/pyodide) 314.0.8, used under the
Mozilla Public License 2.0. The page also carries the Python standard library, used under
the [Python Software Foundation License](https://docs.python.org/3/license.html).
The Windows version is packed with [PyInstaller](https://pyinstaller.org) and carries Python and Tcl/Tk, each under
its own license.

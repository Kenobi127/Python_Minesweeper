# Minesweeper

The classic Minesweeper game written in Python. It has two versions: one with a
window (16x16 with 40 mines), made with Tkinter, and one that is played in the
terminal (9x9 with 10 mines).

## How it works

- **First click:** the mines are placed after the first square is opened, so it is
  never a mine.
- **Empty areas:** when the opened square has no mines around it, a recursive function
  opens the squares next to it, and continues until it finds numbers.
- **Flags:** a square can be marked with a flag, and the flag can be removed.
- **Counters:** the window version shows a mine counter and a timer that starts on the
  first click.

## Controls

| Action | Window | Terminal |
|--------|--------|----------|
| Open a square | Left click | Enter its position |
| Add or remove a flag | Right click | Enter its position, then `F` |

## Running

You need Python 3.8 or higher. Tkinter is included with Python on Windows and macOS.
There is nothing else to install. Run it from the project folder:

| Version | Command |
|---------|---------|
| Window | `python src/tkinter_version.py` |
| Terminal | `python cli/terminal_version.py` |

## Project structure

```
src/
  tkinter_version.py    the version with a window
cli/
  terminal_version.py   the terminal version
assets/                 the flag and mine images
```

## License

PolyForm Noncommercial 1.0.0

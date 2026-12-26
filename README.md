# Macro Recorder

Records what you do with the keyboard and mouse, together with *when* you did it, and plays it back with the
same timing. Windows 10 / 11. Nothing to install: double-click `MacroRecorder.exe`.

## Quick start

1. Press **Record** (or **F9**). The window gets out of the way and a short beep confirms it is recording.
2. Do whatever you want to automate: type, click, drag, scroll.
3. Press **F9** again to stop. (Stop with the hotkey: if you bring the window back with a click on the taskbar
   instead, that click is recorded as part of the macro. Clicks on the program's own window are always ignored.)
4. Press **Play** (or **F10**). Press **F10** again at any time to stop.

F9 and F10 work from inside any program and are never recorded or passed on to the program you are using.
You can change them (F1-F12) at the bottom of the window.

## What gets replayed, and how exactly

* Every key press and release, mouse move, button press and release, and wheel turn, at the recorded time.
* Each input is scheduled against the **start of the replay**, not against the previous input, so small delays can
  never add up: the 500th input lands as close to its recorded time as the first one. The program asks Windows for
  1 ms timer resolution while playing and waits out the last couple of milliseconds actively, so inputs are meant to
  land within about a millisecond of where you made them (a very busy PC can add some jitter).
* The macro runs from your **first** input to your **last** one. The waiting before the first input and after the
  last one (you reaching for the Record / Stop key) is not part of it. If you want a gap between repeats, use
  *Pause between loops*.
* If you stop in the middle, or the macro ends while something is still held down, everything is released, so no
  key or mouse button stays stuck.

## Looping

Tick **Loop the replay**, then choose:

* **Until I stop it**: repeats forever (press F10 / Stop).
* **Repeat N times in total**: plays the macro exactly N times (5 means five plays, not one plus five).
* **Pause between loops**: extra milliseconds between the last input of one run and the first input of the next
  (0 by default). Repeats never drift: every run starts at its scheduled time, not "whenever the previous one
  happened to finish".

## Focused replay

The big **Focused replay** button switches the macro from "whatever window is in front" to "only the windows you
registered", the way split-screen tools do.

1. Register windows with **Pick window...** (the program steps aside, you click the window you want, Esc cancels)
   or **Add from list...** (choose one or several). Untick a window to leave it out without removing it.
2. Pick how the input is delivered:
   * **Background**: the input is sent to the registered windows as window messages. They can be behind other
     windows, on another monitor, and you can keep using your own mouse and keyboard. Every ticked window gets the
     macro at the same time. Programs that read the keyboard or mouse hardware directly (many games) ignore this.
   * **Foreground**: each registered window is brought to the front and gets the macro with real keyboard/mouse
     input, one window after the other in every loop. Works with nearly everything, but it uses your real mouse and
     keyboard while it runs.
3. Press **Play**.

Mouse positions are re-based: the macro remembers where you clicked relative to the window you were working in,
and every registered window gets the same spot relative to its own client area, wherever it is on screen. The
registered windows should have the same size and layout as the one you recorded in, or the clicks land on
something else. If a registered program is restarted, it is found again by program and window class.

## Saving

**Save macro...** / **Load macro...** use plain-text `.macro` files, so you can open one in Notepad, for example to
change a delay. Format (times in microseconds):

```
MACRO 1
KD <time> <virtual-key> <scan-code> <extended 0/1>        key down  (KU = key up)
MM <time> <x> <y> <rel-x> <rel-y>                         mouse move
MD <time> <L|R|M|X1|X2> <x> <y> <rel-x> <rel-y>           button down  (MU = button up)
WH <time> <delta> <x> <y> <rel-x> <rel-y>                 wheel  (HW = horizontal wheel)
```

## Good to know

* **Recording captures everything you type, passwords included.** Do not record while typing secrets, and treat
  saved `.macro` files as plain text. The program never uses the network and writes nothing unless you press Save.
* **Programs running as administrator.** Windows does not let a normal program send input to, or watch input
  going into, an elevated program. If your macro has to work there, right-click `MacroRecorder.exe` and choose
  *Run as administrator*.
* **Windows warning on first start.** The exe is not code-signed and it uses global keyboard and mouse hooks (the
  same mechanism keyloggers use), so SmartScreen or an antivirus program may warn or block it. The complete source
  code is included; build it yourself with `build.bat` if you prefer.
* **Games.** Use the Foreground method for games that ignore Background input. Games with anti-cheat protection
  may block any synthetic input.
* **Background method limits.** It cannot reach pop-up menus (they are separate windows) and is unreliable with
  Microsoft Store apps; use Foreground for those.
* **Mouse movement relative to the last position** (as first-person games read it) is not captured; the macro
  replays absolute positions.
* If a replay stops with a message, the text says why (a window was closed, input was refused, ...). If the message
  contains **Technical details**, it is a fault in the program rather than something you can fix: press Ctrl+C
  while the message is shown to copy it; the text says exactly where the problem is.

## Building from source

* On Windows: run `build.bat`. It uses the C# compiler that ships with Windows, nothing to install.
* On Linux / macOS with Mono: run `./build.sh`.

Layout: `src/Core` (macro model, replay timing; no Windows code), `src/Win` (hooks, SendInput, window messages),
`src/UI` (the window), `tests/CoreTests.cs` (checks for file format, timing, loops and stuck-key safety),
`tests/WinTests.cs` + `tests/FakeNativeApi.cs` (runs the Windows-specific code and the whole window against a
simulated Windows; start it with `tests/run-win-tests.sh`, needs Mono and Xvfb).

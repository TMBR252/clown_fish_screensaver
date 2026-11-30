# Clownfish wallpaper

An ASCII clownfish that lives behind your desktop icons. It wanders on its
own, and when you move the mouse it notices, turns, and chases the pointer. One fish
per screen, up to as many screens as you have.

The anemone's tentacles bend away as the fish swims through them and light up where it
brushes past. Plankton in the water flashes when it rushes by and gets dragged along in
its wake. At speed the tail sheds sparks. Ripples of sunlight cross the sand.

![The clownfish among the anemone's tentacles](docs/preview.png)

Every character is picked by brightness from a ramp, on the GPU. Here it is at full
size. The pale tentacles are the ones the fish has just brushed past:

![Detail at full size](docs/detail.png)


## Requirements

- **Windows 10 or 11**, or **macOS**. See the note on macOS below before you try it.
- **Python 3.9 or newer.** [python.org](https://www.python.org/downloads/). On Windows,
  tick "Add Python to PATH" during install.
- A GPU with **OpenGL 3.3** (anything from the last decade). Without one it falls back
  to a CPU renderer that works but is much slower.

## Install

Clone or download, then on Windows double-click:

```
setup.cmd
```

or on macOS:

```
./setup.sh
```

That builds a private virtual environment in `.venv`, installs what it needs, and
checks your machine: Python, OpenGL, fonts, and the screens it found. It touches
nothing outside the project folder.

## Use

| Windows | macOS | |
| --- | --- | --- |
| `start.cmd` | `./start.sh` | start one fish per screen |
| `stop.cmd` | `./stop.sh` | stop them all |
| `check.cmd` | `.venv/bin/python tools/selfcheck.py` | report what your machine can do |
| `install-startup.cmd` | not yet | run it automatically when you log in |
| `uninstall-startup.cmd` | not yet | stop doing that |

On Windows you can also press **Ctrl+Alt+Shift+F** at any time to stop every fish.

Nothing runs at login unless you ask it to. On Windows the startup entry is an
ordinary shortcut in your Startup folder, so it is listed under **Task Manager,
Startup apps**, and you can disable it there.

### Options

Pass these to `start.cmd`, for example `start.cmd --fps 15`:

| | |
| --- | --- |
| `--fps N` | frame rate, default 24 |
| `--bare` | just the fish and its anemone, no sand, rocks or corals |
| `--overlay` | transparent: your own wallpaper shows through instead of black |
| `--solid` | opaque, sitting *over* the desktop icons |
| `--no-gpu` | force the CPU renderer (Windows) |
| `--monitor N` | one screen only, numbered as the self-check lists them |
| `--seed N` | the same fish every time |

## What it costs

Measured on Windows, an RTX 3090 at 1920x1080, 24 fps, per screen:

| | CPU |
| --- | --- |
| screen covered by a window | **0.01%** of the machine |
| screen visible | **~2%** of the machine (about half a core) |

It does not draw a screen that nothing can see, which is most of a working day. With
four screens visible at once expect roughly two cores' worth; it is a toy, so turn the
frame rate down if that bothers you.

GPU load is about 1.5 ms a frame, a few per cent of a mid-range card, at idle clocks.

## Several screens

`start.cmd` runs one process per screen, each on its own core, because a single thread
cannot keep up with two. Each fish watches only its own screen: move the pointer across
and one loses interest while the other wakes up.

Arrangements are read from Windows, so screens above, below, left, portrait, and mixed
resolutions all work. The zoom comes from whichever dimension is tighter, so an
ultrawide shows more water rather than a giant fish, and a portrait screen gets a tall
tank. *Tested on two 1920×1080 screens; other arrangements are correct by construction
and by test, but have not been run on real hardware.*

## macOS: please read this

**The macOS backend has never been run.** It was written on a Windows machine with no
Mac to test on, from Apple's documentation and from several working open-source live
wallpaper projects. It may work; it may fail in an obvious way; it may fail in a
subtle one. Reports and fixes are very welcome.

What it is meant to do: macOS has no `WorkerW`. Every window has a *level* instead, and
the desktop picture and the Finder's icons sit at known ones. The tank puts a
borderless `NSWindow` at `kCGDesktopIconWindowLevel - 1`, which should be above the
picture and below the icons, with `ignoresMouseEvents` so clicks still reach the
desktop.

Four bugs that were findable without a Mac have already been fixed: the borderless
style mask was renamed in the 10.12 SDK (the old name fails to import on current
PyObjC), the event mask needed 64 bits rather than 32, and Cocoa geometry is in
*points* while the framebuffer is in *pixels*, so on any Retina Mac the tank would
have drawn into a quarter of the screen. What is left are the things only a Mac can
settle, each marked `CHECK:` in `tank/macos_backend.py`:

- **The window level.** Projects disagree on the right one, and it has moved between
  macOS releases. If nothing appears, try other values of `DESKTOP_LEVEL_OFFSET`.
- **The OpenGL profile.** macOS only offers forward-compatible core profiles, and a
  3.2 core context gives GLSL 1.50, which is too old for these shaders. It asks for
  4.1 core, which should give GLSL 330.
- **One process, every screen.** Windows runs a process per monitor; macOS wants its
  UI on the main thread, so one process drives them all. With several large displays
  that may not keep up, in which case lower `--fps`.

## If the first Mac run goes wrong

Start it from a terminal with `./start.sh`, not in the background: it prints a header
first that answers most of the questions below.

```
macOS backend (UNVERIFIED - please report what happens)
  window level : <ours>  (icons <icons>, offset -1)
  screen 0     : Built-in Retina Display 3456x2234 px (1728x1117 pt, scale 2)  GL 410
```

The two levels are whatever `CGWindowLevelForKey` returns on your machine, printed so
you can see them rather than guess. They are not small numbers near zero, which is why
the offset below is a nudge and not a dial you can turn up.

**It stops before the header is complete.** Nothing printed at all means an import
failed, and the traceback says which: `ModuleNotFoundError: No module named 'AppKit'`
means PyObjC did not install, so run `./setup.sh` again and watch for a pip error. The
first two lines followed by `no OpenGL 4.1 core pixel format on this Mac` means the
profile request was refused, which is the second `CHECK:` above.

**The header prints, but the screen looks untouched.** Separate the two possible
causes before changing anything, because they look identical: either the window is
drawing correctly somewhere you cannot see, or it is not drawing at all.

To tell them apart, make the window an ordinary one for a moment. In
`tank/macos_backend.py`, have `desktop_level()` return `0`, which is
`NSNormalWindowLevel`, and run again. Stop it with Ctrl+C in the terminal: it ignores
mouse events, so it will sit over your work without catching clicks.

- **A fish appears, over everything.** The renderer, the context and the window are all
  fine, and only the level is wrong. Put `desktop_level()` back and try small offsets
  around the icon level: `0` to sit exactly where the icons are, then `+1`, then larger
  negative values. This is the first `CHECK:` in the file, and the one most worth
  reporting, since the answer is the same for everyone on your macOS version.
- **Still nothing.** The level is not the problem. Read on.

**A black or empty window, correctly placed.** The context is too old for the shaders.
Check the `GL` number in the header: it must be 410. If it says 210 or 320 the pixel
format fell back to a legacy or 3.2 core profile, and the shaders need GLSL 330.

**The fish draws in one corner, or a quarter of the screen.** A scale mismatch between
points and pixels. This was found and fixed before release, so if you see it the fix is
incomplete: the header says what the backend believes, and `scale 2` with a `px` size
twice the `pt` size is right for a Retina display.

**The icons vanish, or clicks stop reaching the desktop.** The window is in front of
the icons rather than behind them. Lower `DESKTOP_LEVEL_OFFSET`. If clicks are being
eaten while the window is correctly behind, `setIgnoresMouseEvents_` is not taking
effect, which is worth reporting on its own.

**It runs, but stutters.** One process drives every display here, unlike Windows. Try
`./start.sh --fps 15`, or `./start.sh --monitor 0` for a single screen, which also
tells you whether one particular display is the expensive one.

**Reporting it.** Paste that header, the macOS version, and whether the window
appeared at all. Those three answer most of what is unknown, and the header is written
to be safe to share: it names displays and GL versions, nothing else.

## How it works

```
tank/fish.py       the fish: parametric body, fins, eyes, the body wave
tank/reef.py       the anemone (a cloth simulation), rocks, sand, corals, plankton
tank/swimmer.py    what the fish decides to do, and the physics that carries it out
tank/render.py     the camera, the glyph atlas, the CPU renderer
tank/scene_gl.py   the GPU renderer, pass 1: the scene into a grid of characters
tank/gpu.py        the GPU renderer, pass 2: that grid into lit letters
tank/glctx.py      an OpenGL context on a plain Win32 window
tank/wallpaper.py  the Windows backend: desktop window, frame loop, one per screen
tank/macos_backend.py  the macOS backend (unverified)
tank/scene.py      one tank: the fish, its reef, and how to draw them. No platform code
tank/app.py        picks a backend for this machine
```

The scene is drawn into a grid, one fragment per character cell (240x90 at 1080p),
with a real depth test, then one fullscreen shader turns each cell into a glyph from an atlas.
Choosing the glyph is shader arithmetic: brightness indexes a ramp. The fish's spine,
pose and lighting happen in the vertex shader, so the CPU uploads its shape once and
sends a dozen numbers a frame.

### Getting behind the desktop icons

Windows draws the wallpaper in a window of class `WorkerW`. The usual trick is to send
`Progman` the undocumented message `0x052C` and live inside the `WorkerW` that appears.
On **Windows 11 24H2 and later this quietly stops working**, and two details cost a lot
of time here:

- **The child window must be `WS_EX_LAYERED`.** On 24H2+ the icons stay inside
  `Progman`, and a child window of the desktop is only composited if it is layered. An
  opaque child renders perfectly and is simply never shown, whether it is a child of
  `WorkerW`, of `Progman`, or of the icon view, and with OpenGL or GDI alike. Add `WS_EX_LAYERED` and
  `SetLayeredWindowAttributes(hwnd, 0, 255, LWA_ALPHA)` and it appears.
- **`0x052C` is reference counted.** `lParam=1` asks for the `WorkerW`; `lParam=0`
  hands it back and Explorer destroys it. The classic recipe sends both, which leaves
  you re-parenting into a dead window. Send only `lParam=1`.

### ...and then they took it away again (26300.10075)

A cumulative update on 30 November 2026 made **`SHELLDLL_DefView` a layered window**,
and that removes behind-the-icons entirely. Both routes fail, for one reason: an
OpenGL window draws through its own swap chain, which never reaches a layered parent's
composition surface.

| where we sat | what happens now |
| --- | --- |
| child of `Progman`, below `DefView` | `DefView` is opaque across the whole desktop, so we are under a lid |
| child of `DefView` itself | our pixels never enter its surface |

Both render at a full 24 fps and show nothing whatsoever, which is exactly the symptom
the `WS_EX_LAYERED` fix cured on 24H2, arriving this time from the opposite direction.
Every check passes: the window is visible, correctly sized, correctly parented, below
the icons, and full of fish. It is simply never composited.

GDI does not rescue it either. The obvious idea is that OpenGL fails only because it
presents through its own swap chain, so a plain GDI blit into the same child window
ought to land in the parent's surface. It does not. Tested both placements with the
CPU renderer blitting at 11 to 14 fps for a minute: a child of `DefView` and a child
of `Progman` each drew every frame and neither appeared. On this build nothing
parented into the desktop composites at all, by any drawing API, so there is no
behind-the-icons arrangement left to find.

`icon_view_is_layered()` tests for this and falls back to the keyed overlay: a
top-level window at the bottom of the z-order with black keyed out, so the icons and
the wallpaper show through the gaps and ordinary windows still sit on top. It costs
nothing measurable, at 23.8 fps and 4.7 ms a frame.

A screen capture is no help in diagnosing any of this. GDI cannot see a layered desktop
child, so `ImageGrab` and friends return a black desktop whether the window is being
composited or not. Trust `PrintWindow` on the window itself, and your eyes.

Two more things worth knowing if you touch that code:

- **Only ask for the `WorkerW` if one is not already there.** Asking again makes the
  shell tear down the existing one, destroying every window inside it, including other
  copies of this.
- **The window class holds a raw pointer to the `WNDPROC` for the life of the
  process.** Letting the ctypes callback be collected frees that trampoline under the
  class, and the next message kills the process with no traceback.

A **wallpaper slideshow** rebuilds `WorkerW` every time it changes the picture. That is handled:
the tank notices within two seconds and moves back in. It is why the rebuild path has
to be solid.

## Known limits

- On Windows, behind-the-icons worked on build 26300 and stopped working on
  26300.10075, which made the icon view layered. The tank detects that and uses the
  keyed overlay instead; the log says which one you got. The practical difference is
  that the fish now draws in front of the icons rather than behind them, though only
  where its glyphs actually land, since the black is keyed out.
- macOS is written but unverified, as above. There is no Linux backend: the renderer is
  portable, but nothing yet knows how to get behind an X11 or Wayland desktop.
- Tested at 100% display scaling. Per-monitor DPI awareness is set, but mixed-scaling
  setups are untested.
- The arms' rim and fill use the interpolated centreline rather than the original's
  nearest-of-54 search, so about 2% of cells choose a different character. Not visible.
- The camera does not move. The original's lazy orbit would be unbearable on a desktop.

If the fish does not appear, read `fishtank-0.log` beside this file: `pythonw` has no
console, so everything goes there, including which desktop window it found.

## Credits and licence

The fish itself, meaning its geometry, its shading, the anemone's cloth simulation,
the glyph ramp and the swimming model, is adapted from **[ASCII Lab](https://github.com/sapozhkov/ascii-lab-public)**
by [@ascii.lab](https://www.instagram.com/ascii.lab/), specifically `01-clownfish`.
That project is the creative work here; this one wraps it in a Windows desktop.



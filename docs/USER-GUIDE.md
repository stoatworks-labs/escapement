# Escapement user guide

Escapement is **a video feedback rig**, for [Resolume](https://resolume.com) Arena and Avenue as a
pair of FFGL plugins. It models a camera looking at a screen that's showing what the camera saw a
field ago, through glass that splits the light into several paths, with a proc amp in the cable.

The fractals are what that loop settles into. Nothing in it evaluates a fractal.

![Nested frames curling into a spiral, the centre saturated](hero.png)

*The Mirror Tunnel preset. Every edge in it is the frame's own edge, re-photographed.*

> **This is v0.1.9.** The source now writes straight alpha, which is how Resolume reads a
> source: at Opacity below 1 it used to come out too dark (half opacity looked like a quarter),
> and the Globe had a dark ring round its edge. Both plugins now put back all of Resolume's GL
> state they touch and draw with blending off, so Escapement can no longer change what Resolume
> or the next plugin draws, and Resolume's own frame no longer shows through wherever
> Escapement's isn't opaque. Escapement+'s own Opacity is now **Loop Opacity** (see
> [Using it as an effect](#using-it-as-an-effect)), and both plugins put their presets in
> Resolume's own preset menu (see [Presets in Resolume's preset menu](#presets-in-resolumes-preset-menu)).
>
> v0.1.8 fixed the source in a host that never sends a resize: it read a
> viewport it had never stored and drew nothing. Resolume may always send one; the fix holds
> either way. Since v0.1.4 both plugins report themselves with an `SW ` prefix, so
> they sit together in Resolume's browser, and the diagnostics log is steered by
> `ESCAPEMENT_LOG_DIR` rather than another plugin's variable. Neither changed a control or
> the picture. The tap sets are checked against their published constants:
> Sierpinski's three maps contract by exactly 0.500, Koch's four by 0.333, the Heighway dragon's
> two by 0.707, and Barnsley's first map is confirmed singular, as published. Sixty trips round
> the loop produce a bit-identical frame whether they arrive as sixty frames of one or one frame
> of sixty. Four hundred fields of a rig set up to be as hostile as possible leave no NaN, and the
> rig still draws afterwards. All twelve presets draw structure and are still moving once settled, and all
> 46 controls change the picture.
>
> **Both plugins load and run in Resolume Arena 7.27.1, on macOS and on Windows.** The shipped
> Windows build is checked in a real Arena: each registers with the right name, uid and category,
> all 52 controls the host reports match the ones declared (name, order, type, range and
> default), and 47 of them demonstrably move the picture. That check runs on software rendering,
> so it says nothing about an NVIDIA or AMD driver, and nothing here has run on a discrete GPU
> yet, only on one Apple Silicon Mac. Try it on a spare layer first.
>
> **v0.1.9 has been loaded in Arena 7.29 on macOS.** Every preset in Resolume's own menu is
> listed there, and applying each one gives exactly the values it should. That check sets values
> and reads them back, so it says nothing about how the picture looks in Resolume. v0.1.9 on
> Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins from the CI build, and SW Escapement listed with all 52 controls as declared and drew a picture; Arena on that software renderer then stopped answering its REST API partway through the gate (no crash was recorded; v0.1.8 does the same there), so SW Escapement+ and the presets are proven on macOS only.
>
> **Fixed in v0.1.3: choosing a preset now sticks.** In v0.1.2 the dropdown snapped straight
> back to Custom the moment you picked anything, and the preset never applied. Resolume keeps
> pushing the values it still believes in, and the plugin was reading that as you having moved
> a slider. Every preset is now checked against all three things a host can do with the values
> a preset writes (honour them, ignore them, or hand back a rounded copy), and that check runs
> on every build.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Both plugins are in every download. Drop them into `~/Documents/Resolume Arena/Extra Effects` (or
the Avenue equivalent) and restart Resolume, which only scans that folder at startup.

| | |
|---|---|
| **Escapement** | A source. A rig with nothing in front of the lens but what it makes itself. |
| **Escapement+** | An effect. Your clip in front of the lens — injected *into* the loop, so the fractal is built out of the footage. |

There's no OpenFX build. Escapement's picture is the whole history of its loop, and an OpenFX host
renders arbitrary frames in arbitrary order, which is a question a feedback rig can't answer.

---

## The one thing to understand

**A rig with every knob held still goes still**, and that's the plugin working as it should
rather than a fault to tune out. The loop is a contraction mapping, so it converges on its
attractor and then maps that attractor onto itself for ever. Zooming doesn't help either: a
self-similar attractor magnified is the same attractor.

Real rigs never settle because a person is always moving the cameras. **Drift** is that person, and
it's on by default in every preset. Turn it to zero once and watch a rig die, because that's the
clearest explanation there is of what everything else here is doing.

---

## The controls that matter

**Gain** is the one the whole plugin is about, because it has a threshold in it. Below unity every
trip round the loop is dimmer than the last and the picture decays into whatever is being injected.
Above unity it grows until the clip stage stops it, and *the shape it grows into is the attractor*.
Unity sits at exactly 0.625 of the slider's travel, so you can find it in the dark.

**Drift** moves the operator's hands: slowly, at rates with no common multiple, so it never
repeats. Its depth is scaled by how stiff the rig is: a nudge that visibly moves a mirror rig does
nothing at all to a Sierpinski, which contracts by two and shrugs it off.

**Hue Rotate** is the difference between a picture and a performance. With it at zero the loop
converges to a fixed point. With a little it can't, because a fixed point would have to be a
colour that's its own rotation, so the structure keeps re-entering itself and the colour walks the
wheel for ever. Two thousandths of a turn per field is plenty.

**Inject Level is food, and too much of it is what makes a rig ugly.** Above unity the
attractor sustains itself, so the grain is only there to give the loop something to converge
from as Drift moves it. Turn it up and two things go wrong at once: the loop's half-finished
copies of the frame (the transients it's still working on, which are rectangles, because the
frame is a rectangle) get bright enough to read as boxes behind the picture, and the attractor
itself runs into the clip and loses its structure. If a rig looks like a white blob sitting on
faint grey boxes, that's this, and the fix is less grain rather than more gain. v0.1.2 retuned
Sierpinski, Koch, Dragon and Seeded for this very problem.

**Focus** is a slightly soft lens, and it's *inside* the loop: a low-pass filter inside a
feedback loop is what stops a hot rig collapsing into single-pixel noise. Sharp and hot is static;
soft and hot is what everyone recognises as video feedback. It's measured as a fraction of the
frame, so a preset looks the same on your preview and on a 4K output.

**Zoom below 1 gives you the tunnel.** A feedback tunnel is made of the screen's own edge,
re-photographed, so the camera has to be able to see *past* the frame, which means pulling back
rather than pushing in. Above 1:1 you get expanding blooms instead, which is a different and also good
thing.

**Saturation above 1 is a reaction term rather than a colour choice.** Chroma gain over one
amplifies whatever colour a pixel has, Focus spreads it to its neighbours, and the clip stops it:
that's a reaction-diffusion system, and its domains are colours. It's all there is to the Cell
Structures preset. Below 1.0 the same rig collapses to a dot.

**Field Rate** is the rig's own clock, not Resolume's. The picture evolves at the same speed
whether the host is managing 60 fps or dropping to 24.

---

## The rigs

The first seven are **tap sets**. A tap is one path from the screen back into the camera; a set of
taps is an iterated function system, and the fractal is its attractor. `Sierpinski` actually is three
affine maps, and the gasket assembles itself out of sensor noise.

| Rig | What it is |
|---|---|
| **Mirror** | One tap. A camera and a screen, which is the whole classic rig. |
| **Sierpinski** | Three half-scale taps on a triangle. The gasket. |
| **Koch** | Four third-scale taps. With Symmetry at 3 it is the snowflake. |
| **Dragon** | Two taps at 1/√2. The Heighway dragon. |
| **Fern** | Barnsley's four maps. One of them is singular — it is the stem, which is a line and not an area — so the loop drops it and the stem is missing. |
| **Kaleidoscope** | A mirror wedge: N unit-scale rotations. The camera's zoom is the *only* contraction here, so pushing it past 1:1 whites the picture out. |
| **Seeded** | A rig built from a number. Every seed is framed, because a seeded attractor's bounds are measured rather than assumed. |
| **Julia**, **Mandelbrot** | The iterator bank — analogue multipliers wired as a complex square. The only part of the plugin that holds a coordinate, and so the only part with a precision limit. |
| **Globe** | The rescan: the rig's screen is a sphere and the camera is looking at it. The loop underneath keeps running, so the texture on the globe is alive rather than a still that spins. |

**Symmetry** is a mirror wedge in front of the lens. It is how the snowflake is made from a Koch
*curve*: four taps plus a three-fold fold, for the cost of one coordinate wrap instead of the eight
extra taps the twelve-map snowflake system would need.

---

## Endless zoom, and where it ends

For every rig except the two escape-time ones, the zoom is **unlimited**. The camera's zoom is a
per-field multiplier applied to the picture, not a coordinate anyone stores, so after a thousand
fields at 1.02 the magnification is 1.02¹⁰⁰⁰, a number that never exists anywhere in the plugin.
There's nothing to overflow. Leave it running for an hour.

Julia and Mandelbrot do hold a coordinate, so they have the limit the others don't. Single
precision runs out around 1e5. **Extended** uses double-float arithmetic to reach about 1e13, for
roughly three times the cost, and a starved iteration count looks just like a precision failure
(both render a flat field), so raise **Iterations** before you blame the arithmetic.

---

## Using it as an effect

`SW Escapement+` takes your clip. Set **Inject** to `Clip` and the footage goes *into* the loop
rather than behind the picture, so the attractor is built out of its light and keeps developing
after the clip has moved on. **Mask Mode** and **Mix** decide how the result meets the original.

With Inject on anything else, the effect ignores the clip and renders its own rig over it, which
is a perfectly reasonable thing to want, and it's what the defaults do.

**Loop Opacity** is how strongly the loop's picture lands on the clip, laid over it or as the
key Mask Mode makes of it. It's the control the source calls **Opacity**. Up to v0.1.8 the
effect called it Opacity too, which is also the name of the Opacity Arena adds to every effect,
and Arena finds a control by its name, so only one of the two could be reached through REST,
Companion, OSC or a preset. **If you open a composition saved with an earlier Escapement+**, that
control comes back at its default, 1.0, so set it again. Saved source compositions are
unaffected.

---

## Presets in Resolume's preset menu

**Preset** holds twelve, the same in both plugins: Mirror Tunnel, Sierpinski, Koch Snowflake,
Dragon, Barnsley Fern, Kaleidoscope, Seeded Rig, Julia Drift, Mandelbrot Dive, Globe, Cell
Structures and Galaxy. Each is a working operating point; move any control it covers and the
dropdown drops back to Custom.

From v0.1.9 Resolume's own preset menu, the dropdown at the top of the source's or the effect's
panel, has thirteen in SW Escapement and fourteen in SW Escapement+: the twelve factory presets,
which also set the Preset control so the two agree, plus the ones the control doesn't have.

- **Deep Julia**, in both: Julia Drift with more iterations, a little escape zoom and the
  Spectrum palette.
- **Clip Kaleidoscope**, in Escapement+ only: the Kaleidoscope rig with your clip injected into
  the loop.

There's nothing to install. The first time Arena or Avenue loads each plugin, it writes its own
into `Documents/Resolume Arena/Presets/Sources/SW Escapement/` or
`Documents/Resolume Arena/Presets/Video Effects/SW Escapement+/` (Avenue's own folder in Avenue)
before Resolume reads that folder, so they're there on the first launch. Loaded anywhere but
Resolume, it writes nothing.

Where a factory preset has no opinion about a control, its copy in Resolume's menu leaves that
control alone too, exactly as the Preset control does. Every rig but Julia and Mandelbrot
leaves the escape-time controls (Iterations, Escape Zoom, Precision) where you had them, the
Julia and Mandelbrot presets leave Taps and Seed, only Kaleidoscope, Clip Kaleidoscope and
Seeded Rig set Taps, only Seeded Rig sets Seed, and Cell Structures leaves Inject Size.
Every one of them leaves **Field Rate**,
**Sync**, **Speed**, **Inject X/Y**, **Julia X/Y**, **Escape X/Y**, **Light**, **Palette Shift**,
**Mask Mode** and **Mix** alone, and the source's **Opacity**, Escapement+'s **Loop Opacity** and
Arena's own Opacity too.

Escapement only replaces a preset it wrote and you haven't changed: edit one and yours stays,
delete one and it stays gone. Delete a plugin's whole folder to get all of its back. Set
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## Credit

The rig this models is real: **The Light Herder**'s 4K Video Feedback Fractal Device, with cameras,
4K screens, half-mirrored glass and analogue knobs, and the operator as part of the loop. Its video
is [here](https://youtu.be/koDCabeh5kQ), and the claim in its description, *fractals without a
computer*, is this plugin's entire architecture (on a computer, admittedly).

MIT licensed. Source, issues and downloads at
[github.com/stoatworks-labs/escapement](https://github.com/stoatworks-labs/escapement).

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author.
> Both plugins **load and render in Resolume Arena 7.27.1**, on macOS and on Windows, and the
> Windows gate passes 15/15. That gate runs on Mesa llvmpipe, though, so it says nothing about an
> NVIDIA or AMD driver: **nothing here has ever run on a discrete GPU**, only on one Apple
> Silicon Mac. As of v0.1.9 both have been loaded in Arena 7.29 on macOS, where every preset in
> Resolume's own menu is listed and recalls exactly the values it should; that check sets values
> and reads them back rather than looking at the picture. v0.1.9 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins from the CI build, and SW Escapement listed with all 52 controls as declared and drew a picture; Arena on that software renderer then stopped answering its REST API partway through the gate (no crash was recorded; v0.1.8 does the same there), so SW Escapement+ and the presets are proven on macOS only.
> It's never been used on a show. `docs/NOTES.md` has what's still open.

# Escapement

**A video feedback rig for Resolume, and the fractals it settles into.**

Escapement models an optical video feedback rig: a camera looking at a screen
that's showing what the camera saw a field ago, through glass that splits the
light into several paths, with a proc amp in the cable and an operator playing
the gain against unity. It's the rig first, rather than a fractal generator with
a feedback effect bolted on.

The fractals are what that loop settles into. There's no Mandelbrot routine
driving the Mandelbrot rig's picture into a texture, just a bank of iterating
amplifiers. There's no code anywhere that draws a Sierpinski gasket either:
there are three half-scale taps on the vertices of a triangle, and the gasket is
where the loop goes.

**Video:** [What it does, in 68 seconds](https://www.youtube.com/watch?v=Ny12MsnFOmM)

The [project page](https://stoatworks-labs.com/software/escapement/) has the downloads, the [user guide](https://stoatworks-labs.com/software/escapement/guide/), the video and the [browser demo](https://escapement-demo.stoatworks-labs.com/).

Two plugins:

| | |
|---|---|
| **Escapement** | Source. A rig with nothing in front of the lens but what it makes itself. |
| **Escapement+** | Effect. The same rig with your clip in front of the lens — injected *into* the loop, so the fractal is built out of the footage. |

![One of Escapement's rigs a few fields into its loop: a colour seed in the centre and the grey trails of earlier passes fanning out](docs/hero.png)

<sub>One of the rigs a few fields into its loop: a colour seed in the centre and the greying trails of earlier passes fanning out through the split paths. Rendered by the plugin's own offline harness (`esctest`) rather than captured from Resolume.</sub>

---

<!-- downloads:start -->

## Download

**[v0.1.10](https://github.com/stoatworks-labs/escapement/releases/tag/v0.1.10)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`escapement-0.1.10-macos-universal.dmg`](https://github.com/stoatworks-labs/escapement/releases/download/v0.1.10/escapement-0.1.10-macos-universal.dmg) | 565 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`escapement-macos-universal.zip`](https://github.com/stoatworks-labs/escapement/releases/latest/download/escapement-macos-universal.zip) | 494 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`escapement-0.1.10-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/escapement/releases/download/v0.1.10/escapement-0.1.10-windows-x86_64-setup.exe) | 282 KB |
| x64 · .zip archive | [`escapement-windows-x86_64.zip`](https://github.com/stoatworks-labs/escapement/releases/latest/download/escapement-windows-x86_64.zip) | 309 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/escapement/releases](https://github.com/stoatworks-labs/escapement/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What's in it

**Ten rigs.** Mirror, Sierpinski, Koch, Dragon, Barnsley Fern, Kaleidoscope,
Seeded, Julia, Mandelbrot, Globe.

**Endless zoom and pan, with no precision limit.** The camera's zoom is a
per-field multiplier applied to the picture, not a coordinate anyone stores.
After a thousand fields at 1.02 the magnification is 1.02¹⁰⁰⁰, a number that
never exists anywhere in the plugin, so there's nothing to overflow and no
mantissa to run out of. Leave it running for an hour.

**A deep zoom where there *is* a coordinate.** The Julia and Mandelbrot rigs
hold one, so they have the limit the others don't: single precision runs out
around 1e5, and the Extended setting uses double-float arithmetic to reach about
1e13 for roughly three times the cost.

**Seeded rigs.** Type a number, get a rig. Every seed is framed, because a
seeded attractor's bounds are measured rather than assumed. Seed 4021 settles
inside 1.45 frame units and seed 7 spreads across 2.68, and any single constant
would crop one and shrink the other to a speck.

**3D by rescan.** The Globe rig puts the rig's screen on a sphere and points the
camera at it. The loop underneath keeps running, so the texture on the globe is
alive rather than a still that spins.

**Twelve factory presets**, each a working operating point, because a rig has a
small set of settings that produce anything at all and a very large set that
produce a black frame or a white one, and forty sliders over a black frame is no
way in.

### Presets in Resolume's preset menu

From v0.1.9 Resolume's own preset menu (the dropdown at the top of the source's
or the effect's panel) has thirteen in SW Escapement and fourteen in
SW Escapement+. Twelve are the factory presets, which also set the Preset control
so the two agree. The rest are Arena-only:

- **Deep Julia**, in both: Julia Drift with more iterations, a little escape
  zoom and the Spectrum palette.
- **Clip Kaleidoscope**, in Escapement+ only: the Kaleidoscope rig with your clip
  injected into the loop.

There's nothing to install. The first time Arena or Avenue loads each plugin, it
writes its own into `Documents/Resolume Arena/Presets/Sources/SW Escapement/` or
`Documents/Resolume Arena/Presets/Video Effects/SW Escapement+/` (Avenue's own
folder in Avenue) before Resolume reads that folder. Loaded anywhere but
Resolume, it writes nothing. Where a factory preset has no opinion about a
control, its copy in Resolume's menu leaves that control alone too, exactly as
the Preset control does. All of them leave Field Rate, Sync, Speed, Inject X/Y,
Julia X/Y, Escape X/Y, Light, Palette Shift, Mask Mode and Mix alone, and the
source's Opacity, Escapement+'s Loop Opacity and Arena's own Opacity too.
Escapement only replaces a preset it wrote and you haven't changed: edit one and
yours stays, delete one and it stays gone. Delete a plugin's folder to get all of
its back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

### Fixed in v0.1.9

- **The source's alpha.** Resolume reads a source's output as straight alpha,
  and Escapement wrote it premultiplied, so at Opacity below 1 it came out too
  dark (half opacity looked like a quarter) and the Globe had a dark ring round
  its edge. The source now writes straight alpha. The effect and the browser
  demo are unchanged.
- **Resolume's GL state.** Escapement left blending switched on and changed its
  texture bindings, which could alter what Resolume or the next plugin drew after
  it, and wherever its frame wasn't opaque, whatever was already in Resolume's
  frame showed through. It now puts back everything of the host's it touches and
  draws every pass with blending off.
- **Escapement+'s Opacity is now Loop Opacity.** It had the same name as the
  Opacity Arena adds to every effect, and Arena finds a control by its name, so
  only one of the two could be reached through REST, Companion, OSC or a preset.
  A composition saved with an earlier Escapement+ brings that control back at
  its default (1.0), so set it again. The source keeps its Opacity, and saved
  source compositions are unaffected.

---

## Install

Download the release, unzip, and drop both bundles into:

- **macOS** — `~/Documents/Resolume Arena/Extra Effects/`
- **Windows** — `%USERPROFILE%\Documents\Resolume Arena\Extra Effects\`

Restart Resolume. `SW Escapement` appears under Sources; `SW Escapement+`
under Effects. The `SW ` prefix groups every Stoatworks plugin together in
the browser; *Escapement+* is *Escapement Feed* shortened to fit FFGL's
sixteen characters. The file is still `Escapement Feed.bundle`, so an
upgrade replaces it in place.

macOS builds are universal (Apple Silicon and Intel), signed and notarised, so
Gatekeeper won't object. The Windows builds aren't signed, so SmartScreen will,
once (see `docs/UNSIGNED.md`).

## Build

```bash
git clone --recursive https://github.com/stoatworks-labs/escapement
cd escapement
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build      # straight into Resolume's plugin folder
```

## Playing it

The one control that matters is **Gain**, and it matters because it has a
threshold in it. Below unity every trip round the loop is dimmer than the last
and the picture decays into whatever is being injected. Above unity it grows
until the clip stage stops it, and the shape it grows into is the attractor.
Unity is at 0.625 of the slider's travel, exactly, so you can find it in the
dark.

**Hue Rotate** is the difference between a picture and a performance. With it at
zero the loop converges to a fixed point and stops. With a little, it can't
converge (a fixed point would have to be a colour that's its own rotation), so
the structure keeps re-entering itself and the colour walks the wheel forever.
Two thousandths of a turn per field is plenty.

**Focus** is a slightly soft lens, and it's inside the loop. Sharp and hot
breaks up into single-pixel noise; soft and hot is the thing everyone
recognises as video feedback. It's measured as a fraction of the frame, so a
preset looks the same on your preview and on a 4K output.

**Zoom below 1 gives you the tunnel.** A feedback tunnel is made of the screen's
own edge, re-photographed, so the camera has to be able to see past the frame,
which means pulling back rather than pushing in. Above 1:1 you get expanding blooms
instead, which is a different and also good thing.

**Drift is what keeps it alive, and it's on by default.** A feedback loop with
every knob held still is a contraction mapping: it converges on its attractor and
then stops, for ever, and zooming doesn't help because a self-similar attractor
magnified is the same attractor. Real rigs never go still because a person is
always moving the cameras. Drift is that person: slow, wandering, and running at
mutually irrational rates so it never repeats. Turn it to zero and the rig will
settle within seconds, which is worth doing once just to see it happen.

**Field Rate** is the rig's own clock, not Resolume's. The picture evolves at
the same speed whether the host is managing 60 fps or dropping to 24.

---

## Credit where it is due

The rig this models is real: **The Light Herder**'s 4K Video Feedback Fractal
Device, with cameras, 4K screens, half-mirrored glass and analogue knobs, and the
operator as part of the loop. Its video is
[here](https://youtu.be/koDCabeh5kQ), the claim in its description is *fractals
without a computer*, and that claim is this plugin's entire architecture (on a
computer, admittedly). See `ATTRIBUTIONS.md`.

## Licence

MIT. See `LICENSE`.

Attribution for the rig this models is in `ATTRIBUTIONS.md`.

# escapement

A video feedback rig, and the fractals it settles into, as **two** FFGL plugins
for Resolume Arena/Avenue: a source (`Escapement`) and an effect that feeds the
clip into the loop (`Escapement Feed`). C++/GLSL, CMake MODULE → universal
`.bundle` (macOS) + Windows `.dll`. Public MIT repo.

Read `AGENTS.md` before changing the loop, the taps or the proc amp.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build`
- Install both bundles to Resolume: `cmake --install build`
- Render a frame offline: `./build/esctest --out /tmp/f.png --fields 300`
- A factory preset: `./build/esctest --out /tmp/f.png --preset 3`
- The effect over a test clip: `./build/esctest --out /tmp/f.png --effect`
- Contact sheet of every preset: `./build/esctest --contact /tmp/sheet.png`
- List parameters: `./build/esctest --list`
- Set anything by name: `--set "Gain=0.6" --set "Rig=1"`

## Browser demo
- Serve it: `python3 -m http.server 8794 --directory demo`
- The shaders are copied from `source/Shaders.cpp`, not rewritten. Prove it:
  `python3 demo/tools/check_shaders.py`
- **The preset table is DUPLICATED in `demo/plugin.js`** (`PRESETS`), by hand,
  in host 0..1 like `Presets.h`. `python3 demo/tools/check_presets.py` (in
  `verify.sh`) compares the two value by value; a retune applied to only one
  ships a demo showing the old look.
- The kit under `demo/vendor/` is vendored from
  `stoatworks-backend/resolume-demo/kit/` — fix bugs THERE, not here.
- Deployed at `https://escapement-demo.stoatworks-labs.com`.

## Verify
- Everything: `tools/verify.sh`
- The tap sets against published constants: `./build/esctest --taps`
- The rig's clock is frame-rate independent: `./build/esctest --rate`
- Loop gain predicts the picture: `./build/esctest --stability`
- A hostile rig leaves no NaN: `./build/esctest --guard`
- Every preset draws something with structure in it: `./build/esctest --presets`
- Every preset is still MOVING once settled: `./build/esctest --liveness`
- Chroma gain above unity is what keeps a rig alive: `./build/esctest --reaction`
- The same preset is the same rig at every raster: `./build/esctest --scale`
- How alive is one rig? `./build/esctest --motion --preset 11`
- The source's output is straight alpha: `./build/esctest --alpha`
- The host's GL state comes back, its FBO stays out: `./build/esctest --glstate`
- Each instant drawn N times, on the plugin's own clock:
  `./build/esctest --out /tmp/f.png --repeat 3` (verify.sh's repeat-safe step
  compares `--repeat 1` with `--repeat 3` byte for byte, four ways)
- Names in BOTH builds: `./build/esctest --names` (16 characters, no name used
  twice, and no effect control called "Opacity")
- No dead controls: `python3 tools/sweep.py`

## Presets in Resolume's own menu
- `source/Presets.h` is the source of truth, plus `presets/arena-extra.json`
  for the Arena-only ones (`"both"`, or a plugin's own name for one build only).
- Regenerate `presets/arena.json`: `python3 tools/arena_presets_table.py`
  (`--check` is what verify.sh runs). A `-1` in Presets.h becomes that preset's
  `"leave"` list, so Resolume's copy leaves the control alone as the Preset
  control does. `keep` in it is what no preset ever writes.
- Then write `presets/arena/**.xml`:
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build .`
  The XML is committed and compiled in (`cmake/ArenaPresets.cmake`, ledger key
  `ES01`). verify.sh's `build . --check` fails on stale XML, and skips without
  the backend checkout.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored:
  fix them in the backend's `resolume-presets/`, then its `sync.sh`.
- In the host: `arena_presets.py check` (same kit) adds each plugin with each
  preset in a running Arena and reads the values back over REST.
- `STOATWORKS_ARENA_PRESETS=off` stops the plugin writing anything.

## Notes
- **The fractals are the loop's attractor, not a formula.** A tap set is an
  iterated function system; `Taps()` returns three affine maps and the gasket
  arrives on its own. If you are tempted to draw a fractal, the rig is wrong
  somewhere.
- **The taps SUM. They are not averaged.** Averaging is a loop gain of 1/N
  dressed up as a normalisation and it deletes the attractor — five rigs
  rendered black before this was fixed.
- **A tunnel is made of the SCREEN EDGE**, re-photographed. It needs Zoom
  *below* 1 so the camera can see past the frame. Above 1:1 an injected spot
  inflates into a smooth disc with no structure in it.
- **The rig keeps its own clock.** Fields, not frames. `esctest --rate` is the
  test that fails if anyone makes it one trip round the loop per rendered frame.
- **A rig with the hands off goes still, and that is Banach's theorem, not a
  bug.** A contraction mapping with constant coefficients has exactly one
  attracting fixed point; the loop reaches its attractor and then maps it to
  itself for ever. Endless zoom does not help — a self-similar attractor
  magnified is the same attractor. **Drift** is the only thing that keeps a rig
  alive, it is on by default in every preset, and `--liveness` is the test.
- **Autonomous life is a CHROMA instability, not a delay.** Saturation above
  unity is the reaction term, Focus is the diffusion, and the clip is the
  ceiling: that is a reaction-diffusion system whose domains are colours. It is
  what `Cell Structures` is. Below 1.0 chroma gain the same rig collapses to a
  dot — `--reaction` is the pair that proves it.
- **A loop delay was tried and removed.** Latency ought to destabilise a loop
  (Ikeda), and it measurably does not here: a soft clip is monotone, so positive
  feedback through it is bistable and settles, and at a fixed point every delayed
  copy is identical anyway. It cost a float frame per field of delay and moved a
  settled picture by 0.005. See AGENTS.md.
- **Drift depth scales with the rig's compliance, `1 - c`.** A camera nudge moves
  an attractor by about `t/(1-c)`, which spans two orders of magnitude between
  Sierpinski (stiff) and a mirror rig at 0.98 (compliant). One depth cannot serve
  both; the first attempt proved it.
- **Anything animated runs on FIELD time**, never the host clock. Drift and spin
  advance by `fields / fieldRate`, per field, inside the loop — hoisting either
  to once per frame makes the picture depend on the host's frame rate and
  `--rate` fails.
- **A parameter change must NOT clear the frame store** — the opposite of the
  fleet's GPU habit. The store is the instrument's memory.
- **Every `df64` intermediate is `precise`.** Without it Apple's compiler
  reassociates Dekker's split away and the deep zoom silently has 24 bits. It
  does not fail to compile and it still differs from the single-precision path.
- **Loop gain and contractivity are different questions.** Amplitude vs
  geometry. Running them together is what mistuned every preset in the first
  draft.
- Focus is a `textureLod` bias on the tap fetches — a low-pass filter *inside*
  the loop, which is what stops a hot rig collapsing into single-pixel noise.
  Not a blur to be moved to the end.
- **Focus is a FRACTION OF THE FRAME, converted to a lod by `FocusLod` at the
  raster size.** A lod is a number of texels, so a fixed one blurs a quarter as
  much of the picture at 720p as at 180p — and since the blur is the diffusion
  length, it sets the size of everything the loop grows. Cell Structures rendered
  8 domains across the frame at 320x180 and 36 at 1280x720 from one preset.
  `--scale` is the guard. Anything else measured in pixels has the same problem.
- `sample`, `input`, `output`, `filter`, `common`, `active` are GLSL reserved
  words. Shader errors surface only at runtime, in the diagnostics log.
- FFGL truncates every parameter name at 16 characters. `esctest --names`.
- **Arena keys a control by its NAME** (REST, Companion, OSC, presets), and
  adds an "Opacity" of its own to every EFFECT. Escapement+'s own opacity is
  therefore `Loop Opacity` (same id as the source's `Opacity`); `--names`
  refuses a duplicate or an effect control called "Opacity". Renaming a
  released control resets it in every saved composition, which is why the
  source kept its name.
- **Resolume reads a SOURCE's output as straight alpha** and an effect's as
  premultiplied (measured in Arena 7.29). The source build's display pass is
  compiled with `ESCAPEMENT_STRAIGHT_ALPHA`; the effect and the browser demo
  stay premultiplied. `--alpha`.
- **`HostState` (Escapement.cpp) saves and restores the host's GL state** round
  `Render`: blend enable, the active unit and the bindings on units 0–2, the
  program, the vertex array, both framebuffers, the viewport and the clear
  colour. Blending is OFF for every pass, the display pass included. A new
  texture unit or a piece of state Render touches goes in it. `--glstate`.
- **A repeated host instant runs no fields**, because the rig advances by
  ELAPSED host time. Checked rather than fixed: `--repeat 3` against
  `--repeat 1` is byte-identical. Pinned field counts (every other check) hide
  this, which is why `--repeat` hands the clock to the plugin.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can
  widen it, so every numeric parameter is 0..1 and mapped in `Controls.cpp`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no
  host can instantiate the plugin at all.
- `escapement_core` is an OBJECT library, not STATIC — the plugin registers
  itself from a file-scope constructor nothing references by name.
- macOS build must be universal. Verify with `lipo`, never the build log.
- **The grain is the SEED, not the fuel.** Above unity the attractor sustains
  itself; injection only has to give it something to converge from as Drift
  moves it. Three presets injected at host 0.500 (physical 0.14), which lit
  the loop's transient copies of the frame brightly enough to read as boxes
  AND drove the attractor into the clip. Cutting the food is what fixed the
  "ugly squares"; `--liveness` is what stops you cutting it too far, and
  **Drift is the lever that buys liveness back without re-lighting them**.
- **The constructor defaults ARE the Mirror Tunnel preset, by hand.** They went
  out of step once — the preset was retuned and the defaults were not, so the
  plugin opened on a rig at 1.28 round the loop that saturated to white. Retune
  one, retune the other.
- **GLSL ES 3.00 has no `precise`**, so the browser demo's port strips it and a
  deep zoom there may be coarser than in the plugin. Disclosed on the page.
- Public repo. "Commit" = commit **and** push.

## Not done yet

- **OpenFX target.** Nothing of it is in this repo: there is no
  `external/openfx` here and never has been. The SDK subset and the CMake
  pattern would come from orrery. Escapement's picture is a GPU feedback loop and
  an OFX host wants a CPU render of an arbitrary frame in arbitrary order —
  which a loop with history cannot answer without being reimplemented.
  Deliberately deferred.
- **Only one GPU.** Arena 7.27.1 runs both plugins on macOS and Windows and the
  Windows gate passes 15/15, but on Mesa llvmpipe — nothing has run on a
  discrete NVIDIA or AMD card. v0.1.9 has been loaded in Arena 7.29 on macOS,
  where every Arena preset is listed and recalls exactly over REST; the alpha
  and GL-state fixes are checked in the harness. v0.1.9 on Windows:
  Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded both plugins from the CI build, and SW Escapement listed with all 52 controls as declared and drew a picture; Arena on that software renderer then stopped answering its REST API partway through the gate (no crash was recorded; v0.1.8 does the same there), so SW Escapement+ and the presets are proven on macOS only.
- **`Cell Structures` wants an eyes-on judgement.** It was flagged as reading
  like flat wedges; the scale half of that was the texel-measured Focus, now
  fixed and guarded by `--scale`. Nobody has looked at it since.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside
Resolume), no bundle command. It covers the failures that all look identical
from outside ("it does nothing"): a shader that will not compile, a frame store
that would not allocate, and a tap dropped as singular.

    ~/Library/Logs/escapement/escapement.YYYY-MM-DD.log

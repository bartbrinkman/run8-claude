# 00 The platform

Everything the mods share: how the game loads the mod, how the mod reaches the game, its settings, its log, its menu.

## The game, as far as the mod needs it

- A 64-bit .NET Framework 4 WinForms program. It draws with Direct3D 11 through **SharpDX Toolkit** (`SharpDX.Toolkit.Graphics`:
  `GraphicsDevice`, `Effect`, `EffectData`, `Buffer`, `Texture2D`, `RenderTarget2D`, `DepthStencilBuffer`). Its menus
  and windows are **Noesis GUI 2.1** XAML (`Noesis.GUI.dll`). The SharpDX and Noesis DLLs ship beside the exe.
- Its shaders are compiled Toolkit effect files in `Content\Shaders\*.tkb` (load with `EffectData.Load(path)`). The
  install also ships `SharpDX.Toolkit.Compiler.dll`: compile HLSL effects at run time with its `EffectCompiler`.
- Its renderer is deferred: a G-buffer (color, normal, depth, a stencil/AO target), then the sun and lights, then a
  composite, a haze pass, and a final pass that copies the result into the window.
- The world is in **tiles**. A tile is **844.3211059570312 m** east-west by **1026.0821533203125 m** north-south. A place
  is a tile index (integers x, z) and a position in the tile: x east (0 to 844.32), y up (meters, sea level based),
  z **south** (0 to -1026.08, so z is negative inside a tile). A neighbor tile one step east is at +844.32 m in x; one
  step with tile z + 1 is at -1026.08 m in z (tile z grows to the north). Vehicles, scenery, track and the camera share
  this frame.
- The camera is a game object with: the tile it is in, its position in the tile, pitch / yaw / roll in radians, a vertical
  field of view in degrees, and a reference to the unit it rides (null when free).
- A **session** is a loaded region. Without one the game's main game-state object (a static field) is null. The game
  builds its in-session menus again for every session.

## The loader: `dxgi.dll`

A native x64 DLL, placed beside the game's exe, that Windows loads instead of System32's `dxgi.dll` (the game loads
`dxgi.dll` at start, searching its own folder first).

- Forwards every export of System32's `dxgi.dll` by name and ordinal: `ApplyCompatResolutionQuirking`, `CompatString`,
  `CompatValue`, `CreateDXGIFactory`, `CreateDXGIFactory1`, `CreateDXGIFactory2`, `DXGID3D10CreateDevice`,
  `DXGID3D10CreateLayeredDevice`, `DXGID3D10GetLayeredDeviceSize`, `DXGID3D10RegisterLayers`,
  `DXGIDeclareAdapterRemovalSupport`, `DXGIDisableVBlankVirtualization`, `DXGIDumpJournal`, `DXGIGetDebugInterface1`,
  `DXGIReportAdapterConfiguration`, `PIXBeginCapture`, `PIXEndCapture`, `PIXGetCaptureState`,
  `SetAppCompatStringPointer`, `UpdateHMDEmulationStatus`. The real DLL is loaded from `GetSystemDirectory() + \dxgi.dll`
  on first use. (Each forwarder may pass eight integer-sized arguments through; no export takes floats.)
- On process attach: only if the process's exe file name is exactly `Run-8 Train Simulator V3.exe` (case-insensitive)
  **and** `R8Hook.dll` exists in the exe's folder, it logs `in the game, R8Hook.dll beside it: waiting for the game's
  runtime` and starts a thread. Otherwise it only forwards.
- The thread polls every 100 ms, up to 2 minutes, for `clr.dll` to be loaded and a .NET runtime in the process to be
  started (`CLRCreateInstance` -> `ICLRMetaHost::EnumerateLoadedRuntimes` -> `ICLRRuntimeInfo::IsStarted`). Then it calls
  `ICLRRuntimeHost::ExecuteInDefaultAppDomain(<folder>\R8Hook.dll, "R8Hook.Hook", "Start", <folder with trailing
  backslash>)` and logs `loaded R8Hook.dll: hr 0x%08lx, Start returned %lu`. On timeout it logs
  `the game's runtime did not start within 2 minutes; R8Hook.dll not loaded`.
- Removing the mod is deleting the DLLs. Only one `dxgi.dll` can be in the folder (not combinable with ReShade).

## The log: `run8hook.log`

In the game's folder, appended, one line per event, CRLF:
`yyyy-MM-dd HH:mm:ss <source>: <text>`, where `<source>` is `dxgi.dll` for the loader and `R8Hook` for the managed part.
The managed part logs: its start (`started in Run-8 Train Simulator V3.exe`), every command and its answer, every
menu insertion, every mod's on and off, every error. A repeating error is logged once until its message changes.
Logging never throws.

## The managed hook: `R8Hook.dll`

- Namespace `R8Hook`, a public static class `Hook` with `public static int Start(string arg)`: `arg` is the game's
  folder. It returns 0 at once after starting its background threads:
  - the command port's listener (only when `R8Hook.ini` has the line `control=1`; else it logs
    `command port off (R8Hook.ini: control=1 to turn it on)`),
  - the Ballast Blend loop,
  - the graphics loop (all the other parts).
- Everything is reached by **reflection** on the game's own objects. The mod does not patch code. Type lookup: search
  every loaded assembly for the type name.
- **The game's thread.** The game's objects (its device, its menus, its effects) are only touched on the game's UI
  thread: call `BeginInvoke` on the game's main `System.Windows.Forms.Form` (held by the game's main window object) and
  wait for the result, at most 30 s (`err the game's thread did not run it within 30 s`). Each piece of work done this
  way is small; long work runs in the background and only its result is swapped in on the game's thread.
- **The loops.** Each loop sleeps 250 ms, skips while `Application.OpenForms.Count == 0`, then runs its ticks on the
  game's thread. The graphics loop's ticks, in this order: Supersampling, Ground Texture Occlusion (beds and roads),
  the terrain ground, Points and Guard Rails, Heat Shimmer, TSC-X, UI Style, the menus. The Ballast Blend loop runs
  its own tick. An exception in a tick is caught and logged (once per distinct message), and the next tick runs.
- **No session**: each tick first checks for a session. Without one it does nothing, except to forget what it held
  for the previous session (a new session's tiles, meshes and menus are new objects).
- Per-object bookkeeping (what was replaced, what the game's original was) is held in weak tables keyed by the game's
  object (`ConditionalWeakTable`), so that what the game drops is forgotten, and memory stays bounded.

## Settings: `R8Hook.ini`

In the game's folder. One `key=value` per line. Read again whenever needed (no cache), so a change applies at the next tick.

- Writing a key: read all lines, drop empty lines and the lines that start with `key=`, append `key=value`, write back
  with CRLF line ends. Never throws (logs the error).
- A boolean item that is **on by default** is off only when the file has the exact line `key=0`. Any other value, or no
  line, means on. An item **off by default** is on only with the exact line `key=1`.

| Key | Meaning | Default |
|---|---|---|
| `beds` | Switches: Ballast Blend | on |
| `blades` | Switches: Points and Guard Rails | on |
| `relief` | Ground Texture Occlusion | on |
| `heat` | Heat Shimmer | on |
| `uistyle` | Claude UI Style (from the next start) | on |
| `ss` | Supersampling scale 1 (off) to 4 | 2 |
| `ssaa` | internal: the game's own anti-aliasing setting saved while supersampling holds it off | absent |
| `reliefdepth` | the ballast relief's depth in cm | 2.5 |
| `reliefshadow` | 1: the relief's own sun shadow | 0 |
| `tscx` | 1: Use TSC-X | off |
| `tscx.<lever>` | a lever's TSC-X input: `<axis index>`, `<axis index>!` (inverted), or `none` | see 09 |
| `tscx.fn.<function>` | a function's TSC-X button number, or `none` | see 09 |
| `control` | 1: the command port | off |

## The Claude menu

- The game's options menu bar is the Noesis `UserControl` built from `OverheadOptionsMenu.xaml` (held by a static
  property of the game's menu manager, as the child control of a dialog object). It is built again for each session:
  whenever that `UserControl` instance changes, insert the mod's items again.
- Its **Graphics** menu has a `MenuItem` named `UseVignette` (the "Vignette" item). Create a new `MenuItem` of the same
  type with Header `Claude` and insert it in the same parent's `Items` right after `UseVignette`. Log
  `Claude in Options > Graphics`.
- Its children, always in this order (only the parts built; see SPEC.md, Choose what to build):

  | Item | Kind |
  |---|---|
  | `Supersampling` | submenu: `Off`, `2x`, `3x`, `4x` |
  | `Switches: Ballast Blend` | checkable |
  | `Switches: Points and Guard Rails` | checkable |
  | `Ground Texture Occlusion` | checkable |
  | `Heat Shimmer` | checkable |
  | `Claude UI Style` | checkable |

  The four visual items keep this relative order whichever tick inserts them first.
- A checkable item: `IsCheckable = true`, `StaysOpenOnClick = true`, `IsChecked` from the settings. Its `Click` reads
  `IsChecked`, writes the setting, applies the change at once (except Claude UI Style, see 07) and logs it.
- The TSC-X items go in the game's **Controls** menu (09). The Views menu and the other items are in 08.

## Rules every graphics part follows

1. **Replace, never edit, the game's resources.** Build a new effect, buffer or texture; keep the game's original; swap
   the game's reference to point at yours. Turning the part off puts the game's original back. Dispose only what you made.
2. **Effects are the game's own plus yours.** Load the game's effect file from `Content\Shaders\<name>.tkb` with
   `EffectData.Load`, compile your HLSL with the Toolkit `EffectCompiler`, and replace only the shader entries named in the
   part's spec (a pass's pipeline links: link 0 the vertex shader, link 4 the pixel shader). Where your vertex shader
   would be shared with a technique you must not change, append it as a new shader and point only your technique's link 0
   at it. Then `new Effect(device, effectData)`.
3. **Notice the game replacing its effect.** Each tick: if the game's field holds neither your effect nor the game
   effect you replaced, the game made a new one (for example after a settings change): build yours again from it.
4. **Parameter caches.** Some of the game's passes fetch their effect's parameters once. After a swap of the final pass's or
   the haze pass's effect, call the game's own method that fetches them again (a parameterless static method of the
   renderer that reads the final, haze and composite effects' parameters into fields). For the terrain effect, clear the
   game's static flag that says its parameters are cached.
5. **Compile errors** are logged with the compiler's messages, the game's own effect stays in place, and the error is
   not logged again until it changes.
6. **Vertex layouts.** The game's track vertex struct's field names are obfuscated: find each field by its
   `VertexElement` attribute's semantic: `SV_Position`, `NORMAL`, `TEXCOORD0`, `TANGENT`, `BINORMAL`. Read a buffer with
   its generic `GetData<T>()`; make a new one with the Toolkit `Buffer.Vertex.New<T>(device, T[])` /
   `Buffer.Index.New<int>(device, int[])`.
7. **GPU work only on the game's thread.** Reading a GPU buffer from another thread crashed the game: read every buffer
   you need on the game's thread first, keep the arrays, and give only arrays to background work.

# 02 Supersampling

**Graphics > Claude > Supersampling ▸ Off / 2x / 3x / 4x.** Setting `ss` (1 to 4), default 2. The scene is drawn
at s times the window's width and height and averaged down into the window in linear light: smooth edges.

## What the game has

- A render-scale factor in the game's options object: a float, normally 1, that the game multiplies the window's size by
  to size its G-buffer and scene targets, and that the game itself never sets to anything else. Find it in the code that
  sizes the render targets.
- The presenter's depth-stencil buffer (`GraphicsDevice.Presenter.DepthStencilBuffer`), which the scene binds together
  with the G-buffer. Direct3D 11 binds nothing when a depth buffer's size differs from the render targets' (the frame
  comes out blank), so it must be resized with the targets.
- Two static "remake the render targets" flags the game's own graphics settings set when a size-related option changes;
  on the next frame the game rebuilds its targets and runs the set-up that goes with them (shadows included).
- The final pass: technique `FinalRender` of the effect loaded from `Content\Shaders\Composite01.tkb`, held in a static
  field of the renderer. Its pixel shader copies the scene into the back buffer through a point sampler, so at s > 1 it
  keeps one sample out of s × s.
- The game's own anti-aliasing setting: an enum in the options object with an `Off` value (its FXAA / SMAA). Its SMAA
  sizes its search by the window, not by the scene, so it must be off while supersampling is on.

## The scale

- `SsMax = max(1, min(4, 16384 / max(backBufferWidth, backBufferHeight)))`: the scene must fit D3D11's 16384 texels a
  side. If the back buffer cannot be read, SsMax is 2.
- The scale in use: `ss` from the settings clamped to 1..SsMax; with no `ss` line, `min(2, SsMax)`.

## Each tick (with a session)

1. The submenu: when the Claude item is new, add a submenu `Supersampling` with items `Off`, `2x`, `3x`, `4x`
   (each checkable, `StaysOpenOnClick`, `Tag` = "1".."4"). The one in use is checked. Items above SsMax are disabled
   (`IsEnabled = false`).
2. Apply:
   - If the game's render scale differs from s by more than 0.001: set it to s; remake = true.
   - If the presenter's depth buffer is not (back buffer width × s) by (back buffer height × s): make a new
     `DepthStencilBuffer` with the old one's description at the new size, set it as the presenter's depth buffer (the
     property's non-public setter), dispose the old one only if it was one you made; remake = true.
   - If the game's scene target exists and its width is not back buffer width × s: remake = true.
   - remake: set both of the game's "remake the render targets" flags.
   - The final pass: at s > 1, if the game's final effect is not yours: build yours (below) unless you have one built
     from this same game effect, keep the game's, put yours in its field, refresh the parameter cache (00, rule 4). At
     s = 1, if yours is in place, put the game's back and refresh.
   - The game's anti-aliasing: at s > 1, if it is not `Off`: save its value (in memory and as `ssaa=<name>` in the
     settings, so that a game that saves its settings while supersampling is on does not lose it), set it to `Off`, log
     `Supersampling: the game's anti-aliasing <value> off`. At s = 1 with a saved value (from memory, else from `ssaa=`):
     put it back, remove `ssaa=`, log `Supersampling off: the game's anti-aliasing <value> back`.
   - Reply / log text: `ok supersampling off|<s>x: scene <w>x<h>`.
3. A click on a scale item: clamp it to 1..SsMax, write `ss=<s>`, update the check marks, apply at once, log the result.

## The final pass's pixel shader

Built from the game's `Composite01.tkb`: compile an effect with a technique `FinalRender` (one pass, pixel shader only,
`ps_5_0`) and copy its pixel shader into the game's effect data in place of `FinalRender`'s pass 0 pixel shader (link 4).
Inputs as the game's: `Texture2D ColorMap`, `sampler MapSampler`, the pixel's `float2 uv : TEXCOORD` and
`float4 pos : SV_Position`. The shader:

- `s = max(1, round(abs(ddx(uv.x)) × ColorMap width))`: the scale, from the uv's slope (1 at 1x: a plain copy).
- For each of the s × s texels at `int2(pos.xy) × s + (i, j)`: load it (`Load`, no filtering), take
  `pow(max(rgb, 0), 2.2)`.
- Output `float4(pow(sum / (s × s), 1/2.2), 1)`.

## Acceptance

- A1. With `ss=2` (or no line) at 2560x1440: the scene targets are 5120x2880 (reply of `ss`), the depth buffer the same,
  the game's anti-aliasing reads `Off`, the frame draws normally (not blank, shadows present).
- A2. `ss off`: the game's targets back at the window's size, the game's own final effect back, the game's anti-aliasing
  back to its earlier value, `ssaa=` gone from the settings.
- A3. The menu shows the scale in use checked; at a window where SsMax < 4 the items above it are disabled.
- A4. A screenshot at `ss 2` and one at `ss off` from the same camera (`cam`): along high-contrast edges (rails against
  ballast, catenary against sky) the 2x shot has intermediate pixel values where the off shot has a hard step; flat
  areas differ by no more than noise.
- A5. Turning it on and off ten times in a row leaves no error in the log and the frame rate where it started.
- A6. Measure and report fps at 1x, 2x, 3x at one fixed camera.

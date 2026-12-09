# run8-claude

A spec for a graphics, interface and controls mod for Run8 Train Simulator V3 (version 3.6). There is no code here:
Claude Code reads the spec, builds the mod, writes its own tests and validates each part in the running game.

## Keep it on your own PC

The mod Claude builds is for your own PC and your own licensed copy of Run8. Do not share or publish it: not the DLLs,
not the sources, not decompiled code. It is built from the game's own code. The game's third-party libraries (FMOD,
Noesis, SilverLining, PIEHid64Net and others) are never decompiled and never copied: the mod uses them in place.

## Start

Open Claude Code in an empty folder and prompt:

```
Clone https://github.com/bartbrinkman/run8-claude and build the mod in its SPEC.md.
```

Claude first asks which parts to build. It then builds and tests them one at a time, and asks before it starts Run8.
It finishes with `REPORT.md`: every check with its result and evidence.

## What the spec describes

**Graphics**, each on or off in the mod's menu, Options > Graphics > Claude:

- Supersampling: renders at 2x, 3x or 4x and averages down.
- Ground Texture Occlusion: depth and self-occlusion on ballast, roads and terrain.
- Switches: Ballast Blend: the beds where two tracks overlap at a switch blend into each other.
- Switches: Points and Guard Rails: tapered switch points and flared guard and wing rails.
- Heat Shimmer: heat over radiators and exhaust stacks once an engine runs.

![A switch, without (top) and with (bottom) Ballast Blend](screenshots/ballast-blend.jpg)

![Switch points and guard rails, without (top) and with (bottom) the mod](screenshots/points-guard-rails.jpg)

![Ballast, without (top) and with (bottom) Ground Texture Occlusion](screenshots/ground-occlusion.jpg)

**Interface**:

- Claude UI Style: a dark restyle of the game's menus and windows.
- A Views menu, and more items in the game's own menus.

**Controls**:

- The TSC-X desk controller, through the game's own cab control interface.

![The TSC-X window: the Levers and Functions tabs](screenshots/tscx.jpg)

**Base**:

- The loader, settings, log and a local command port for tools and tests.

## Requirements

- Windows 10 or 11, 64-bit.
- Run8 Train Simulator V3, version 3.6, installed and licensed.
- Visual Studio 2022 with the C++ tools.
- [Claude Code](https://claude.com/claude-code).

## Contents

| Path | Contents |
|---|---|
| `SPEC.md` | The rules, the choice of parts, the deliverables and the order of work |
| `mods/` | One spec per part |
| `validation.md` | How to test, the test sites, and when the build is done |
| `screenshots/` | Pictures of the mod in the game, for this README |
| `data/` | Measured data: radiator and stack positions, roadbed tie outlines, the Sofia Sans fonts |

Not affiliated with or supported by Run8 Studios.

# run8-claude

Claude is a graphics, interface and controls mod for Run8 Train Simulator V3 (version 3.6). This repository holds its
spec, with no code. Claude Code builds the mod from it, writes its own tests and validates each part in the running
game.

## Start

Open Claude Code in an empty folder and prompt:

```
Clone https://github.com/bartbrinkman/run8-claude and build the mod in its SPEC.md.
```

Claude first asks which parts to build. It then builds and tests them one at a time, and asks before it starts Run8.
It finishes with `REPORT.md`: every check with its result and evidence.

## The mod

**Graphics**, each on or off in Options > Graphics > Claude:

- Supersampling: renders at 2x, 3x or 4x and averages down.
- Ground Texture Occlusion: depth and self-occlusion on ballast, roads and terrain.
- Switches: Ballast Blend: the beds where two tracks overlap at a switch blend into each other.
- Switches: Points and Guard Rails: tapered switch points and flared guard and wing rails.
- Heat Shimmer: heat over radiators and exhaust stacks once an engine runs.

**Interface**:

- Claude UI Style: a dark restyle of the game's menus and windows.
- A Views menu, and more items in the game's own menus.

**Controls**:

- The TSC-X desk controller, used as the game's RailDriver.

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
| `data/` | Measured data: radiator and stack positions, roadbed tie outlines, UI layout edits, the Sofia Sans fonts |

Run8 Studios did not make this mod and does not support it.

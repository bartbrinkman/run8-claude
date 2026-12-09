# Spec: a mod for Run8 Train Simulator V3

You are building a mod for **Run8 Train Simulator V3, version 3.6** (tested build 3.6.9585.24252) from this spec alone,
then testing and validating it. Your build is done when it behaves as this spec says, and when the checks in `validation.md` pass in the running game.

## Rules

- Use only this folder, a licensed Run8 3.6 install, public documentation, and tools you write or install yourself.
- Do not use any existing project, repository or code for Run8: no mod, port, hook, decompile notes or test scripts
  made by others or found on this machine. Do not search the disk for them.
- Find the game's internals yourself: decompile the game's executable with a public .NET decompiler (ILSpy, dnSpy or
  similar) and read its shader effect files. The game's code is obfuscated with standard renaming: classes and members
  get short meaningless names (`ABC`, `XY`). The code itself is intact and reads plainly. The renaming only gets in the
  way of mods when the game is updated: the names change with each build, so a mod has to find them again, which is
  fairly simple. This spec never gives those names. It names what stays the same across builds: file names, technique
  names, XAML element names, unobfuscated class names, key action names, enum value names, and the role and shape of
  each thing you must find. Find each one by that description.
- Decompile only Run8 Studios' own files: the game's executable and its own assemblies (`RunEight.UI.dll`,
  `DispatcherComms.dll`). Do not decompile, disassemble, patch or extract the third-party libraries installed with the
  game, whatever their license: FMOD (`Audio\fmod64.dll`, `Audio\fmodstudio64.dll`), Noesis (`Noesis*.dll`),
  SilverLining (`SilverLining*.dll`), PI Engineering's `PIEHid64Net.dll`, SharpDX, log4net, Xceed. Use them only through
  their public API, their public documentation and, for open-source ones (SharpDX, log4net), their published source.
  The mod does not use FMOD, SilverLining or `PIEHid64Net` at all, and it does not copy or redistribute any of these
  libraries: the build references them in place in the install.
- The build is for the user's own PC and their own licensed copy of the game. It is built from knowledge of the game's
  code, so do not package, publish or share it: not the DLLs, not `src/`, not decompiled code. Say this in `REPORT.md`.
- Write your own tests from the acceptance criteria. Validate in the running game, through the command port you build
  (`mods/01-command-api.md`).
- `screenshots/` is for the README's readers. Do not use it as a reference: no visual references are given on purpose. Each look is specified in numbers and rules. If the spec is unclear or
  seems to contradict the game, write the question down in your report, make the choice the spec points to most
  closely, and continue.

## What is given

| Group | Path | What |
|---|---|---|
| **Base** (always built) | `mods/00-platform.md` | The loader, the managed hook, threads, settings, the log, the menu, and the rules every part follows |
| | `mods/01-command-api.md` | The command port: the test interface, and an optional user feature |
| **Graphics** | `mods/02-supersampling.md` | Supersampling |
| | `mods/03-ground-occlusion.md` | Ground Texture Occlusion: ballast and road relief, the terrain's smooth blend and relief |
| | `mods/04-ballast-blend.md` | Switches: Ballast Blend |
| | `mods/05-points-guard-rails.md` | Switches: Points and Guard Rails |
| | `mods/06-heat-shimmer.md` | Heat Shimmer |
| **Interface** | `mods/07-ui-style.md` | Claude UI Style |
| | `mods/08-menus.md` | The Views menu and the items added to the game's own menus |
| **Controls** | `mods/09-tscx.md` | The TSC-X desk controller |

| Path | What |
|---|---|
| `validation.md` | How to test and validate, the test sites, and the definition of done |
| `data/` | Measured data you use as is (format in `data/README.md`): locomotive heat sources, tie outlines, fonts |

Use the data in `data/` as given. Do not measure it again.

## Choose what to build

Before you start, ask the user which parts to build. Offer the three groups, each on or off, and inside **Graphics**
each of its five parts on or off:

- **Graphics**: Supersampling; Ground Texture Occlusion; Switches: Ballast Blend; Switches: Points and Guard Rails;
  Heat Shimmer.
- **Interface**: Claude UI Style; the Views menu and the menu items (07 and 08 go together).
- **Controls**: the TSC-X desk controller.

Everything is on unless the user turns it off. The Base is always built. Then build, test and report only what was
chosen:

- The **Claude** menu holds only the chosen items, in the order of the menu table in 00. With neither a Graphics part nor the UI
  style chosen, there is no Claude menu.
- Leave out the settings, commands, shaders and data of the parts not chosen: `heat.txt` only with Heat Shimmer,
  `ties.txt` only with Ground Texture Occlusion, the fonts only with Interface.
- Switches: Ballast Blend draws through Ground Texture Occlusion's bed shader (04): choosing it includes Ground
  Texture Occlusion. Tell the user so when they choose Ballast Blend without it.
- The TSC-X without Interface: its window's XAML is served by the pass-through provider described in 09.
- `REPORT.md` names the parts chosen; the acceptance checks of the others are not run.

## What to deliver

Into `build/` in this folder:

1. `src/`: the sources. A native proxy DLL in C (`dxgi.dll`) and a .NET Framework 4 library in C# (`R8Hook.dll`).
2. `build.cmd`: builds both. MSVC x64 for the proxy; the .NET Framework's own `csc.exe`
   (`%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe`) for the library, which references the game's own
   `SharpDX*.dll` and `Noesis.GUI.dll` from the install (`RUN8_DIR`, else `C:\Run8Studios\Run8 Train Simulator V3`).
   The shader sources, `heat.txt`, `ties.txt` and the fonts are embedded in `R8Hook.dll` as resources:
   installing the mod is copying `dxgi.dll` and `R8Hook.dll` (and optionally `R8Hook.ini`) beside the game's exe.
3. `tests/`: your test harness and tests, driven through the command port.
4. `REPORT.md`: what you built, every acceptance check with PASS or FAIL and its evidence (log lines, command answers,
   measured numbers, screenshot file names), and every place where the spec was unclear and what you chose.

## Order of work

1. The platform: the loader, the hook's start, the log, the settings file, the game-thread call, the tick loop, the
   **Claude** menu (`00-platform.md`).
2. The command port, enough to test with (`01-command-api.md`, tier 1).
3. The chosen parts, in this order: Supersampling, Ground Texture Occlusion, Switches: Ballast Blend, Switches: Points
   and Guard Rails, Heat Shimmer, Claude UI Style, the menus, the TSC-X.
4. The rest of the command port (tier 2).
5. Validation in the running game (`validation.md`), the report.

Build and test each part before the next. A shader that fails to compile must not stop the game: the part logs the
error and leaves the game's own drawing in place.

## Working with the game

- The game is installed at `C:\Run8Studios\Run8 Train Simulator V3` unless the user says otherwise; if it is not there,
  ask for the path.
- Ask the user before you start Run8 the first time and before any test sends keyboard or mouse input to it.
- The game's process is `Run-8 Train Simulator V3.exe`. Close it before you replace `R8Hook.dll` (the running game
  holds the file). Check that no copy is left running when you finish.
- Do not change any of the game's own files. The mod works only in the game's memory. It writes only its own files
  (`R8Hook.ini`, `run8hook.log`) and the game's own screenshots.
- Read `run8hook.log` (beside the exe) after each run.

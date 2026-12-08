# Validation

## How to test

- Tests talk to the running game only through your command port (`control=1`). Write them as scripts (Node, Python or
  PowerShell) under `tests/`, one per part, each step logged as it runs with its own short time limit (a step that waits
  on the game waits for a condition, polled, never a blind long sleep).
- Start the game once per batch of tests; start a session with `start SouthernCA` (the region's Auto Save World);
  wait for `loading` to report `idle` before any check that needs the tiles.
- Cameras: place test cameras with `cam` at a height above the ground (read the ground's height first: put the camera
  high, read the terrain or track height under it, then set y = that + the offset you want). Never at fixed altitudes.
- Screenshots: `shot` returns the file. Compare images numerically (mean absolute difference over a region, edge
  contrast, pixel equality); name every file in your report.
- After each run, read `run8hook.log`: a test fails if the log has an error line from the part under test.
- Close the game at the end and check that no `Run-8 Train Simulator V3.exe` process is left.

## Test sites

| Site | Where | Used by |
|---|---|---|
| Switch 296, route BNSF_UP_FresnoModesto | SouthernCA | 04, 05 |
| Switch 314, route BNSF_UP_FresnoModesto | SouthernCA | 04, 05 |
| Switch 362, route BNSF_UP_FresnoModesto | SouthernCA | 04, 05 |
| Switch 2950, route BNSF_BakersfieldSub | SouthernCA | 04 (a 3.82° crossover's frog), 05 |
| Barstow yard | SouthernCA | 02, 03 performance (many tracks, switches, locomotives) |
| Any mainline in open terrain | any region | 03 (ballast relief, ground blend) |
| A running locomotive (take a train, `engines start`) | any | 06 |

Find a switch's stand position through the game's switch data (your `switch <route|id>` command, or a `cs` probe), then
place the camera relative to it.

## Order

1. Platform: the loader logs, `Start` returns 0, `ping` answers, the Claude menu appears with the chosen parts' items in
   order, a click writes the setting.
2. Each chosen part's acceptance list (A in 02, B in 03, C in 04, D in 05, E in 06, F in 07, G in 08, H in 09).
3. All chosen parts on together at Barstow yard: one minute of free flight along the yard; no error in the log; report the fps
   with all on and with all off.
4. Every part off, then on: the game's own image comes back when all are off (a shot with all off equals a shot of the
   game without the mod's DLLs, except for the UI style, which needs a restart).
5. The mod's DLLs removed: the game starts and runs as before; nothing of the mod is left in the game folder but
   `R8Hook.ini` and `run8hook.log`.

## Done

The build is done when every acceptance check passes or is explained in `REPORT.md` with evidence and a reason (for
example: no TSC-X attached, tested with simulated reports only), and the report lists every place where the spec was
unclear and what you chose there.

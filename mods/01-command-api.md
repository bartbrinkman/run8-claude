# 01 The command port

A local text interface into the running game. It is your test harness's way in, and an optional feature for users'
tools. Off unless `R8Hook.ini` has `control=1`.

## Transport

- TCP on `127.0.0.1` only, port `8795`, or the number in the environment variable `R8HOOK_PORT` when it is set and > 0
  (a second copy of Run8 on the same PC). Log `listening on <port>`, or `cannot listen: <message>`.
- One connection at a time; a connection may carry many commands. ASCII. One command per line (`\n`), one reply line
  per command, ended by `\n`.
- A reply starts with `ok` or `err`. An exception in a command becomes `err <ExceptionType>: <message>`.
- Every command and its reply is logged: `<command> -> <reply>`.
- Commands that touch the game's objects run on the game's thread (00, "The game's thread").

## Tier 1: build these before the mods (your tests need them)

| Command | Reply and effect |
|---|---|
| `ping` | `ok R8Hook 1` |
| `loading` | `ok idle\|busy threads <n> near <n> distant <n> paused <bool> placing <n>`: the game's tile loader. `threads` the loader threads running, `near` / `distant` the tiles queued in its two queues, `paused` its pause flag, `placing` the trains still queued to be placed (reported only). `idle` when threads, near and distant are 0 and paused is false. |
| `where` | `ok <tile x> <tile z> <x> <y> <z> <pitch> <yaw> <fov>`: the camera now; angles in degrees, pitch up positive, yaw 0 looks north (-z), yaw 90 looks west; fov the vertical field of view. Numbers round-trip formatted (`R`, invariant culture). |
| `cam <tx> <tz> <x> <y> <z> <pitch> <yaw>` | `ok`: the free camera put there: riding nothing, not orbiting, flying (not on foot: on foot the game sets y to ground + 1.803 m each frame), its flight speed zeroed, tile and position and pitch / yaw (roll 0) set, the region's known-tile lists re-centered on the new tile with radius 62 (the game's own call when the camera leaves its lists), and the game's flag set that rebuilds the near tiles on the next frame. |
| `fov <deg>` | `ok`: the camera's vertical field of view (the game's range 9 to 100). |
| `shot [keep]` | `ok <full path of the png>`: the game's own screenshot: any open in-game menu closed first (unless `keep`), 300 ms, then the game's "save a screenshot at the end of the next frame" flag set; wait up to 10 s for a new `*.png` in the game's `ScreenShots` folder (`err no screenshot within 10 s`). |
| `start <region> [scenario]` | `ok loading <region> <scenario or Auto Save World>`: a single-player session, as the game's own auto-start does, without hosting a server. Only when no session is open (`err a session is open`). The scenario is `Content\V3Routes\Regions\<region>\Trains\<scenario>.info`, else `AutoSaves\Auto Save World.info`, read with the game's `RunEight.ScnInfo.ReadFromFile`. |
| `time <yyyy-mm-ddThh:mm:ss>` | `ok <the clock now, s format>`: the game's clock, as its options menu sets it (the region's time zone; past or present only: `err the game allows only past and present (UTC<offset>)`). |
| `trains` | `ok \| <id> <type> takeable <bool> cars <n> <lead unit> mph <v> \| ...` |
| `take <id>` | `ok`: that train made the player's, as a click on it does. |
| `engines [start\|run\|stop]` | the player's locomotives' engine state, or started / set running / stopped through their cab controls. |
| `drive [<rev -1/0/1> <notch 0-8> <train brake 0-1> <indep 0-1>]` | the player's controlling unit's levers set; reply `ok rev .. notch .. train .. indy .. mph .. MR .. ER .. BP .. BC .. handbrakes ..` |
| `handbrakes on\|off` | `ok`: every hand brake of the player's train. |
| `switches [n]` | `ok \| <route>\|<id> thrown <bool> armed <bool> m <meters> \| ...`: the n (default 5) switches nearest the camera. |
| `switch <route\|id>` / `throw <route\|id>` | one switch's state / armed and thrown as a click does. |
| `beds [on\|off]`, `blades [on\|off]`, `relief [on\|off]`, `heat [on\|off]`, `ss [off\|2\|3\|4]`, `tscx` | each part's state and counters (see its spec), or the part switched exactly as its menu item does (setting written, the item's check mark updated). |
| `get <path>` / `set <path> <value>` | read / write any field or property (paths below); `set` writes back up through every struct on the way. |
| `call <type> <method>[:<return type>] [args]` | `ok <result>`: a static method; the overload whose parameters the arguments parse as. |
| `statics <type>` | `ok \| <field> <type> <value or count> \| ...`: a type's static fields, read only. |
| `cs <file.cs>` | compile the C# file inside the game (referencing every loaded assembly) and call its `R8Snippet.Run()` (returns string) on the game's thread: `ok <result>`. Probes without rebuilding the hook or restarting the game. |

### Paths

- `<Type>:<chain>`: a type's static member and the members after it, dot separated.
- `mine.<chain>`: the player's train. `train<id>.<chain>`: a train by its id. `new.<chain>`: the first train that
  appears after a `watch` started.
- `[i]` after a member picks an item (a dictionary by its values). `Name()` at the end calls a parameterless method.
- Members are fields first (the declaring type and its bases), then properties.
- Values print as: `null`; doubles and floats rounded to 4 places; collections as `count <n>`; anything else `ToString()`.
- Parsed values: string, bool (`1`/`true`), enum by name, int, long, float, double, TimeSpan, `x,y[,z[,w]]` for
  Vector2/3/4, `mine` / `train<id>` for a train argument.

## Tier 2: build these after the mods

| Command | Reply and effect |
|---|---|
| `cab` | the engineer's view from the seat of the player's controlling unit. |
| `look <pitch> <yaw>` | turns the view; in a seat, relative to the unit. |
| `headout fwd\|rev` | the head out of the cab window, looking ahead or back. |
| `spawn <save>` / `spawnai <save>` | a train save from the region's `Trains` folder placed, as the Load/Save menu's Spawn / Spawn As AI. |
| `consist`, `cars [<train id>]` | the player's units in order; each unit's tons, load, brake pipe, brake cylinder, hand brake. |
| `uncouple <unit> <coupler 0\|1>`, `cocks <unit> <coupler> closed\|open` | a coupler's lever pulled; both angle cocks of a joint. |
| `tmuplace`, `tmuat <tx> <tz> <x> <y> <z>` | the Train Maker-Upper: a copy of the player's train readied, then placed on the track at a place. |
| `ds [<route name or id>]` | the dispatcher screens listed, or one opened. |
| `mow <type>\|delete` | the MOW menu: an object (e.g. `YellowFlag`) placed at the camera, or the nearest removed. |
| `wx P\|L\|V\|G\|O` | the weather mode: Auto, Sunny, Cloudy, Precipitation, Stormy. |
| `stations` | `ok day <d> \| <i> <name> m <meters> <key>=<value> ... stormnow <bool> \| ...`: the weather stations nearest first with today's values (keys: low high dew congmax congmin medmax medmin precip snow upper uppertype storm tsstart tsend tsxz g). |
| `today <i\|near\|all> key=value ...` | today's values of one station, the nearest, or all, written; the weather mode set to Auto. |
| `hold <path> <value>` / `unhold [<path>]` / `holds` | a value set again every 5 ms on the game's thread (for values the game computes each frame) / released / listed. |
| `watch <seconds> <path> ...` / `watchlog` | paths read every 5 ms, a line on each change: `ok watching`; then `ok <n> \| <t> <path> <value> \| ...`. |
| `fields <type> <static field>` | the instance fields of a static object (pointers as hex), read only. |
| `peek <module> <0xRVA> <n>` | n doubles at an address in a loaded module, read only. |

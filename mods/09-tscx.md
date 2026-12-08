# 09 The TSC-X as the game's RailDriver

The TSC-X is a desk controller (USB HID, vendor `0x5739`, product `0x0004`) with levers and buttons. Run8 supports the
PI Engineering RailDriver (product 210) through the `PIEHid64Net` library. The mod makes a RailDriver device of its own,
fed from the TSC-X, and sends the TSC-X's buttons as the game's own cab control device messages.

## Menu

In the game's **Controls** menu (the menu bar's item whose Header, trimmed, is `Controls`), a submenu `TSC-X` with:
- `Use TSC-X`: checkable, `StaysOpenOnClick`, checked when the setting `tscx=1`; off by default. Click: write the setting;
  off: stop standing in (below).
- `Configure...`: not checkable, closes the menu, opens the TSC-X window.

## Reading the TSC-X

A background thread, started on first need (Use TSC-X on, or the window opened), loops forever: find, open, read; on any
failure or unplug, wait 3 s and try again. Its state text: `not started`, `no TSC-X connected`, `the TSC-X could not be
opened (<win32 error>)`, `TSC-X: <n> levers`, `the TSC-X was unplugged`, `error: <message>`.

- Find: enumerate HID device interfaces (SetupAPI, the HID class GUID, present devices); the path contains
  `vid_5739&pid_0004` (case-insensitive) and its top collection is Generic Desktop (usage page 1) joystick or game pad
  (usage 4 or 5).
- Its **axes** from the HID report descriptor (`HidD_GetPreparsedData`, `HidP_GetCaps`, `HidP_GetValueCaps` for input):
  every value usage that is a control: Generic Desktop 0x30 to 0x48, or any usage of the Simulation (2) or Game (5)
  pages; ranges expanded. Names: 0x30 `X`, 0x31 `Y`, 0x32 `Z`, 0x33 `Rx`, 0x34 `Ry`, 0x35 `Rz`, 0x36 `Slider`, 0x37 `Dial`,
  0x38 `Wheel`, others `0x<page>:<usage>`. Log `TSC-X found: <n> levers (<names>), report <n> bytes`.
- Read input reports (blocking reads of the input report length). For each axis whose report ID matches byte 0:
  `HidP_GetUsageValue`; sign-extend when its logical minimum is negative; value 0..255 =
  `clamp(round((v - min) × 255 / (max - min)), 0, 255)` (0 when max <= min). Buttons: `HidP_GetUsages` on the Button page
  (9): the set pressed (1-based usages). Then handle the input (below).

## Standing in as the RailDriver

Each tick on the game's thread, with Use TSC-X on and axes known:

- The game's RailDriver reader object (a static of its input manager) holds the PIEDevice it polls each frame. If it
  holds a device that is not yours: a real RailDriver; leave the game alone.
- When the reader object is new (the game makes a new one when its own "Use RailDriver" option runs): create your
  PIEDevice once with its public constructor, arguments `("R8Hook TSC-X", 0x5F3, 210, 1, 4, 12, 15, 0, "R8Hook",
  "TSC-X as RailDriver")` (read the constructor: 15 is the input report length: report ID + 14 bytes); replace its
  `readRing` with a new `RngBuf2n.RngBuf2(128, 15)`; set `connected = true`. `PIEDevice.ReadData` then returns the ring's
  next report. Put it in the reader's device field, set the reader's `okForUse` true, and the game's options flag
  "Use RailDriver" true. Log `TSC-X stands in as the RailDriver`.
- Refresh the state the reader thread uses: each lever's axis and invert; the game's RailDriver **calibration** (a static
  object with byte values: throttle idle and full, dynamic brake start and full, reverser forward and reverse, train
  brake release and emergency, independent release and full, front headlight two points, rear headlight two points, bail);
  each button's functions; whether the window is open; the cab control device (below).
- Send a report.

**Off** (Use TSC-X unchecked): take your device out of the reader (null) and set `okForUse` false; if your own cab
control device is in the game's slot, take it out and call its `Shutdown()`.

## Levers

| Lever | Setting key | Default |
|---|---|---|
| Reverser | `tscx.reverser` | none |
| Throttle | `tscx.throttle` | axis named `X`, inverted |
| Dynamic brake | `tscx.dynamic` | none |
| Train brake | `tscx.train` | axis named `Y`, inverted |
| Independent brake | `tscx.indep` | axis named `Z`, inverted |

A setting `n` is axis index n, `n!` the same inverted, `none` no axis. With no setting the default applies (the TSC-X's
levers rest at their low end, the game's release and idle are high: hence inverted). Inverted value = 255 - value.

## The report (bytes 1 to 7 of 15; byte 0 the report ID 0)

With c the calibration and each lever's value v (0..255, -1 when it has no axis):
- byte 1 reverser: lever `reverse + (forward - reverse) × v / 255`; without a lever, from the reverser buttons' position
  (-1, 0, 1): reverse, the midpoint, forward.
- byte 3 train brake: `release + (emergency - release) × v / 255`, release without a lever.
- byte 4 independent: `release + (full - release) × v / 255`, release without a lever.
- byte 2 throttle and dynamic brake share the RailDriver's one lever: t = throttle / 255, d = dynamic / 255: if t > 0.05:
  `idle + (full - idle) × t`; else if d > 0.05: `dynStart + (dynFull - dynStart) × d`; else idle.
- byte 5 bail: the calibration's bail value while the bail button is held, else 0.
- byte 6 / 7 front / rear headlight: `point1 + (point2 - point1) × position / 2` for the switch's position 0..2.
- Bytes rounded and clamped to 0..255. Before putting the report, clear the ring if not empty (the game reads the latest).
- Sent at every input change (at most every 15 ms) and every tick. Not sent while the TSC-X window is open (the game
  keeps the levers where they were).

## Functions (buttons)

Each function has a button (`tscx.fn.<message>=<n>` or `none`); defaults: Alerter 1, Horn 2, Bell 3. Kind: **push** (sent
1 on press, 0 on release), **switch of k positions** (stepped on each press: k = 1 flips 0/1; k > 1 cycles 0..k-1).

| Group / Function | Message | Kind |
|---|---|---|
| **Cab** | | |
| Reverser forward / back | `rd:revf` / `rd:revb` | push: steps the reverser position up / down within -1..1 |
| Alerter, Horn, Bell, Sander | `Alerter`, `Horn`, `Bell`, `Sand` | push |
| Independent bail | `rd:bail` | push (byte 5) |
| Distance counter | `DistanceCounter` | 3 |
| Parking brake set / release | `ParkingBrakeSet` / `ParkingBrakeRelease` | push |
| **Lights and wipers** | | |
| Front / Rear headlight | `rd:front` / `rd:rear` | 3 (bytes 6 / 7) |
| MU headlight switch | `Headlight_MU` | 5 |
| Class lights, Wipers | `ClassLightSwitch`, `WiperSwitch` | 4 |
| Cab light, Step light, Gauge light | `LightSwitch_Cab`, `LightSwitch_Step`, `LightSwitch_Gauge` | 1 |
| **Engine and electrical** | | |
| Engine start / stop | `EngineStart` / `EngineStop` | push |
| Isolation switch | `IsolationSwitch` | 3 |
| HEP switch | `HepSwitch` | 1 |
| Breaker: control, dynamic brake, engine run, generator field | `CB_Control`, `CB_DynamicBrake`, `CB_EngineRun`, `CB_GenField` | 1 |
| **DPU** | | |
| DPU throttle up / down, dynamic brake setup, fence up / down | `DPUThrottleIncrease`, `DPUThrottleDecrease`, `DPUDynamicBrakeSetup`, `DPUFenceIncrease`, `DPUFenceDecrease` | push |
| **Radio** | | |
| Radio volume up / down, mute, channel mode, DTMF mode | `RadioVolumeIncrease`, `RadioVolumeDecrease`, `RadioMute`, `Radio_Chan`, `Radio_DTMF` | push |
| DTMF 1..9, 0, *, # | `DTMF_1`..`DTMF_9`, `DTMF_0`, `DTMF_Star`, `DTMF_Pound` | push |
| **Other** | | |
| EOT emergency stop | `EOTEmgStop` | push |
| Slow speed | `SlowSpeedSwitch` | 1 |
| Slow speed up / down | `SlowSpeedIncrement` / `SlowSpeedDecrement` | push |

On each change of the pressed set (and only while standing in and the window is closed), for each button that went down
or up, for each of its functions: the `rd:` ones change the report; the others are sent as the game's cab control device
message: a UDP datagram to `127.0.0.1:<port>` of 5 bytes `0xE0, type >> 8, type & 0xFF, value, XOR of the first four`,
where type is the value of that name in the game's enum `RunEight.UDP_IO_MessageType`.

**The cab control device**: the game's `RunEight.CabControlDevice_UDP`, held in a static slot of the game's cab input
class and polled each frame. If the slot holds a device that is usable (`OkForUse`): the player's own: send to its port
(the game's options' UDP port) - or to 18890 if it is yours. Otherwise create your own `CabControlDevice_UDP(<the game's
logger>, 18890)` once, put it in the slot, and send to 18890. Log `TSC-X: the game's cab control device on port 18890`.

## The TSC-X window

`Controls > TSC-X > Configure...`: a window of the game's own kind (its generic Noesis dialog class, constructed as the
game constructs its other dialogs, here with size 640 × 540, XAML `R8TscxMenu.xaml`, and the game's `RunEight.PauseMenu`
as its root class, whose code does nothing, so you wire every control). The XAML is served by your XAML provider (07); with
the UI style off, install a provider that passes the game's files through unchanged and serves only this one. Shown and
hidden through the game's own "toggle this menu" method.

Layout (a 640 × 540 Canvas in a `Viewbox Stretch="Fill"`, background `{StaticResource CanvasBgBrush}`, text `#FFE9E6DF`):

- Title Label `MenuLabel` `TSC-X`, FontSize 22, centred over the width.
- Status text (the reader's state) at (20, 44), 600 wide, size 14.
- CheckBox `Use TSC-X` at (20, 70), size 14: mirrors and sets the setting.
- Tabs `Levers` at (20, 100) 90 × 28 and `Functions` at (114, 100) 100 × 28, size 15, plain buttons; a 1 px line
  `#FF3A3D42` at y 129 across 600; the open tab's text `#FFE9E6DF` with a 3 px underline at y 127 of its width; the
  other's text `#FF9C9A94`, no underline.
- **Levers** page (at y 148): per lever i (row y = 36 i): its name at (20, y + 5) 190 wide; a ComboBox at (215, y) 170 × 28
  with `None` then the axes' names; a CheckBox `Invert` at (398, y + 5); a ProgressBar 0..255 at (480, y + 8) 140 × 12
  showing the lever's value live (inverted when inverted). Under the five rows, size 13, `#FF9C9A94`: `The levers follow the
  game's RailDriver calibration: Controls > RailDriver > Calibrate.`
- **Functions** page (a ScrollViewer at (20, 140) 600 × 312): per group, its name size 17 bold (margin top 4 for the
  first, 22 after) over a 1 px rule; per function a row (left margin 14): its name 290 wide, size 15, then a ComboBox
  170 × 28: `None`, `Button 1` .. `Button 32`.
- `Buttons pressed: <list or none>` at (20, 462), size 14.
- `Close` button at (536, 494), 84 × 30.

Each tick while it is shown: refresh status, the check box, the pressed list, each lever's choice, invert and bar, each
function's button. The axes' lists are rebuilt when the axis count changes. Changing a choice writes the setting at once
(`none` for None; `n!` when inverted); setting the controls from code does not write.

## Acceptance

Without a TSC-X at hand, test with the device simulated: feed reports into your reader's handler from a test.

- H1. The Controls menu has `TSC-X ▸ Use TSC-X, Configure...`; `Use TSC-X` off by default.
- H2. With a TSC-X (real or simulated) and Use TSC-X on: the game's RailDriver reader holds your device; the throttle
  lever at its low end (inverted default) gives idle; at its high end the game's throttle reaches notch 8 under the game's
  calibration; the train brake lever moves the game's train brake from release to emergency.
- H3. Horn on button 2: held, the game's horn sounds (the game's horn state on); released, off.
- H4. A real RailDriver present: the mod leaves it alone.
- H5. The window: both tabs switch pages; changing a lever's input writes `tscx.<lever>=...`; the bars move with the
  levers; while open, the levers do nothing in the game.
- H6. Use TSC-X off: the game's keyboard control back, your cab control device shut down.

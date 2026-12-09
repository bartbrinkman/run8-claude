# 09 The TSC-X desk controller

The TSC-X is a desk controller (USB HID, vendor `0x5739`, product `0x0004`) with levers and buttons. The mod reads it and
sends its levers and buttons to the game's own cab control interface: the UDP messages the game takes from home-built
cab controls. The mod does not touch the game's RailDriver support or the `PIEHid64Net` library: a real RailDriver keeps
working beside it.

## Menu

In the game's **Controls** menu (the menu bar's item whose Header, trimmed, is `Controls`), a submenu `TSC-X` with:
- `Use TSC-X`: checkable, `StaysOpenOnClick`, checked when the setting `tscx=1`; off by default. Click: write the setting;
  off: stop sending (below).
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

## Sending to the game

**The cab control device**: the game's `RunEight.CabControlDevice_UDP`, held in a static slot of the game's cab input
class and polled each frame. Each tick on the game's thread, with Use TSC-X on: if the slot holds a device that is usable
(`OkForUse`): the player's own: send to its port (the game's options' UDP port) - or to 18890 if it is yours. Otherwise
create your own `CabControlDevice_UDP(<the game's logger>, 18890)` once, put it in the slot, and send to 18890. Log
`TSC-X: the game's cab control device on port 18890`.

**A message**: a UDP datagram to `127.0.0.1:<port>` of 5 bytes `0xE0, type >> 8, type & 0xFF, value, XOR of the first
four`, where type is the value of that name in the game's enum `RunEight.UDP_IO_MessageType`. Messages are sent from
the reader thread as the input changes; the game reads them on its next frame.

Send only while Use TSC-X is on, the axes are known and the TSC-X window is closed (the game keeps the levers where they
were). When sending starts (Use TSC-X turned on, the TSC-X found again, the window closed), send every lever once.

**Off** (Use TSC-X unchecked): send nothing more; if your own cab control device is in the game's slot, take it out and
call its `Shutdown()`.

## Levers

| Lever | Setting key | Default |
|---|---|---|
| Reverser | `tscx.reverser` | none |
| Throttle | `tscx.throttle` | axis named `X`, inverted |
| Dynamic brake | `tscx.dynamic` | none |
| Train brake | `tscx.train` | axis named `Y`, inverted |
| Independent brake | `tscx.indep` | axis named `Z`, inverted |

A setting `n` is axis index n, `n!` the same inverted, `none` no axis. With no setting the default applies (the TSC-X's
levers read highest at their low, resting end, and the messages take 0 as idle and release: hence inverted). Inverted
value = 255 - value.

## The lever messages

With each lever's value v (0..255; a lever without an axis sends nothing):

| Lever | Message | Value |
|---|---|---|
| Reverser | `ReverserLever` | 0 reverse when v < 85, 255 forward when v > 170, else 127 neutral |
| Throttle | `ThrottleLever` | the notch `min(8, v × 9 / 256)` (integer division): 0 idle to 8 |
| Dynamic brake | `DynBrakeLever` | v (0 off, 255 full) |
| Train brake | `TrainBrakeLever` | v (0 release, 255 emergency) |
| Independent brake | `IndyBrakeLever` | v (0 release, 255 full) |

Send a lever's message when its value changes, at most every 15 ms per lever (the last value is sent when the 15 ms
pass).

## Functions (buttons)

Each function has a button (`tscx.fn.<message>=<n>` or `none`); defaults: Alerter 1, Horn 2, Bell 3. Kind: **push** (sent
1 on press, 0 on release), **switch of k positions** (stepped on each press: k = 1 flips 0/1; k > 1 cycles 0..k-1).

| Group / Function | Message | Kind |
|---|---|---|
| **Cab** | | |
| Reverser forward / back | `tscx:revf` / `tscx:revb` | push: steps the reverser position up / down within -1..1 and sends `ReverserLever` (0, 127, 255); only when the reverser has no lever |
| Alerter, Horn, Bell, Sander | `Alerter`, `Horn`, `Bell`, `Sand` | push |
| Independent bail | `IndyBail` | push |
| Distance counter | `DistanceCounter` | 3 |
| Parking brake set / release | `ParkingBrakeSet` / `ParkingBrakeRelease` | push |
| **Lights and wipers** | | |
| Front / Rear headlight | `Headlight_Front` / `Headlight_Rear` | 3 |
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

On each change of the pressed set (and only while sending, above), for each button that went down or up, for each of its
functions: the `tscx:` ones as their row says; the others are sent as a message of that name with the value of its kind.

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
  showing the lever's value live (inverted when inverted). Under the five rows, size 13, `#FF9C9A94`: `Throttle: 9 equal bands,
  idle to notch 8. Reverser: low third reverse, middle neutral, high third forward.`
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
- H2. With a TSC-X (real or simulated) and Use TSC-X on: the throttle lever at its low end (inverted default) gives
  idle; at its high end the game's throttle reaches notch 8; the train brake lever moves the game's train brake from
  release to emergency; the reverser lever, when given an axis, sets reverse, neutral and forward.
- H3. Horn on button 2: held, the game's horn sounds (the game's horn state on); released, off.
- H4. The mod leaves the game's RailDriver alone: with Use TSC-X on, the game's RailDriver reader and its "Use RailDriver"
  option are as the game set them.
- H5. The window: both tabs switch pages; changing a lever's input writes `tscx.<lever>=...`; the bars move with the
  levers; while open, the levers do nothing in the game.
- H6. Use TSC-X off: no more messages; your cab control device shut down; the keyboard controls the train as before.

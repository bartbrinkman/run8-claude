# 08 The Views menu and items in the game's menus

Part of the mod whatever the style setting. Inserted once per session's menus (whenever the options menu's
`UserControl` instance changes), into the menu bar (the element named `Menu` in `OverheadOptionsMenu.xaml`).

## How an item acts

An item does what its key does. The game's key bindings are a static list of binding objects, each with the key
action's name (a string such as `EngineerView`), its keys (a list of key enum values) and a "pressed" flag that the
game's key handler consumes. An item tagged `a:<action>`:

1. If the action is one of those handled **directly** below, do it now (a pressed key action waits while a menu holds
   the game's input, so through the flag the items would change nothing until the mouse left the menu bar). Then refresh
   the check marks.
2. Else set the binding's "pressed" flag: the game's handler runs as for the key, with its own rules. If there is no such
   binding: log `menus: no key action <action>`.

**Shortcuts**: each time a menu opens (`SubmenuOpened`), each item's `InputGestureText` = its binding's keys now, joined
by spaces, written as the game's menus write them: `LeftControl` → `Left-Ctrl`, `RightControl` → `Right-Ctrl`,
`LeftShift` → `Left-Shift`, ..., `LeftAlt` → `Left-Alt`; `D0`..`D9` → `0`..`9`; `Down` → `Dn`; others as named.

## The Views menu

A top-level item with Header `Views   ` (three trailing spaces, as the game pads its own), inserted right after the
`Train` menu. Contents (`—` a `Noesis.Separator`; `▸` a submenu):

| Item | Action |
|---|---|
| Engineer | `EngineerView` |
| Head Out, Forward | `EngineerViewHeadOutFwd` |
| Head Out, Rear | `EngineerViewHeadOutRev` |
| End of Train | `EOTView` |
| — | |
| Tracking | `CameraTracking` |
| Ground | `CameraGround` |
| Free Fly | `CameraFreeFly` |
| Dispatcher's Screen | `DSScreen` |
| — | |
| Railcar Tags ▸ | Off `CarTags=0`, Unit Number `CarTags=1`, Destination `CarTags=2`, Train Stats `CarTags=3` |
| Industry Tags | `ToggleIndustryTags` |
| Milepost Tags | `ToggleMpTags` |
| Avatar Tags | `ToggleAvatarTags` |
| In-Game Text ▸ | Off `ShowHUDOff`, Sim Info `ShowHUDSim`, Driving Data `ShowHUDEngine`, Train Stats `ShowHUDTrain`, Couplers and Brakes `ShowHUDCouplerBrakes`, Track Info `ShowHUDTrack` |
| — | |
| View 1 .. View 5 | `LoadView1` .. `LoadView5` |
| Save This View As ▸ | View 1 .. View 5: `SaveView1` .. `SaveView5` |

**Check marks**, refreshed whenever a menu opens and after each click (items made checkable):
- Railcar Tags' items: checked when the game's car-tag mode (an enum: Off, Unit Number, Destination, Train Stats = 0..3) is theirs.
- Industry Tags, Milepost Tags: the game's static flags for them. Avatar Tags: the options object's flag.
- In-Game Text's items: checked when the game's in-game text page (the enum with values `Off`, `SimInfo`, `DrivingData`,
  `TrainStats`, `CouplerBrakes`, `TrackInfo`) is theirs.

**Handled directly** (as the game's key handlers do them; find each handler in the game's key handling code):

| Action | Effect |
|---|---|
| `CarTags=n` | car-tag mode = n; message `Railcar Tags: Off\|Unit Number\|Destination\|Train Stats` |
| `ToggleAvatarTags`, `ToggleMpTags`, `ToggleIndustryTags` | flip the flag; message `Avatar Tags On.` / `Off.`, `Milepost Tags On.` / `Off.`, `Industry Tags On.` / `Off.` |
| `ShowHUD*` | the page shown; the same page again turns it `Off` |
| `LoadViewN` / `SaveViewN` | the game's saved-view load / save method with N |
| `CameraGround`, `CameraFreeFly` | the camera's own methods for these modes |
| `DSScreen` | the game's method that opens the dispatcher's screen |
| `EngineerView` | unless the game refuses views now (a busy flag on the game object): the game's "go to the engineer's seat" call with no unit given, as its key handler makes it |
| `EngineerViewHeadOutFwd` / `Rev` | only when riding a unit with an attach point: the head-out methods, forward or rear, as the key handler |
| `CameraTracking` | as the key handler: track the unit ridden or last tracked if it is closer than 500 m (from the ground mode: start 65 m ahead and 5 m to a random side), message `Camera Tracking Mode: <mode>`; else back to free |
| `EOTView` | unless busy: to the far open coupler of the player's train (the open end farthest from the camera): 2 m out and 2 m to the side of it, looking back along the train; on failure the game's message `Dog-Gonnit: Couldn't move to EndOfTrain View` |

Messages go through the game's message window method with the game's message color for these lines.

## Items in the game's menus

| Menu | After | New item | Action |
|---|---|---|---|
| Sim-Options | Switch List | Industries | `IndustryList` |
| Sim-Options | Industries | AI Trains | `AITrainsMenu` |
| Train | Crew Avatars | MOW | `MOWWindow` |

If the item to follow is missing, append at the end and log it. Each of these menus gets the `SubmenuOpened` handler
(shortcuts). In **About**, the item `View Change-Log` is renamed `View Change-Log (opens in new window)`.

Log `Views in the menu bar; Industries, AI Trains in Sim-Options; MOW in Train`.

## Acceptance

- G1. The menu bar reads `Sim-Options, Audio, Graphics, Train, Views, Weather, Controls, Dispatcher, About` (the game's
  own bar plus Views after Train).
- G2. Each Views item does what its key does (engineer's seat: the camera rides the controlling unit; Free Fly: free;
  Railcar Tags > Destination: the tags show destinations and the item is checked).
- G3. The shortcut column shows the current bindings; change a binding in the game's Keyboard window, reopen the menu:
  it shows the new keys.
- G4. Sim-Options has Industries and AI Trains after Switch List; Train has MOW after Crew Avatars; each opens its window.

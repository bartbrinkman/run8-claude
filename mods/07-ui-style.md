# 07 Claude UI Style

**Graphics > Claude > Claude UI Style.** Setting `uistyle`, on by default. It takes effect **at the next start
of Run8**: the game builds its menus once. A click writes the setting, logs `UI style on|off (from the next start)` and
shows the line `Claude UI Style on|off - from the next start of Run8` in the game's message window (the method the game
itself uses to show its "Shadows Enabled" line, with its default color).

The look: dark, flat, square, one hover, amber only for "chosen", Sofia Sans type, quieter sizes. Nothing on disk is
changed: every XAML file is restyled as text as the game loads it.

## Tokens

| Token | ARGB | Use |
|---|---|---|
| ink | `#FFE9E6DF` | text |
| white | `#FFFFFFFF` | hovered text |
| ink-dim | `#FF9C9A94` | secondary text, arrows, shortcuts, field names |
| ink-faint | `#FF66655F` | disabled text |
| ground | `#FF161718` | windows, menus |
| well | `#FF121314` | fields, tracks |
| raised | `#FF1D1E20` | list hover, disabled fill |
| hover | `#FF25262A` | control hover |
| pressed | `#FF2A2B2E` | pressed |
| line | `#FF4A4C50` | a control's border |
| rule | `#FF3A3C40` | section and title rules, frames |
| rule-soft | `#FF2A2C2F` | list frames, disabled lines |
| hover-line | `#FF77797D` | |
| amber | `#FFE9A23B` | chosen: checks, the open tab's underline, chosen list row tint `#26E9A23B` |
| remove-red | `#FFFF6B5E` | removing actions, "off" |
| running-green | `#FF7FD37F` | "on" |

## When

- On the game's thread, each tick while not yet done: wait until the game has loaded its theme (the menu manager's static
  "theme loaded" flag) and check its "menus built" flag. If the menus are already built when the theme is first seen: log
  `UI style: the menus were built before the hook (no restyle this run)` and do nothing more. Otherwise, before the menus
  are built:
  1. Set the brushes the game's code gives its text (static brush fields of the menu manager): the text brush and the
     chosen-tab brush (both DeepSkyBlue in the game) to ink; the unchosen-tab brush (DimGray) and the labels' brush
     (RoyalBlue) to ink-dim; the on / off toggles' field brushes (LimeGreen and Red at alpha 50 in the game) to
     `#1F7FD37F` (on) and `#1FFF6B5E` (off).
  2. If the dll holds the fonts: `Noesis.GUI.SetFontProvider(your provider)`.
  3. `Noesis.GUI.SetXamlProvider(your provider)` wrapping a new instance of the game's own `RunEight.JWG_XamlProvider`.
  4. `Noesis.GUI.LoadApplicationResources("Run8NoesisTheme.xaml")` again (through your provider).
  5. Log `UI style: on`.
- Never keep a Noesis object in a static field initializer of the hook (made before Noesis starts, one left the theme's
  brushes unresolved).
- Once the menus are built (the flag): the locomotive panel's fuel bar brush (a brush field of the
  `LocoRVOptionsMenu` window's child control) to `#809C9A94`; the message window (below).

## The XAML provider

`LoadXaml(filename)`: for the mod's own `R8TscxMenu.xaml` (09) return its XAML, restyled when the style is on. Otherwise
get the game's stream; if null return null; read it (UTF-8), restyle it, return it as UTF-8 without BOM. If the restyle
throws, log `UI style: <file>: <message>` and return the game's own. If the restyled text is not well-formed XML, log
`UI style: <file> kept as the game's - the restyle is not well-formed: <message>` and return the game's text (a window
that fails to load stops the game while it builds its menus).

**Kept as the game's** (the cab screens and the dispatcher's panel): `ConductorDigitalMPH.xaml`, `GE_StarTrekPanel.xaml`,
`DigitalSpeedo.xaml`, `GE_MFD.xaml`, `SD70ACE_MFD.xaml`, `QuantamCounter.xaml`, `SpectraRadio.xaml`,
`AstraSpectraRadio.xaml`, `TrainLinkII.xaml`, `RitronRadio.xaml`, `GE_ATCCTS.xaml`, `PTCDisplay.xaml`,
`DispatchScreen.xaml`, `DSTrainDataDisplay.xaml`. In these only, replace each `{StaticResource <key>}` of a recolored
theme brush with the game's own color for it (read from the theme when it was restyled), so they look as before.

## The font provider

Fonts in the dll (from `data/fonts`): `SofiaSans-Regular`, `-SemiBold`, `-Bold`, `-ExtraBold`,
`SofiaSansCondensed-Bold`, `-ExtraBold` (`.ttf`). For every folder Noesis asks about, register them, and the Windows fonts
the game's XAML names when present in the Windows font folder: `arial.ttf arialbd.ttf ariali.ttf arialbi.ttf tahoma.ttf
tahomabd.ttf calibri.ttf calibrib.ttf calibrii.ttf calibriz.ttf micross.ttf`. Fonts are named with a folder in the XAML
(`Fonts/#Sofia Sans`, `Fonts/#Sofia Sans Condensed`): Noesis asks a font provider only for folder-qualified names.

## The restyle, in this order

Let `name` be the file name.

1. **Layout moves** (by element `Name`: set `Canvas.Top` (added if missing) and / or `Height`):

   | File | Element: top, height |
   |---|---|
   | `AITrainMenu.xaml` | `MainTabControl`: 40, 700; `AITrainsListView`: -, 638 |
   | `IndustryList.xaml` | `MainTabControl`: 40, 660; `IndustryCarsListView`: -, 563; `AllIndustryConfigData`: -, 399; `IndustryConfigDataListView`: 414, 201; `ExportDataButton`: 41, - |
   | `AISpawnPointsControl.xaml` | `SpawnPointsListView`: -, 599 |
   | `AITrainTypesControl.xaml` | `TrainTypesListView`: -, 599 |
   | `AIGeneratedOptionsControl.xaml` | `TrainSymbolsListView`: -, 599; `OwnershipGroupBox`: -, 599 |
   | `AISavedTrainsControl.xaml` | `SavedTrainsListView`: -, 599 |
   | `AIManifestCarSelectionUI.xaml`, `AINonManifestCarSelectionUI.xaml`, `AILocalFreightSelectionUI.xaml` | `BackgroundBorder`: -, 658; `CarSelectionListView`: -, 566; `CloseButton`: 612, - |
   | `AISavedTrainSelectionUI.xaml` | `BackgroundBorder`: -, 658; `ScenarioListView`: -, 608; `CloseButton`: 610, -; `UseSelectedButton`: 610, - |

   Raw replacements: in `AISavedTrainSelectionUI.xaml` `Width="553" Height="614" Canvas.Top="31"` → `Width="553"
   Height="574" Canvas.Top="31"`; in `TMUMenu.xaml` `Foreground="Orange"` → `Foreground="#FFE9E6DF"`.
2. **Layout rules.** Tidy each window's and panel's layout so it reads on one rhythm. Apply these rules to the windows
   and panels in the list below; read each one's XAML (from the game's resources), decide the edits, and apply them as
   attribute changes on the start tags (parse tags attribute by attribute: a `>` inside a quoted value ends no tag; skip
   tags inside `<!-- -->`; replace an attribute's value, else add it before `>` or `/>`). Units are the game's layout
   units (its UI is laid out for 1920 × 1080). List every edit you make in `REPORT.md`, and log
   `UI style: layout edit found nothing: <what>` when a target is missing.

   **Scope**: `AITrainMenu`, `AITrafficOptionsControl`, `AISpawnPointsControl`, `AITrainTypesControl`,
   `AIGeneratedOptionsControl`, `AISavedTrainsControl`, `AISavedTrainSelectionUI`, `AIConfirmCopyControl`,
   `AIRVOptionsMenu`, `ClientAITrainMenu`, `NetworkMenu`, `LoadSaveMenu`, `IndustryConfigMenu`, `IndustryList`,
   `TMUMenu`, `HumpControllerMenu`, `UserNotes`, `LocoRVOptionsMenu`, `CarRVOptionsMenu`, `TrainTaggerMenu`,
   `CrewAvatarMenu`, `TrackBulletinMenu`, `RailDriverButtonMappingMenu`, `MOWMenu`, `SwitchListMenu`, `ExitMenu`,
   `TruckMenu`, `RenumberUnitMenu`, `CouplerMenu`, `KeyboardMenu` (each `.xaml`).

   a. **Sizes.** Buttons, toggle switches and the labels beside them: height 28. Text boxes, combo boxes and numeric
      up-downs, and the labels beside them: height 31. A label that stands alone as a form row's name: height 34.
      Images, lists and group boxes keep their own height unless rule d or e sets it.
   b. **Rows.** A form's rows (a name label and its control) are 39 apart, top to top, starting at the form's first row.
      A label and its control share one `Canvas.Top` and one height, so the text is centred on the control
      (`VerticalContentAlignment` Center comes from the theme, step 5). Rows of plain buttons stacked as a column are
      also 39 apart; a gap between two groups of them is 60.
   c. **Columns.** Content starts at `Canvas.Left` 10 from its panel's edge. A form with names and fields: the names in
      a column at left 10, width 180, right-aligned; the fields at left 195, width 234. Buttons side by side are of
      equal width, 15 apart; a row of buttons that belongs to the right side ends at the content's right edge, the same
      edge as the list or panel above it.
   d. **Title rows of panels.** A panel's title label (its `MenuLabel`) spans the panel: left 10, width the panel's width
      minus 20 (1294 in the 1314-wide AI panels); in a window whose title spans the whole width, left 0 and the
      window's width. Buttons in a panel's title row (top < 20): top 6, height 28. The first list or group under that
      row: top 48 (the 40 row and an 8 gap).
   e. **Lists fill the space.** A list (ListView, ListBox, DataGrid) or the image beside it grows down to the bottom
      of its panel's content, or to 8 above the row of buttons under it. Side-by-side lists and panes share a top and a
      bottom. A description pane beside a list takes the list's top and height.
   f. **Tab controls.** A window's main TabControl: no frame; a 1 px line at its top only (`BorderThickness`
      `0,1,0,0`), or none (`0`) when its tabs sit straight on the title's rule.
   g. **Margins.** A ScrollViewer or TextBox that holds a pane's text: `Margin` 0 (the text lines up with its
      neighbors' edges).
   h. **Figures.** A block of statistics (names and values, as the TMU's train stats): section heads left-aligned, bold,
      over a 1 px rule (`BorderBrush` rule, `BorderThickness` `0,0,0,1`), as wide as the column they sit in; names
      left-aligned in a column 90 wide; values right-aligned in a 60 wide column after it; all within the width of the
      button column above them.
   i. **Dialogs over a window** (a confirm box drawn on the window's canvas): the canvas `Background` `#B3101112`; the
      box as tall as its text and buttons need; its buttons centred under the text, 15 apart.
   j. **Weights.** `FontWeight` `Black` on buttons → `Bold`.
   k. **Rows the game builds in code.** Where the game's code fills a canvas with rows of its own (FontSize 16, toggles
      34 high: the AI's location rules and the locomotive road names), scale that canvas by the type scale:
      `RenderTransform` `0.75,0,0,0.75,0,0`, so its rows match the panel's.

3. **The title row.** Parse the XAML; find the element `Name="MenuLabel"` (the window's title Label). A *window* is any file
   not ending in `Control.xaml` or `SelectionUI.xaml`. Row height = 30 for a window; for a panel: the smallest
   `Canvas.Top` >= 20 among the label's siblings, clamped to 25..40 (40 if none). For each `Button` / `ToggleButton`
   sibling with `Canvas.Top` < 20 (identified by its Name, else its Content): in a window, the close button (Content `X`)
   becomes a 22 × 22 square at top `round((30 - 22) / 2)` = 4 and left `W - 22 - 8` (W the label's parent's or the
   label's Width); other buttons Height 22 at top 4; in a panel, a button shorter than the row is centred:
   `top = round((row - h) / 2)`. The label: remove its `Height`, `VerticalContentAlignment`, `Padding`, `BorderBrush`,
   `BorderThickness`; add `Height="<row>" VerticalContentAlignment="Center" Padding="0" BorderBrush="#FF3A3C40"
   BorderThickness="0,0,0,1"`.
4. **`OverheadOptionsMenu.xaml` only**: the Custom USB Device's UDP port block (a `<Canvas Height="165">` containing
   `UDPTextbox`) becomes one row: `<StackPanel Orientation="Horizontal" Margin="0,2,0,2"><TextBlock Text="UDP Port"
   VerticalAlignment="Center" Margin="0,0,12,0"/><TextBox Name="UDPTextbox" Text="18888" Width="72" MaxLength="5"
   HorizontalContentAlignment="Center" VerticalContentAlignment="Center" TextChanged="UDP_TextChanged"/></StackPanel>`
   (log if not found). Then **fit canvases**: every `<Canvas>` (not self-closing, not 1900 wide or more) is made at least
   as wide as its direct children reach (`Canvas.Left + Width`) + 8 and, if it has a Height, at least as high as they
   reach (`Canvas.Top + Height`) + 4 (nested canvases count by their own box). Log how many were widened.
5. **`Run8NoesisTheme.xaml` only**:
   - Recolor the brushes (`x:Key="<key>" Color="..."`), remembering the game's color for each:
     NormalFgBrush ink; OverFgBrush white; CanvasFgBrush ink; NormalBdBrush line; MenuBgBrush ground; CanvasBgBrush ground;
     CanvasBgBrush02 `#00000000`; NormalBgBrush `#00000000`; NormalGroupBoxBgBrush ground; OverBgBrush hover; OverBdBrush
     hover-line; PressBgBrush pressed; PressBdBrush ink; FocusBdBrush ink; CheckBgBrush amber; LBOverBgBrush raised;
     OverBgListViewBrush raised; PressBgListViewBrush `#26E9A23B`; TrackBgBrush well; TrackBdBrush `#FF3A3C40`;
     ComboBoxBgBrush well; ComboBoxItemBgBrush ground; DisabledFgBrush ink-faint; DisabledBgBrush raised; DisabledBdBrush
     rule-soft; DisabledTrackBgBrush well; DisabledCheckBgBrush ink-faint; NMRedBG `#1FFF6B5E`; NMGreenBG `#1F7FD37F`.
   - The `ListView`, `ListBox` and `TabControl` styles' `Background` setter from `{StaticResource TrackBgBrush}` to `#00000000`.
   - The first `Control.BorderBrush` setter of `{StaticResource NormalBdBrush}` → `#FF2A2C2F`.
   - The column grip line (`<Rectangle x:Name="Rect" Width="1" HorizontalAlignment="Center" Fill="{StaticResource
     NormalBdBrush}"/>`) → `Fill="#00000000"`.
   - The `GroupBox` template → a header over one rule, no frame, no fill: a Grid of two rows (Auto, *); row 0 a Border
     with `BorderBrush="#FF3A3C40" BorderThickness="0,0,0,1"` holding the header presenter (`Margin="2,2,0,3"`,
     `TextElement.FontFamily="Fonts/#Sofia Sans Condensed"`, `TextElement.FontWeight="Bold"`); row 1 the content with
     the template's Padding; disabled: Foreground DisabledFgBrush.
   - The menus' shortcut text (`x:Name="InputGestureText" Grid.Column="2" VerticalAlignment="Bottom"`) →
     `VerticalAlignment="Center" Width="92" Margin="20,0,0,0" TextAlignment="Right"`; in the `SubmenuItemTemplate`'s
     triggers add: InputGestureText `""` or `{x:Null}` → that element Collapsed (menus without shortcuts keep their width).
   - The `TabItem` template → plain: a transparent Grid; the header presenter `x:Name="label"` centred with
     `TextElement.Foreground` ink-dim; a 2 px `Border x:Name="mark"` at the bottom, amber, Collapsed; triggers: mouse over
     → label ink; selected → label ink and mark Visible.
   - Glass hover fade `KeyTime="00:00:00.3250000"` → `00:00:00.1200000`.
   - The `Label` style's `VerticalContentAlignment` `Top` → `Center` (the setter within 600 characters after the style's start).
   - In `ToggleButtonTemplate`: `Value="Red"` → remove-red, `Value="LimeGreen"` → running-green, `Value="DarkRed"` → `#FF8A4A44`.
   - In `NGlassButton` and `NGlassRadioButton`: name the first unnamed `ContentPresenter` `r8label`; in the `IsMouseOver`
     trigger add setters: `border` BorderBrush ink, `r8label` `TextElement.Foreground` white.
   - In `NGlassRadioButton`: its `<Border x:Name="border" Background="#AF000000" ...>` gets, instead of that Background,
     a `SolidColorBrush` background of `Opacity="0.12"` bound to the templated parent's `Foreground.Color` (the game tells
     the chosen part only by its text color, so the chosen part lifts).
   - The arrows (`<Path x:Name="Arrow"` / `"ExpandPath"`): `{StaticResource CheckBgBrush}` → ink-dim. The `SelectionBrush`
     setter → `#4DE9E6DF`. The `Hyperlink` style's Foreground → ink.
   - Add before `</ResourceDictionary>` a template `R8MainButton` for Button: a Border `border`, Background and
     BorderBrush ink, thickness 1, a centred `ContentPresenter r8label` with `TextElement.Foreground="#FF0B0B0B"`;
     hover: background and border white; disabled: background transparent, border rule-soft, label ink-faint.
6. **Main buttons** (any file): the `<Button ...>` tags named `LoadSave_LoadScenarioButton`, `CreateButton`,
   `Host_HostSessionButton`, `Client_JoinSessionButton`, `RenumberButton`, `ManualSaveButton`: their
   `{StaticResource NGlassButton}` → `{StaticResource R8MainButton}`.
7. **Window titles**: in every `<Label Name="MenuLabel" ...>` tag `FontWeight="Black"` → `"ExtraBold"`,
   `Foreground="RoyalBlue"` → ink, `FontFamily="Arial"` → `Fonts/#Sofia Sans Condensed`.
8. **Fonts**: every `FontFamily="Arial"`, `"Calibri"`, `"Microsoft Sans Serif"` → `Fonts/#Sofia Sans`.
9. **Type sizes**: in every start tag with `FontSize="v"`: if v > 12, `max(12, round(v × k × 2) / 2)` with k = 0.68 in the
   `MenuLabel` tag, 0.75 elsewhere; 12 and under kept.
10. `BorderThickness="2"` → `"1"`.
11. **Borders** (not in the theme file): a `<Border>` with `Background="Black"` → `Background="#FF161718"` and its
    BorderBrush rule (a dialog over the window); otherwise `BorderBrush="{StaticResource NormalBdBrush}"` → `#00000000`.
    In every file `CornerRadius="4"` → `"0"`.
12. **The root's font**: the root `<UserControl|Window|Page` without a FontFamily gets `FontFamily="Fonts/#Sofia Sans"`.
13. **Inline colors** (plain text replacements, all files):

    | From | To |
    |---|---|
    | `Foreground="LightGray"` | `Foreground="#FF9C9A94"` |
    | `Foreground="{StaticResource NormalBdBrush}"` | `Foreground="#FF9C9A94"` |
    | `"OrangeRed"` | `"#FFFF6B5E"` |
    | `Background="Purple"` | `Background="#FF1D1E20"` |
    | `Fill="#751166FF"`, `Fill="#551166FF"` | `Fill="#809C9A94"` |
    | `"DeepSkyBlue"` | `"#FFE9E6DF"` |
    | `"RoyalBlue"` | `"#FF9C9A94"` |
    | `"#CC000055"` | `"#F5161718"` |

14. **Shapes** (in this order):

    | From | To |
    |---|---|
    | `Background="#AF000000" BorderBrush="#554169E1"` | `Background="#00000000" BorderBrush="#FF4A4C50"` |
    | `"#B28DBDFF"`, `"#008DBDFF"` | `"#FF25262A"` |
    | `Value="#55111111"` | `Value="#FF2A2C2F"` |
    | `"#60FFFFFF"`, `"#11FFFFFF"` | `"#00FFFFFF"` |
    | `CornerRadius="4,4,4,4"`, `CornerRadius="4,4,0,0"` | `CornerRadius="0"` |
    | `Value="#CC000000"` | `Value="#FF2A2B2E"` |
    | `<Border Canvas.Top="0" Width="15" HorizontalAlignment="Left" CornerRadius="1" Grid.RowSpan="2">` | `<Border Height="2" VerticalAlignment="Bottom" HorizontalAlignment="Stretch" Grid.RowSpan="2">` |
    | `<Border Width="5" HorizontalAlignment="Right" CornerRadius="1" Name="RadioMark" >` | `<Border HorizontalAlignment="Stretch" Name="RadioMark" >` |
    | `x:Name="shine"` | `x:Name="shine" Visibility="Collapsed"` |
    | `Background="#7F000000" BorderBrush="#FF000000"` | `Background="#00000000" BorderBrush="#00000000"` |
    | `BorderBrush="#AA555555"` | `BorderBrush="#FF3A3C40"` |
    | `CornerRadius="6,6,0,0"`, `CornerRadius="5,5,0,0"` | `CornerRadius="0"` |
    | `"#203333FF"`, `"#BB000000"` | `"#00000000"` |
    | `"#303333FF"` | `"#FF3A3C40"` |
    | `BorderBrush="#554169E1"` | `BorderBrush="#FF4A4C50"` |

15. **Square everywhere**: every remaining `CornerRadius="..."` (without `{`) → `"0"`; `RadiusX` / `RadiusY` → `"0"`.
16. Any `ListView` start tag with `Background="Black"` → `#00000000`.
17. Check it parses as XML (see the provider).

## The message window (after the menus are built)

The game's `TextMessageWindow` holds 11 Labels made in code (Arial Bold 20). For each: FontFamily `Fonts/#Sofia Sans`,
SemiBold, size 16, Padding (10, 3, 12, 3), and this template (the game sets each Label's Background every time it shows a
message, faster than a tick can follow, so the slip is in the template):

```
<ControlTemplate TargetType="Label"> Border Background #E6161718, Padding = TemplateBinding Padding
  > horizontal StackPanel: a 12 x 12 Grid (margin 0,0,8,0, vertically centred) of an ink Ellipse with an 8 x 8 Ellipse
    filled with {TemplateBinding Foreground} (the message's color as a dot on an ink ring),
    then a ContentPresenter, vertically centred, TextElement.Foreground ink
```

## Acceptance

- F1. With the style on, at the next start: the log shows the restyle line; the Graphics menu, the Load/Save window,
  the AI Trains window and the TMU window open without errors; no file is logged as kept for not being well-formed.
- F2. Read back from the live Noesis tree (with `cs`): a menu's background brush is `#FF161718`; the theme's
  `CheckBgBrush` is `#FFE9A23B`; a window title's font is Sofia Sans Condensed ExtraBold; a TabItem's selected underline
  is amber; the cab screens' XAML (open a cab with an MFD) keep the game's colors.
- F3. Shortcuts in the Graphics and Views menus sit in one right-aligned column on the label's line.
- F4. A message (any game action that shows one) is drawn as a dark slip with a colored dot on an ink ring.
- F5. Layout: in the Load/Save, AI Trains (each panel), Industry List, TMU and Network windows, read back from the live
  tree: form rows 39 apart, each label sharing its control's top and height; lists reaching the content's bottom or
  8 above the buttons under them; `REPORT.md` lists every layout edit.
- F6. Style off: at the next start the game's own look, unchanged (no provider installed; the TSC-X window still opens).

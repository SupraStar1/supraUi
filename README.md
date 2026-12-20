# Supra UI

A single-file Roblox UI library: windows, pages, tabs, cards and rows, search, toasts, dialogs, a colour picker, keybinds, a keybind list, flag configs, ten theme families with dark and light twins, an outside-window Activity HUD, premium row locks, mobile auto-fit with a tap/drag reopen pill and touch-friendly controls, and a bundled Lucide icon renderer with custom font loading.

## Load

```lua
local Supra = loadstring(game:HttpGet("https://raw.githubusercontent.com/SupraStar1/supraUi/main/Supra.lua"))()
```

One file, no other dependencies.

## Quick start

```lua
local Window = Supra:Window({ Title = "My Hub" })

local Combat = Window:Page({ Name = "Combat", Icon = "crosshair", Section = "GAMEPLAY" })
local Aim = Combat:Tab({ Name = "Aim" })
local card = Aim:Card({ Name = "Targeting", Icon = "target" })

card:Toggle({
	Name = "Aimbot",
	Desc = "Locks onto the best target",
	Flag = "Aimbot",
	Callback = function(on) print("Aimbot", on) end,
})

card:Slider({
	Name = "Smoothness",
	Desc = "How quickly the aim follows",
	Min = 0,
	Max = 100,
	Default = 35,
	Unit = "%",
	Flag = "Smoothness",
})
```

### Window

`Supra:Window(o)` builds the window and returns it. `o` is optional:

| Field | Meaning |
|---|---|
| `Title` | Brand name and default settings folder name. |
| `Folder` | Settings folder under `Supra/<Folder>/` (`settings.json`, `configs/`). Defaults to `Title`. |
| `Theme` | A built-in theme family (see Themes) or one added with `Supra:AddTheme`. |
| `Font` | A font family name or content id. |

The window opens when built. The menu key defaults to `RightShift` (changeable in Settings) and `Supra:Toggle(open?)` shows or hides the window from code.

- **Page** - `Window:Page({ Name, Icon?, Section? })`. A new `Section` starts a sidebar heading above the page.
- **Tab** - `Page:Tab({ Name })`.
- **Card** - `Tab:Card({ Name, Icon? })`. Cards have `card:SetVisible(on)` and `card:Destroy()`.
- **Rows** - added to a card with the calls below (`card:Toggle({...})`, `card:Slider({...})`, ...).

The sidebar search finds cards and rows by name and description; disabled and locked rows stay searchable. The window drags by its title bar, resizes from its edges (a resize grip sits in the bottom-right corner) and may be dragged partly off screen while keeping enough of its top edge visible to grab it back. The gear icon opens Settings: theme family and light mode, accent, docking and lock layout, UI scale, window transparency, window blur, menu key, keybind list, and saving, loading and autoloading flag configs.

On phones and tablets the window fits itself to the viewport and recentres when the screen changes size or rotates. While the window is closed, a draggable Supra pill sits at the top centre: tap it to reopen the window, drag it to move it. Rows, sliders, chips, toggles, resize edges and the sidebar seam use larger invisible touch targets. See Mobile support below.

## Shared row options

Every row takes these:

| Option | Meaning |
|---|---|
| `Name` | Row title (required). |
| `Desc` | Optional description. Rows show only their title; resting the pointer on a row for about 0.3 s opens a note card with the full description (it flips above the row near the window bottom). On mobile, tapping a row's free area pins the note and the next tap closes it. `SetDesc(text)` updates what the next open shows. |
| `Flag` | Key in `Supra.Flags` that stores the value. Defaults to `<card path>.<Name>`; must be unique in the window. Rows without a value (Button) have none. |
| `Default` | Starting value (each element lists its own default). |
| `Callback` | `function(value)` called in its own thread after every change. |
| `Disabled` | `true` starts the row disabled (see Disabled and Requires). |
| `Requires` | Another element, or `{ element, value }`, that gates this row (see Disabled and Requires). |
| `Locked` | `true` marks the row premium-only (see Locked premium features). |

## Elements

### Toggle

```lua
card:Toggle({ Name, Desc?, Flag?, Default = false, Callback?, Bind?, Mode?, Disabled?, Requires?, Locked? })
```

- `Bind = "F"` (or `"MB2"`, etc.) adds a key chip; `Bind = false` gives the chip unbound; leaving it out gives no chip.
- `Mode = "Toggle"` (default) flips the value on each press; `Mode = "Hold"` is on while the key is held.
- The bind is its own element at `el.Bind` under flag `<flag>.Bind`.
- Value is a boolean.

### Slider

```lua
card:Slider({ Name, Desc?, Flag?, Min, Max, Default?, Step = 1, Unit = "", Callback?, Disabled?, Requires?, Locked? })
```

- `Min` must be below `Max`; `Default` is snapped to the step grid (defaults to `Min`).
- `Step` defaults to 1; a fractional step also sets the decimals shown.
- `Unit` is shown after the number (for example `%`, `px`, `ms`, `studs`).
- Value is a number.

### Dropdown

```lua
card:Dropdown({ Name, Desc?, Flag?, Options = { ... }, Default?, Multi = false, AllowNone = false, Players = false, Callback?, Disabled?, Requires?, Locked? })
```

- Values are option names: a single select is a string, or `false` for none; with `Multi = true` it is a list of names.
- `AllowNone = true` lets a single select be cleared and a multi-select be emptied.
- `Players = true` lists the other players by `Name`, kept up to date as they join and leave; it starts empty and has `AllowNone` on unless set to `false`.
- `el:SetOptions(list)` replaces the options, keeping the current value when it is still in the list.

### Colour

```lua
card:Colour({ Name, Desc?, Flag?, Default = Color3.new(1, 1, 1), Transparency?, Callback?, Disabled?, Requires?, Locked? })
```

- Value is a `Color3`.
- `Transparency` (0 to 1) adds an alpha bar to its picker. That value is its own element at `el.Transparency` under flag `<flag>.Transparency`; `Callback` then receives `(colour, transparency)` when either changes.

### Keybind

```lua
card:Keybind({ Name, Desc?, Flag?, Default = "F" | false, Callback?, Changed?, Disabled?, Requires?, Locked? })
```

- An action key: `Callback` runs on each press of the bound key, `Changed` after a rebind. The flag holds the key name, or `false` for none.

### Button

```lua
card:Button({ Name, Desc?, Text = "Run", Icon?, Primary = false, Confirm = false, Callback?, Disabled?, Requires?, Locked? })
```

- `Text` is the label on the button; `Primary` fills it with the accent; `Icon` draws a glyph before the label.
- `Confirm = true` wants a second click within 3 seconds, showing a warning glyph and countdown bar while armed.
- Buttons hold no value and no flag. Their handle has `SetText(text)`.

### Textbox

```lua
card:Textbox({ Name, Desc?, Flag?, Default = "" | 0, Placeholder?, MaxLength?, Numeric = false, Live = false, ClearTextOnFocus = false, Callback?, Disabled?, Requires?, Locked? })
```

- The value is committed when the field loses focus (Enter or a click elsewhere); `Live = true` commits as it is typed.
- `Numeric = true` only accepts a number; a field left without one goes back to the last value.
- `MaxLength` caps the characters. `ClearTextOnFocus = true` empties the field when clicked; left empty without Enter, it shows the value again.

### Label

```lua
card:Label({ Name, Desc?, Text?, Locked?, Disabled?, Requires? })
```

- A read-only row: `Name` on the left, `Text` on the right (anything `tostring` handles). `el:SetText(value)` updates it.

### Paragraph

```lua
card:Paragraph({ Name?, Text })
```

- Wrapped text under an optional `Name`; the row grows to fit and its text is searchable. `el:SetText(text)` updates it.

### Divider

```lua
card:Divider({ Text? })
```

- A heading inside a card for the rows under it (styled like the sidebar sections). Without `Text` it is a narrow gap that still breaks rows apart. `el:SetText(text)` updates it.

## Element handles

Every row handle has `SetTitle(text)`, `SetDesc(text)` (for rows made with a `Desc`), `SetDisabled(on)`, `SetLocked(on)`, `SetVisible(on)` and `Destroy()`. Rows with a value also have:

- `el:Set(v)` - sets the value (raises an error if the value is not valid for the element, or while the row is locked).
- `el:Get()` - returns a copy of the value.
- `el:OnChanged(fn)` - adds another `fn(value)` listener beside `Callback`.
- `el.Value`, `el.Flag`, `el.Default`, `el.Disabled`, `el.Locked` - current state.

Dropdowns add `SetOptions(list)`, buttons and labels `SetText(...)`, paragraphs `SetText(text)`; a Toggle's bind is `el.Bind` (`el.Bind:Set(key)`, `el.Bind:Get()`). `Supra.Flags[flag]` mirrors every value.

## Disabled and Requires

- **`Disabled = true` / `el:SetDisabled(on)`** - the row stays in place and readable under a card-coloured veil that takes its clicks, and its keybinds stop firing (a held Hold-mode toggle lets go). Scripts and configs can still set its value and callbacks run; `el.Disabled` mirrors the state.
- **`Requires = el` / `Requires = { el, value }`** - the row is usable only while `el` is on. `Requires = other` counts `other`'s value as on when it is not `false`, `""` or an empty table (for a Toggle, on; for a Dropdown with `AllowNone`, a pick). `Requires = { other, value }` is met while `other` equals `value` or, for a multi-select, holds it. The check reads `other`'s value even while `other` itself is disabled or locked, and drives this row's `SetDisabled(not met)`. One condition per row; for a list, call `row:SetDisabled(...)` from an `OnChanged` handler.
- A row that is both locked and disabled shows only the lock veil while locked; the Disabled veil comes back when the lock lifts (on the premium tier) if the row is still disabled.

## Locked premium features

Mark any row `Locked = true` to make it a premium-only feature while the window's tier is `"free"` (the default). Rows that support `Locked`: Toggle, Slider, Dropdown, Colour, Keybind, Button, Textbox and Label (Paragraph and Divider have no lock).

- On the `"free"` tier the row stays in place, readable and searchable, dimmed under the same card-coloured veil as `Disabled` (0.45 transparency) with the real control still visible beneath it and a small lock glyph sitting 7 px left of the control, level with its middle. The glyph is measured from the control frame, so it lines up beside switches, key chips, dropdowns, swatches, slider value chips, buttons and text fields and keeps the 7 px gap at any UI scale. Hovering lightens the veil to 0.60 transparency and turns the glyph the accent colour; leaving restores both. Label rows have no control, so their glyph sits at the right edge and the value text stops 6 px short of it.
- While locked the row is inert: the veil takes the clicks, its binds do not fire (a held Hold-mode toggle releases, a key chip waiting for a key stops waiting, an open dropdown or picker closes), and `el:Set` and config loading are refused. `el:Set` raises `Supra: <flag> cannot be set to <value> while locked`; a config value for that flag is skipped, so a saved `true` cannot switch a premium feature on.
- `el.Locked` is `true` while veiled. `el:SetLocked(on)` marks or unmarks the row as premium: unmarking unlocks it; marking while the tier is `"premium"` shows nothing until the tier drops to `"free"`.
- Clicking a locked row raises a toast with a lock icon and copies the invite link to the clipboard; if the clipboard call fails, the invite is appended to the toast text on a new line instead.
- `Destroy()` unregisters the row from tier changes. The row keeps its flag, search entry and config slot while it exists.

Default title and message:

> **Premium feature**
>
> Purchase Supra Premium in the Discord to use this feature. Invite copied to your clipboard.

```lua
local Window = Supra:Window({ Title = "My Hub" })

-- Optional: change the click prompt. Every field is optional; Title and Message
-- may hold {name}, replaced with the row's current title. Invite = "" stops the
-- copy; CopyInvite = false keeps the link but never copies it; Duration is
-- seconds (0 stays until closed); OnLocked = function(el) replaces the default
-- toast and copy (OnLocked = false brings the default back).
Window:SetUpgrade({
	Title = "Premium feature",
	Message = "Purchase Supra Premium in the Discord to use this feature. Invite copied to your clipboard.",
	Invite = "https://discord.com/invite/2dNHkffzEV",
	CopyInvite = true,
	Duration = 5,
	OnLocked = nil,
})

local Combat = Window:Page({ Name = "Combat" })
local Aim = Combat:Tab({ Name = "Aim" })
local card = Aim:Card({ Name = "Targeting" })
card:Toggle({ Name = "Silent aim", Desc = "Hits without moving your camera", Flag = "SilentAim", Locked = true })
card:Toggle({ Name = "Aimbot", Desc = "Free feature", Flag = "Aimbot" })

Window:SetTier("free")     -- default: premium rows are veiled and click-to-buy
Window:SetTier("premium")  -- lifts every Locked veil live (call it once your key check passes)
Window:GetTier()           -- "free" or "premium"
```

`Window:SetTier` only controls the veils: it does not change values that were already set while a row was unlocked. Switch to `"free"` before enabling premium rows (or reset them in your own handler) if a session can move from premium back to free.

## Notifications, dialogs and other library calls

```lua
local toast = Supra:Notify({
	Title = "Auto Farm",          -- required
	Text = "Started.",             -- optional body
	Kind = "Success",              -- "Info" (default), "Success", "Warning" or "Error"
	Icon = "zap",                  -- optional glyph name; defaults to the Kind's glyph
	Duration = 5,                  -- seconds; 0 stays until closed (defaults: Info/Success 5, Warning/Error 8)
})
toast:Close()
toast:SetTitle("New title")
toast:SetText("New text")
```

Toasts appear in the bottom-right corner above everything and stay visible while the menu is hidden. Hovering pauses the countdown; at most 3 show at once and a fourth closes the oldest. Warning and Error toasts use their own colours and glyphs.

```lua
local dialog = Supra:Dialog({
	Title = "Reset settings",                        -- required
	Text = "Put every feature back to default?",     -- optional
	Buttons = {                                      -- optional; defaults to a single Primary "OK"
		{ Text = "Cancel" },
		{ Text = "Reset", Primary = true, Callback = function() resetAll() end },
	},
})
dialog:Close()
```

The dialog lives in the window: a press closes it and then runs that button's `Callback`.

| Call | What it does |
|---|---|
| `Supra:Toggle(open?)` | Shows or hides the window; without an argument it flips it. |
| `Supra:SetAccent(a1, a2)` | Sets the accent gradient from two `Color3` values. |
| `Supra:OnUnload(fn)` | Runs `fn` when the UI unloads. |
| `Supra:Unload()` | Closes and removes the UI. |
| `Supra:AddTheme(spec)` | Adds a theme family before `Window()`: `{ Name, Dark = { 15 colour roles }, Light? = { 15 }, Accent = { a1, a2 }, Font? }`. Colours are `Color3` or hex strings. |
| `Supra:Activity(spec)` | Adds a card to the floating Activity HUD panel outside the window (see below). |

## Activity HUD

`Supra:Activity(spec)` registers a compact status card in the panel at the top-right of the screen (outside the window). The panel can be dragged, its cards fold from their header, and it hides from Settings or its own button.

```lua
local act = Supra:Activity({
	Icon = "pickaxe",                       -- glyph name; default "activity"
	Name = "Auto Mine",
	Status = function() return running and "Running" or "Paused" end,
	Running = function() return running end, -- card shows only while this returns true (always, if left out)
	PillTime = function() return clock end,  -- optional time shown on the pill
	Action = { OnClick = function() running = not running end }, -- optional pill click
	Sections = {
		{ Kind = "tiles", Tiles = {
			{ Icon = "coins", Value = 12450, Delta = 320 },
			{ Icon = "clock", Value = clock, Sub = "run" },
			{ Icon = "flame", Label = "Refills", Pips = { Count = function() return 7 end, Total = 10 } },
		} },
		{ Kind = "bar", Icon = "heart", Value = function() return hp end, Max = 100, Low = 0.35 },
		{ Kind = "chips", Chips = { { Text = "Waves", Icon = "flame", Accent = true }, { Text = "Auto", Icon = "zap" } }, Clock = function() return clock end },
		{ Kind = "list", Search = true, Placeholder = "Filter", Hint = "tap a row to go",
			Toggle = { Text = "Auto", Value = function() return auto end, OnChange = function(on) auto = on end },
			Rows = function() return { { id = "a", Name = "A sunken chest", Sub = "The Cove", Icon = "crate", Pay = "$1,200", State = "ready", Time = nil } } end,
			OnPick = function(row) running = row.id end },
	},
})
act:Refresh()            -- refresh now; the shared tick also runs about 8 times a second while visible
act:SetCollapsed(true)   -- fold or unfold from code
act:Destroy()            -- removes the card; the panel hides when no running cards remain
```

Section kinds: `tiles` (icon tiles with a value and optional label, sub-label or delta; `Pips` draws a row of dots), `bar` (icon, value, max, optional low threshold), `chips` (small pills and optional clock), `list` (searchable rows with a state of `"ready"`, `"running"` or `"done"`, optional pay/time and a toggle).

## Themes, transparency and blur

Ten built-in families, each with a dark family and a light twin:

| Dark | Light twin |
|---|---|
| Carbon | Porcelain |
| Abyss | Daybreak |
| Ember | Parchment |
| Pine | Sage |
| Garnet | Blush |
| Onyx | Chalk |
| Lagoon | Seafoam |
| Moss | Matcha |
| Boreal | Frost |
| Dune | Sand |

Pick a family with the `Theme` option on `Window` or in Settings; the moon button switches between the family's dark and light twins. The accent gradient is changed in Settings or with `Supra:SetAccent(a1, a2)`.

**Transparency** in Settings lets the game show through the window, its floating strips, the HUD, the keybind list and toasts. Card headers, controls, text, popups and the settings window stay solid.

**Blur** frosts the 3D world behind the window while it is open (other GUI is never blurred). It requires Roblox graphics quality 8 or higher: Roblox does not render depth-of-field post-processing at lower quality levels, so Blur shows no effect there.

## Icons and fonts

`Icon` accepts a built-in glyph name (Lucide aliases rendered by the library itself). Examples: `crosshair`, `target`, `shield`, `star`, `zap`, `eye`, `palette`, `sliders`, `settings`, `lock`, `users`, `person`, `pickaxe`, `compass`, `flame`, `heart`, `timer`, `chat`, `globe`, `layers`, `scan`, `sparkles`, `rocket`, `box`, `move`, `wind`, `play`, `stop`, `bell`, `flag`, `gem`, `coins`, `gauge`, `wifi`. An unknown name raises an error. `Window{ Font = ... }` accepts a font family name or content id.

## Mobile support

Phones and tablets are detected automatically (Android / iOS; Studio's device emulator through touch-only input). Desktop, including Windows touchscreens, keeps the standard layout and 75-150% UI scale.

- **Auto-fit and rotation** - the window scales to fit the screen with a small margin and centres itself when the window opens or the viewport changes size, while the UI scale is untouched (it can fit down to 30% on mobile). Dragging the UI scale slider switches to a manual scale for that session; a saved scale from another screen is clamped to fit.
- **Reopen pill** - a `104x44` "S Supra" pill appears at the top centre whenever the window is hidden. Tap toggles the window; dragging past 8 px moves it, kept on screen. It sits in the Roblox topbar band using the GUI inset.
- **Touch targets** - toggles, sliders, keybind chips, topbar icons and swatch, HUD toggles, the sidebar seam, window resize edges and corner grip all take larger invisible touch areas without changing their look.
- **One finger per drag** - every window drag, slider, colour picker, HUD drag, dock strip, seam resize and window resize follows only the touch that started it; a second finger cannot move or end it. A touch tap also springs buttons and controls like a mouse click.
- **Dropdowns and popups** - dropdown menus centre under their box and stay inside the window on mobile; searchable dropdowns no longer open the on-screen keyboard until you tap the search field. Tapping outside a colour picker, dropdown or search result closes it.
- **Keybinds** - tapping a keybind chip does nothing on mobile (no keyboard capture starts). Turn on Settings -> Interface -> Keybind list to show a draggable quick-toggle panel over the window: it lists every bound toggle whether on or off, and tapping a row toggles it. The panel hides while the window is closed.
- **Row descriptions** - tap a row's free area (not its control) to pin its `Desc` note; tap anywhere to close it.

## Notes

- `Supra:AddTheme` must be called before `Supra:Window`; a theme added afterwards is not restored from settings.
- Settings, configs and saved window state live in the executor workspace under `Supra/<Folder>/` (`settings.json`, `configs/`).
- One window per script.

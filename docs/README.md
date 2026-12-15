# Hudson Design Language (Draft)

A cross-platform desktop design language for thin, tool-like applications: one window, a unified title bar and
toolbar, a side panel, a utility pane, and a status bar. It defines named color roles, a fixed token scale, and a
small component set. Applications reference roles and tokens, never raw colors or ad-hoc sizes.

## Color roles

Every color is a named role, resolved against a light and dark palette. Components use the role name, never a hex
value.

### Surfaces

Three flat levels. No card ever carries a shadow.

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| `window` | `#EFEFF1` | `#171719` | Level 0 shell: side panel, utility pane, pane chrome |
| `view` | `#FAFAFB` | `#1E1E21` | Level 1 content, canvas, list area, tab strip |
| `card` | `#FFFFFF` | `#27272B` | Level 2 grouped content inside a view, paired with `border` |

### Borders

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| `border` | `#DCDCE0` | `#303036` | Hairlines between panes, card and control outlines |
| `border_strong` | `#B9B9BF` | `#48484F` | Hovered outlines, table rules |

### Bar

The bar is the window's only toolbar and, where the desktop allows, its title bar.

| Role | Light default | Dark default | Use |
| --- | --- | --- | --- |
| `bar_bg` | `#E4E4E8` | `#131315` | Bar fill. Defaults to a neutral distinct from `window`; an application may set it to a brand color |
| `bar_fg` | `#1C1C1E` | `#F2F2F4` | Labels, icons, window-control glyphs on the bar |
| `bar_hover` | 8% `bar_fg` overlay | 8% `bar_fg` overlay | Hover fill on bar controls |
| `bar_active` | 14% `bar_fg` overlay | 14% `bar_fg` overlay | Pressed and checked fills on bar controls |
| `bar_divider` | 20% `bar_fg` overlay | 20% `bar_fg` overlay | Separator between bar groups |

`bar_hover`, `bar_active` and `bar_divider` are overlays of `bar_fg` over `bar_bg`, so they survive any brand
color. Any brand `bar_bg` must meet contrast with `bar_fg`; if it does not, the application flips `bar_fg` to the
contrasting neutral rather than changing the bar color to a compromise. Caption buttons follow `bar_fg` in every
state, including when it flips dark on a light brand bar.

### Text

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| `text` | `#1C1C1E` | `#F2F2F4` | Primary content |
| `secondary_text` | `#5C5C61` | `#A8A8AF` | Metadata, pane header details, helper text, inactive tabs |
| `disabled_text` | `#9A9AA0` | `#6E6E75` | Disabled controls and unavailable actions |
| `link` | `accent_text` | `accent_text` | Links, underlined or accent-tinted per platform |

### Accent

The default accent is `#2F7BE0`. Applications use the system accent where the OS exposes one, falling back to this
blue when it does not or when the application pins the default. `accent_hover` and `accent_active` darken the base
accent in both themes, so `accent_fg` gains contrast as a control is used; `accent_fg` is chosen by luminance so it
stays legible on any accent.

`accent` is for fills, outlines and marks. Accent-colored text uses `accent_text`, the accent darkened in light and
lightened in dark until it reaches 4.5 to 1 on every surface, on `control` and `row_hover`, and on `accent_tint`.

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| `accent` | `#2F7BE0` | `#2F7BE0` | Sidebar selection, suggested buttons, focus ring, checked switches |
| `accent_hover` | `#2568C7` | `#2568C7` | Hover on accent fills |
| `accent_active` | `#1D57AB` | `#1D57AB` | Pressed accent fills |
| `accent_fg` | `#FFFFFF` | `#FFFFFF` | Content on accent fills |
| `accent_text` | `#1D57AB` | `#7DB2F5` | Accent-colored text and icons: links, checked toggle labels |
| `accent_tint` | accent at ~12% over surface | accent at ~22% over surface | Low-emphasis checked state on checkable toggles |

Small caption text does not sit on accent fills; the base blue stays at `#2F7BE0` and captions move off the fill
instead of the blue being darkened.

### Controls

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| `control` | `#E7E7EA` | `#2C2C31` | Neutral button and switch-track fill, segmented track |
| `control_hover` | `#DDDDE1` | `#36363C` | Hover fill on neutral controls |
| `control_active` | `#D1D1D6` | `#404047` | Pressed fill on neutral controls |
| `control_disabled` | `#F1F1F3` | `#222226` | Disabled control fill |
| `control_selected` | `#FFFFFF` | `#45454D` | The active tab and the selected segment, lighter than the `control` track in both themes |
| `row_hover` | `#E8E8EB` | `#2A2A2F` | Hover on sidebar rows, menu items, checkable toggles, pane headers |
| `focus_ring` | `accent` | `accent` | 2 px focus ring |

### Feedback

Base tones from the Adwaita palette. `_tint` is the base at ~12% over the surface in light and ~22% in dark.

| Role | Light | Dark | Foreground |
| --- | --- | --- | --- |
| `success` | `#2EC27E` | `#26A269` | `#1C1C1E` |
| `warning` | `#E5A50A` | `#CD9309` | `#1C1C1E` |
| `error` | `#E01B24` | `#C01C28` | `#FFFFFF` |

Each has a `_fg` for content on the fill and a `_tint` for banners and inline messages. The base tones are fills and
marks, not text colors: a message on a tint uses `text`, and error-colored text uses its own role.

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| `error_text` | `#B01822` | `#FF7B63` | Error messages, the invalid outline, quiet destructive actions |

### Elevation

No shadows inside the window. Only floating surfaces cast one:

- `shadow_popover` for menus, popovers and tooltips.
- `shadow_dialog` for modal dialogs.

## Tokens

### Type

The platform font stack is used: SF on macOS, Adwaita Sans on GNOME, Segoe UI Variable on Windows. The scale is
fixed, with Windows and GNOME sizes one step above macOS for body and one to two above for display sizes.

| Token | macOS | Windows / GNOME | Weight | Use |
| --- | --- | --- | --- | --- |
| `type.hero` | 28 | 30 | semibold | Empty states, start page heading |
| `type.title` | 20 | 22 | semibold | Window and page titles, dialog headings |
| `type.heading` | 15 | 16 | semibold | Section titles inside content |
| `type.body` | 13 | 14 | regular | Content, labels, controls, lists, pane headers |
| `type.caption` | 11 | 12 | regular | Metadata, status detail, tooltips, shortcuts |
| `type.mono` | 12 | 13 | regular | Code and logs |

Weights are regular and semibold. Medium is allowed only for bar labels when semibold reads too heavy. Pane and
group headers are `type.body` semibold, not `type.heading`.

### Spacing

A 4 pt grid: `2, 4, 6, 8, 12, 16, 24, 32`. Panel padding is 12, pane content padding 16, bar horizontal padding
8 to 12.

### Radii

| Token | Value | Use |
| --- | --- | --- |
| `radius.small` | 4 | Entries, selects, thumbnails, tags, tooltips |
| `radius.control` | 6 | Buttons, checkable toggles, tabs, cards, menu items, bar buttons, popovers |
| `radius.card` | 10 | Popovers, dialogs, floating surfaces, tab track |
| `radius.pill` | full | Switches, segmented view switchers, sidebar rows |

### Heights

| Token | Value | Use |
| --- | --- | --- |
| `bar.height` | 44 | Unified title bar and toolbar |
| `pane.header` | 36 | Pane and collapsible group headers |
| `tab.height` | 28 | Tab inside a 36 tall track in a 40 tall strip, 4 px track inset, 2 px vertical breathing room |
| `control.height` | 32 | Standard buttons, entries, selects |
| `control.height.compact` | 28 | Dense toolbars, inline controls |
| `row.height` | 34 | Sidebar rows, list rows, menu items, utility pane rows |
| `hit.min` | 24 | Minimum interactive target, including in compact layouts |

### Motion

| Token | Duration | Use |
| --- | --- | --- |
| `motion.fast` | 100 ms | Hover and press fills |
| `motion.normal` | 160 ms | Toggles, expands, collapses |
| `motion.slow` | 240 ms | Dialog and sheet enter |

Entering uses ease-out, leaving uses ease-in. With reduced motion enabled, slides become instant and transitions
keep opacity only.

## Window anatomy

```
┌──────────────────────────────────────────────────────────────┐
│ bar_bg: ☰ │ Insert tools ...        │ Design Code Split  – □ × │ 44
├───────────────┬────────────────────────────────┬─────────────┤
│ window        │ view                           │ window      │
│ side panel    │ ▢ tab  ▢ tab     ← tabs        │ utility     │
│ rows, 34 tall │ │ card content │               │ pane groups │
│ accent pill   │                                │ 36 headers  │
├───────────────┴────────────────────────────────┴─────────────┤
│ window: bottom pane, 36 header rows                          │
├──────────────────────────────────────────────────────────────┤
│ window: status bar, 32 tall                                  │
└──────────────────────────────────────────────────────────────┘
```

The bar spans the full window as one surface. From left to right: the menu or pane toggle where the desktop has no
menu bar of its own, high-frequency commands, the view switcher, and window controls. Tabs sit below the bar over
the content, not in a second header. Window controls follow the platform: the OS's own on macOS and Windows, drawn
at the bar's right end elsewhere. Only one bar carries chrome.

## Components

### Bar buttons

Flat and transparent at rest with `bar_fg` labels and icons. Worded buttons use 10×4 padding; icon-only buttons
use 7×4. Minimum height 28, centered in the 44 bar, radius `radius.control`. Hover `bar_hover`, pressed
`bar_active`, checked toggle `bar_active`, disabled at 50% opacity. Groups are separated by a 1 px `bar_divider`
that is 18 px tall. Icon-only buttons always carry a tooltip.

### Buttons

Height 32 (compact 28), horizontal padding 12, radius `radius.control`, `type.body`. Icon-only buttons are square
at the same height. Disabled buttons use `control_disabled` with `disabled_text`.

| Variant | Fill | Text | Use |
| --- | --- | --- | --- |
| Standard | `control` → `control_hover` → `control_active` | `text` | Default actions |
| Suggested | `accent` → `accent_hover` → `accent_active` | `accent_fg` | Primary actions in dialogs and forms, any number |
| Destructive | `error` | white | Final confirmation of an irreversible action |
| Quiet | transparent → `row_hover` → `control_active` | `text` or `secondary_text` | Pane headers, inline row actions, dense toolbars |

Suggested buttons may appear as often as a dialog or form warrants. Prefer quieter controls where an action is not
primary, but the limit is advisory. Destructive text actions that are not the final confirmation use `error_text`
on a quiet button without a fill.

### Toggles and segmented views

- **Switch**: track 40×22, thumb 18, `radius.pill`. Off `control`, on `accent`, hover lifts the fill one step,
  disabled `control_disabled`. The thumb slides over `motion.normal`.
- **Checkable toggle**: height 32 (28 compact), `radius.control`, padding 12. Rest transparent, hover `row_hover`,
  checked `accent_tint` fill with `accent_text`. Used for filters, inspector toggles and standalone formatting
  buttons such as bold and italic. Standalone buttons and toggles are rounded rectangles; only grouped controls
  keep the pill shape.
- **Segmented view switcher**: a `control` pill track with 2 px inset. The selected segment is a pill with
  `control_selected` fill, 1 px `border` and `text`; unselected segments use `secondary_text`. On the bar it becomes
  the bar-toggle variant: transparent at rest, `bar_active` overlay when selected.

### Checkbox and radio

18 px control with a `border_strong` outline at rest; `radius.small` for checkbox, a full circle for radio.
Checked uses `accent` fill with a white glyph; indeterminate uses `accent` fill with a dash. Hover shifts the
outline to `accent`. The label row is part of the hit area, minimum 24 tall.

### Entries and selects

Fill `view` with a 1 px `border` outline, radius `radius.small`, height 32, horizontal padding 8, `type.body`.
Placeholder uses `secondary_text`. Hover border is `border_strong`; focus shows an `accent` border plus a 2 px
`focus_ring` outside. Disabled uses `control_disabled` with `disabled_text`. Invalid shows an `error_text` border and
an inline message below in `error_text` at `type.caption`, without a fill wash. There is no pill exception for search
entries. A select or menu button looks like a standard button with a trailing chevron and opens a menu.

### Tabs

The strip is 40 tall on `view` with a `border` hairline below. A 36 tall `control` track with radius `radius.card`
sits centered inside it with 2 px of vertical breathing room, so tabs float between the bar and the content. Tabs
are 28 tall with radius `radius.control` and horizontal padding 14.

- Inactive: transparent, `secondary_text`.
- Hover: `control_hover`, since `row_hover` can't be told from the track.
- Active: `control_selected` fill with a 1 px `border` and `text`; no accent text or underline.
- Close ×: 16 px, shown on hover and on the active tab, with a small circular `control` fill when pointed at.
- Unsaved dot: 6 px, `accent`, on any dirty tab, active or inactive.

Tabs are allowed directly on `window` as well as on `view`, using the same fill treatment.

### Pane headers and collapsible groups

Height 36, `window` fill, content inset 8. A leading disclosure chevron rotates over `motion.normal`; the label is
`type.body` semibold; an optional trailing detail uses `type.caption` in `secondary_text`. Hover is `row_hover`,
pressed `control_active`. Groups stack with a `border` line between them and collapse over `motion.normal`. This is
the only chrome for utility panes and bottom panes; it is never a second title bar.

### Sidebar rows

Height 34, inset 8 px from the pane edges, `radius.pill`, content padding 8. Rest is transparent; hover
`row_hover`; selected fills `accent` with `accent_fg` text and icon, hover `accent_hover`, pressed `accent_active`.
Icons are 16 px and use `secondary_text` unless selected. The focus ring fits inside the pill. Section labels use
`type.caption` in `secondary_text`, inset 8, not uppercase.

### Menus, popovers, tooltips

Menus and popovers use a `card` surface, radius `radius.card`, 1 px `border`, `shadow_popover`, and 4 px padding.
Items are 34 tall to match rows, radius `radius.control`, content inset 8, hover `row_hover`, shortcuts
right-aligned in `type.caption` `secondary_text`, separators in `border`. Tooltips use a `card` fill,
`radius.small`, `type.caption`, 6×4 padding, `shadow_popover`, about 500 ms delay, and no arrow.

### Dialogs and sheets

`card` surface on a 40% black backdrop, radius `radius.card`, `shadow_dialog`. Heading `type.title`, body
`type.body`, actions right-aligned with the suggested action last. Enter over `motion.slow`, exit over
`motion.fast`.

### Status bar

32 tall, `window` fill, `border` hairline on top, `type.caption` in `secondary_text`. Small items take `row_hover`
on hover and keep a 24 px hit target. Interactive status items are clickable warnings, log toggles and breadcrumbs.

### Scrollbars

Overlay, 6 px thumb, `border_strong` at about 50% opacity, no track, stronger on hover. No always-visible
scrollbar track.

## Focus and interaction

One focus treatment everywhere: a 2 px `focus_ring` with a 1 px gap in the surface color, shown for
`:focus-visible` only. Every interactive element keeps a 24 px minimum hit target even when the visible control is
smaller. Pane and row insets of 8 px leave room for the ring inside pills and menu items without touching the pane
edge.

## Credits

The color roles and selection shapes are derived from GNOME's libadwaita conventions, interaction states and
motion from Microsoft's Fluent design system, and typography and restraint from Apple's Human Interface Guidelines.

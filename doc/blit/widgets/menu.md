[blit](../README.md) / [widgets](README.md) / **menu**

# blit.widgets.menu

menus: a menu bar, the menus it opens, submenus and context menus

a menu is a popup of items. in a bar a press opens a menu and hovering
another header while one is open moves to it. inside a menu, hovering a
submenu opens it to the right. clicking an item closes the whole chain, as
does a press outside it or escape.

a menu's body runs every frame, open or not: begin returns a Menu whose
open says whether it shows, and item draws only in an open menu. an item's
shortcut fires it whether its menu is open or not, so call items whatever
open says. shortcuts stay quiet while a text widget takes typing.

an open menu holds the keyboard. up and down move the highlight, enter or
space fires the highlighted item, right or enter opens a highlighted
submenu and left closes the submenu it is in. a context menu opens at the
pointer when its widget takes a right press, and a menu under a widget
opens and closes by a press on it. call end for every begin.

Source: [`src/widgets/menu.mach`](../../../src/widgets/menu.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md), [`blit.widgets.popup`](popup.md).

| Type | | |
| :--- | :--- | :--- |
| [`Bar`](#bar) | `rec` | a menu bar between begin_bar and end_bar |
| [`Menu`](#menu) | `rec` | a menu between begin and end |
| [`Shortcut`](#shortcut) | `rec` | a key with exactly these modifiers, or none when key is 0 |

| Functions | |
| :--- | :--- |
| [`keys`](#keys) | a shortcut of key and mods, as keys('S', io.MOD_CTRL) |
| [`struck`](#struck) | whether the frame pressed a shortcut's key with exactly its modifiers |
| [`text_of`](#text_of) | write a shortcut as shown, such as "Ctrl+Shift+S" |
| [`begin_bar`](#begin_bar) | a bar across the frame holding menus side by side until end_bar |
| [`end_bar`](#end_bar) | close a bar begin_bar opened |
| [`begin`](#begin) | a menu under a bar header or a submenu inside another menu |
| [`end`](#end) | close a menu begin opened, whether it showed or not |
| [`begin_context`](#begin_context) | a menu opening at the pointer when rs takes a right press |
| [`begin_under`](#begin_under) | a menu hanging under the widget rs, opened and closed by a press on it, as a title bar item or a toolbar button opens one |
| [`item`](#item) | an item of a menu, drawn while the menu is open |
| [`separator`](#separator) | a rule between groups of items, in an open menu |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `Shortcut` | `Shortcut{key: 0, mods: 0}` | no shortcut |
| `SHORTCUT_TEXT` | `usize` | `32` | bytes a shortcut's shown text takes at most, the terminator included |

## Types

### Bar

```mach
pub rec Bar {
    id:   u64;
    rect: blit.core.geom.Rect;
}
```

a menu bar between begin_bar and end_bar

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | its id |
| `rect` | `blit.core.geom.Rect` | where it sits |

### Menu

```mach
pub rec Menu {
    id:    u64;
    open:  bool;
    popup: blit.widgets.popup.Popup;
}
```

a menu between begin and end

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | its id |
| `open` | `bool` | it shows this frame, so its items draw |
| `popup` | `blit.widgets.popup.Popup` | the popup it shows in while open |

### Shortcut

```mach
pub rec Shortcut {
    key:  u32;
    mods: u8;
}
```

a key with exactly these modifiers, or none when key is 0

| Field | Type | |
| :--- | :--- | :--- |
| `key` | `u32` | the key code |
| `mods` | `u8` | the io.MOD_* bits that must be held, and no others |

## Functions

### keys

```mach
pub fun keys(key: u32, mods: u8) Shortcut
```

a shortcut of key and mods, as keys('S', io.MOD_CTRL)

| Parameter | |
| :--- | :--- |
| `key` | the key code |
| `mods` | the io.MOD_* bits |
| **returns** | the shortcut |

### struck

```mach
pub fun struck(u: *blit.core.ui.Ui, sc: Shortcut) bool
```

whether the frame pressed a shortcut's key with exactly its modifiers

| Parameter | |
| :--- | :--- |
| `u` | the ui to read keys from |
| `sc` | the shortcut |
| **returns** | it was struck, never while a text widget takes typing |

### text_of

```mach
pub fun text_of(sc: Shortcut, buf: *[SHORTCUT_TEXT]u8) usize
```

write a shortcut as shown, such as "Ctrl+Shift+S"

| Parameter | |
| :--- | :--- |
| `sc` | the shortcut |
| `buf` | where the text goes |
| **returns** | its length, 0 for none |

### begin_bar

```mach
pub fun begin_bar(u: *blit.core.ui.Ui) Bar
```

a bar across the frame holding menus side by side until end_bar

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| **returns** | the bar, to pass to end_bar |

### end_bar

```mach
pub fun end_bar(u: *blit.core.ui.Ui, b: Bar)
```

close a bar begin_bar opened

| Parameter | |
| :--- | :--- |
| `u` | the ui it was drawn into |
| `b` | the bar begin_bar returned |

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, label: str) Menu
```

a menu under a bar header or a submenu inside another menu

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `label` | its header text, also its id key |
| **returns** | the menu, to pass to end |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, m: Menu)
```

close a menu begin opened, whether it showed or not

| Parameter | |
| :--- | :--- |
| `u` | the ui it was drawn into |
| `m` | the menu begin returned |

### begin_context

```mach
pub fun begin_context(u: *blit.core.ui.Ui, rs: blit.core.ui.Response) Menu
```

a menu opening at the pointer when rs takes a right press

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `rs` | the widget's response |
| **returns** | the menu, to pass to end |

### begin_under

```mach
pub fun begin_under(u: *blit.core.ui.Ui, rs: blit.core.ui.Response) Menu
```

a menu hanging under the widget rs, opened and closed by a press on it, as
a title bar item or a toolbar button opens one

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `rs` | the widget's response, closing the menu while its rect is empty |
| **returns** | the menu, to pass to end |

### item

```mach
pub fun item(u: *blit.core.ui.Ui, label: str, sc: Shortcut) blit.core.ui.Response
```

an item of a menu, drawn while the menu is open

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `label` | its text, also its id key |
| `sc` | its shortcut, NONE for none |
| **returns** | its response, clicked by the pointer, by enter or space while highlighted, or by its shortcut even while closed |

### separator

```mach
pub fun separator(u: *blit.core.ui.Ui)
```

a rule between groups of items, in an open menu

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |


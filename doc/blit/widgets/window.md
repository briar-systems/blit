[blit](../README.md) / [widgets](README.md) / **window**

# blit.widgets.window

windows: floating, moved by the title bar, resized from any edge, raised
by a press, collapsed to the title bar, or docked into a dock space

a floating window keeps a State in the store under its id, seeded from
Window.rect the first time and pinned, so it outlives frames the window is
closed in and saves with blit.widgets.persist. a double click on an edge
puts its axis back to the size Window.rect seeds, and one on a corner puts
both back. its title bar always stays
reachable on screen. the chevron or a double click on the title collapses
it, a pinned window stays above every unpinned one and a locked one neither
moves, resizes nor docks. draw the content only while the window is open,
and call end either way. Win.header is the title bar's response after the
window took its own drag and collapse, for a context menu, a double click
or a tooltip of the app's.

the title bar holds items: the collapse chevron at its left, then from its
right edge leftward a close button when the options carry an open flag, a
pin toggle bound to State.pinned when they ask for one, and the app's own
items in the order given. every item, built in or not, is an Item: an icon
or a short label, a tooltip, and either a button or a toggle of a flag. begin
writes each app item's response back into it, so the app reads its click,
or hangs a menu under it with menu.begin_under. items that do not fit beside
one unit of title, kept to drag the window by, hide with all after them.

a window fades by Window.fade, a per-frame amount, and by State.fade, one
kept with its place, each 0 for opaque to 1 for unseen, so the zeroed
options and state draw opaque. both multiply the opacity drawing already
has, so a window inside an outer draw.set_alpha fades with it.

the title bar is a drag source of KIND carrying the window's id, which a
dock space takes to dock the window. a docked window keeps a Docked under
its id: the dock writes where the window goes and the window writes what
its tab shows, so neither reaches into the other. while docked, begin draws
the window with no chrome into the rect its dock laid out, with the same
content code and ids as when it floats, and only while its tab is shown.

Source: [`src/widgets/window.mach`](../../../src/widgets/window.mach)

Uses types from [`blit.core.color`](../core/color.md), [`blit.core.geom`](../core/geom.md), [`blit.core.layer`](../core/layer.md), [`blit.core.ui`](../core/ui.md), [`blit.widgets.paint`](paint.md).

| Type | | |
| :--- | :--- | :--- |
| [`Docked`](#docked) | `rec` | where a dock holds a window, kept under the window's id while it is docked |
| [`Painter`](#painter) | `def` | draws a custom title bar icon into the mark r in the color c |
| [`Icon`](#icon) | `tag` | what a title bar item shows |
| [`Item`](#item) | `rec` | a title bar item: a button, or a toggle of a flag |
| [`Window`](#window) | `rec` | a window's options |
| [`Win`](#win) | `rec` | an open window |
| [`State`](#state) | `rec` | what a floating window keeps under its id, plain data that saves and loads |

| Functions | |
| :--- | :--- |
| [`stamp`](#stamp) | this frame's stamp for Docked's placed and drawn, never 0 |
| [`placed`](#placed) | whether a dock laid a docked window out this frame or the one before, so its rect is current |
| [`state_of`](#state_of) | the state of the window titled title under the current scope, to collapse, pin, lock or place it from code |
| [`forget`](#forget) | forget a window's state, so it opens at Window.rect again |
| [`float`](#float) | float a window again with its title bar under p |
| [`begin`](#begin) | open a window titled title, its id and kept rect keyed by the title |
| [`end`](#end) | close a window begin opened, resizing a floating one by its edges |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MIN_W` | `f32` | `120.0` | smallest size a resize leaves a window |
| `MIN_H` | `f32` | `64.0` |  |
| `KIND` | `str` | `"blit.window"` | the drag kind a window's title bar carries, its payload the window's id |
| `LABEL_MAX` | `usize` | `64` | longest tab label a docked window keeps, in bytes |

## Types

### Docked

```mach
pub rec Docked {
    id:       u64;
    node:     u64;
    rank:     f64;
    front:    bool;
    shut:     bool;
    placed:   u64;
    rect:     blit.core.geom.Rect;
    drawn:    u64;
    closable: bool;
    min:      blit.core.geom.Vec2;
    label:    [64]u8;
}
```

where a dock holds a window, kept under the window's id while it is docked

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the window's id |
| `node` | `u64` | the dock leaf it sits in, 0 while it floats |
| `rank` | `f64` | its place among the leaf's tabs, lowest first |
| `front` | `bool` | its tab is the leaf's shown one |
| `shut` | `bool` | its tab's close mark was clicked, for its next begin to clear open |
| `placed` | `u64` | the stamp its dock last laid it out in |
| `rect` | `blit.core.geom.Rect` | where it draws, below its leaf's tab bar |
| `drawn` | `u64` | the stamp it last drew in |
| `closable` | `bool` | its tab shows a close mark |
| `min` | `blit.core.geom.Vec2` | the least size its leaf may take |
| `label` | `[64]u8` | what its tab shows |

### Painter

```mach
pub def Painter: fun(*blit.core.ui.Ui, blit.core.geom.Rect, blit.core.color.Color)
```

draws a custom title bar icon into the mark r in the color c

### Icon

```mach
pub tag Icon: u8 {
    label: str;
    close;
    pin;
    chevron: blit.widgets.paint.Dir;
    custom:  Painter;
}
```

what a title bar item shows

| Case | Payload | |
| :--- | :--- | :--- |
| `label` | `str` | a short text, nothing when nil |
| `close` |  | a cross |
| `pin` |  | a push pin |
| `chevron` | `blit.widgets.paint.Dir` | an arrowhead pointing along the direction, as collapse and a menu opener show |
| `custom` | `Painter` | the app's own drawing, nothing when nil |

### Item

```mach
pub rec Item {
    key:  str;
    icon: Icon;
    tip:  str;
    on:   *bool;
    rs:   blit.core.ui.Response;
}
```

a title bar item: a button, or a toggle of a flag

| Field | Type | |
| :--- | :--- | :--- |
| `key` | `str` | its id key, unique among the window's items, those starting with # kept for blit's |
| `icon` | `Icon` | what it shows, a label as wide as its text and the rest a unit square |
| `tip` | `str` | its tooltip, or nil for none |
| `on` | `*bool` | the flag a click flips and that draws it lit, or nil for a button |
| `rs` | `blit.core.ui.Response` | its response this frame, written by begin, changed when it flipped on, zero while hidden |

### Window

```mach
pub rec Window {
    rect:  blit.core.geom.Rect;
    open:  *bool;
    fixed: bool;
    fade:  f32;
    pin:   bool;
    items: *Item;
    count: usize;
}
```

a window's options

| Field | Type | |
| :--- | :--- | :--- |
| `rect` | `blit.core.geom.Rect` | where it first opens, and the size a double click on an edge puts back |
| `open` | `*bool` | a flag the close button clears, or nil for no close button |
| `fixed` | `bool` | its edges do not resize it |
| `fade` | `f32` | how far its chrome and content fade this frame, 0 opaque to 1 unseen |
| `pin` | `bool` | its title bar shows a pin toggle bound to State.pinned |
| `items` | `*Item` | the app's title bar items, right to left after the built-in ones, or nil |
| `count` | `usize` | how many items there are |

### Win

```mach
pub rec Win {
    id:        u64;
    open:      bool;
    docked:    bool;
    collapsed: bool;
    rect:      blit.core.geom.Rect;
    body:      blit.core.geom.Rect;
    layer:     blit.core.layer.Layer;
    fixed:     bool;
    header:    blit.core.ui.Response;
    outer:     f32;
    seed:      blit.core.geom.Vec2;
}
```

an open window

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | its id |
| `open` | `bool` | its content draws this frame |
| `docked` | `bool` | it draws in its dock's rect |
| `collapsed` | `bool` | only its title bar draws this frame |
| `rect` | `blit.core.geom.Rect` | the whole window |
| `body` | `blit.core.geom.Rect` | below its title bar |
| `layer` | `blit.core.layer.Layer` | the layer it draws in |
| `fixed` | `bool` | its edges do not resize it |
| `header` | `blit.core.ui.Response` | the title bar's response, a drag past dnd.THRESHOLD never a click, zero while docked or closed |
| `outer` | `f32` | the opacity drawing had before begin, restored by end |
| `seed` | `blit.core.geom.Vec2` | the size Window.rect asks for, which a double click on an edge puts back |

### State

```mach
pub rec State {
    rect:      blit.core.geom.Rect;
    set:       bool;
    collapsed: bool;
    pinned:    bool;
    locked:    bool;
    fade:      f32;
}
```

what a floating window keeps under its id, plain data that saves and loads

| Field | Type | |
| :--- | :--- | :--- |
| `rect` | `blit.core.geom.Rect` | where it floats, title bar included |
| `set` | `bool` | rect holds, so Window.rect no longer seeds it |
| `collapsed` | `bool` | only its title bar shows |
| `pinned` | `bool` | it stays above every unpinned window |
| `locked` | `bool` | it neither moves, resizes nor docks |
| `fade` | `f32` | how far it fades, 0 opaque to 1 unseen, for an app to change at run time |

## Functions

### stamp

```mach
pub fun stamp(u: *blit.core.ui.Ui) u64
```

this frame's stamp for Docked's placed and drawn, never 0

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| **returns** | the stamp |

### placed

```mach
pub fun placed(u: *blit.core.ui.Ui, dk: *Docked) bool
```

whether a dock laid a docked window out this frame or the one before, so
its rect is current

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `dk` | the window's dock record |
| **returns** | true when its rect is current |

### state_of

```mach
pub fun state_of(u: *blit.core.ui.Ui, title: str) *State
```

the state of the window titled title under the current scope, to collapse,
pin, lock or place it from code

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `title` | the window's title |
| **returns** | its state |

### forget

```mach
pub fun forget(u: *blit.core.ui.Ui, title: str)
```

forget a window's state, so it opens at Window.rect again

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `title` | the window's title |

### float

```mach
pub fun float(u: *blit.core.ui.Ui, id: u64, p: blit.core.geom.Vec2, size: blit.core.geom.Vec2)
```

float a window again with its title bar under p

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `id` | the window's id |
| `p` | where its title bar goes |
| `size` | its size when it never floated |

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, title: str, w: Window) Win
```

open a window titled title, its id and kept rect keyed by the title

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `title` | its title |
| `w` | its options |
| **returns** | the window, to pass to end |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, win: Win)
```

close a window begin opened, resizing a floating one by its edges

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `win` | what begin returned |


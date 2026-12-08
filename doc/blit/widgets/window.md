[blit](../README.md) / [widgets](README.md) / **window**

# blit.widgets.window

windows: floating, moved by the title bar, resized from any edge, raised
by a press, collapsed to the title bar, or docked into a dock space

a floating window keeps a State in the store under its id, seeded from
Window.rect the first time and pinned, so it outlives frames the window is
closed in and saves with blit.widgets.persist. its title bar always stays
reachable on screen. the chevron or a double click on the title collapses
it, a pinned window stays above every unpinned one and a locked one neither
moves, resizes nor docks. a close button shows when the options carry an
open flag, and clears it. draw the content only while the window is open,
and call end either way.

the title bar is a drag source of KIND carrying the window's id, which a
dock space takes to dock the window. a docked window keeps a Docked under
its id: the dock writes where the window goes and the window writes what
its tab shows, so neither reaches into the other. while docked, begin draws
the window with no chrome into the rect its dock laid out, with the same
content code and ids as when it floats, and only while its tab is shown.

Source: [`src/widgets/window.mach`](../../../src/widgets/window.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.layer`](../core/layer.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Docked`](#docked) | `rec` | where a dock holds a window, kept under the window's id while it is docked |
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

### Window

```mach
pub rec Window {
    rect:  blit.core.geom.Rect;
    open:  *bool;
    fixed: bool;
}
```

a window's options

| Field | Type | |
| :--- | :--- | :--- |
| `rect` | `blit.core.geom.Rect` | where it first opens |
| `open` | `*bool` | a flag the close button clears, or nil for no close button |
| `fixed` | `bool` | its edges do not resize it |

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

### State

```mach
pub rec State {
    rect:      blit.core.geom.Rect;
    set:       bool;
    collapsed: bool;
    pinned:    bool;
    locked:    bool;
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


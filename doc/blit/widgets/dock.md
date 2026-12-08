[blit](../README.md) / [widgets](README.md) / **dock**

# blit.widgets.dock

docking: windows dock into a dock space, split it, stack as tabs and float
out again, with the layout kept in the state store

a dock space fills a rect with a tree of nodes. a split node divides its
rect between two children along an axis by a ratio, and a leaf is a tab
stack of windows. the tree lives in the state store, a Space under the
space's id and a Node under each node's id, and each docked window keeps a
window.Docked under its own id naming its leaf. every part is pinned, and
none of it outgrows a store entry however large the layout gets.

space(u, key, rect) draws a space once a frame: it lays the tree out, draws
a splitter between the two children of every split, a tab bar across the
top of every leaf, and tells each docked window where its body goes. the
windows draw themselves with window.begin as when they float, with the same
content code and ids, so their widgets' state carries over. draw the space
before its windows, or they draw one frame behind it. a leaf whose windows
are all closed or not drawn gives its room to its sibling, so closing a
window leaves no hole, and its place comes back when it opens again.

a splitter drags the ratio of its split, keeping each side at least the
least size of what it holds. a tab bar selects, reorders and closes its
windows, takes tabs dropped from other leaves' bars, and a tab released
away from every bar and zone floats its window again where it was released.

while a window's title bar (window.KIND) or a docked window's tab
(tabs.KIND) is dragged over a space, the space shows its drop zones: over
the leaf under the pointer a centre zone, docking as a tab, and four edge
zones, splitting the leaf, and near the space's outer edges four zones
splitting the whole space. the zone under the pointer previews where the
window would land, and releasing over it docks the window there. a floating
window released over a leaf's tab bar docks as a tab too. holding the
space's suppress modifiers (shift by default, see set_suppress) shows no
zones and docks nothing, so a window can be moved across a space freely.

a layout is built in code with root, split and add, typically once while
empty says the space holds nothing. a space can keep one leaf open for what
the app draws beneath it, its central node (see central): it stays laid out
at its share while it holds no window, where an ordinary leaf gives its room
away, and while empty it paints nothing and takes no input, so the app's
own pixels and claims show through. central_area says where it lies.

Source: [`src/widgets/dock.mach`](../../../src/widgets/dock.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Side`](#side) | `tag` | the side of a node a split puts its new leaf on |
| [`Space`](#space) | `rec` | what a dock space keeps in the store under its id |
| [`Node`](#node) | `rec` | what a node keeps in the store under its id |

| Functions | |
| :--- | :--- |
| [`root`](#root) | the root node of a dock space, made as an empty leaf when it has none |
| [`central`](#central) | the central node of a dock space, made from the root the first time it is asked for |
| [`central_area`](#central_area) | where a space's empty central node lies this frame, for the app to draw into |
| [`split`](#split) | split a node, making a new empty leaf on one side of it |
| [`add`](#add) | dock a window into a leaf as its last tab, shown |
| [`insert`](#insert) | dock a window into a leaf at index at among its tabs, shown |
| [`select`](#select) | bring a docked window to the front of its leaf, its tab shown |
| [`remove`](#remove) | float a docked window again, as it last floated |
| [`node_of`](#node_of) | the leaf a window is docked in |
| [`empty`](#empty) | whether a space holds no layout yet, no split and no window, as before a default layout is built |
| [`set_suppress`](#set_suppress) | choose the io.MOD_* bits that, held while dragging, keep a drag from docking |
| [`space`](#space-1) | draw a dock space filling rect, once a frame, before its windows |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `SHARE` | `f32` | `0.5` | the share of a leaf a window docked at one of its edges takes |
| `OUTER` | `f32` | `0.25` | the share of the whole space a window docked at one of its outer edges takes |
| `SUPPRESS` | `u8` | `1` | the modifiers that, held, keep a drag from docking, unless set_suppress says otherwise |

## Types

### Side

```mach
pub tag Side: u8 {
    left;
    right;
    top;
    bottom;
}
```

the side of a node a split puts its new leaf on

| Case | Payload | |
| :--- | :--- | :--- |
| `left` |  | before it along x |
| `right` |  | after it along x |
| `top` |  | before it along y |
| `bottom` |  | after it along y |

### Space

```mach
pub rec Space {
    root:     u64;
    central:  u64;
    next:     u64;
    suppress: u8;
    custom:   bool;
}
```

what a dock space keeps in the store under its id

| Field | Type | |
| :--- | :--- | :--- |
| `root` | `u64` | the root node, 0 before the first is made |
| `central` | `u64` | the central node, 0 while it has none |
| `next` | `u64` | node ids handed out so far |
| `suppress` | `u8` | the io.MOD_* bits that, held, keep a drag from docking |
| `custom` | `bool` | set_suppress chose them, else SUPPRESS applies |

### Node

```mach
pub rec Node {
    space:  u64;
    parent: u64;
    a:      u64;
    b:      u64;
    axis:   u8;
    ratio:  f32;
    front:  u64;
    live:   bool;
    open:   bool;
    laid:   u64;
    min:    blit.core.geom.Vec2;
    rect:   blit.core.geom.Rect;
    strip:  f32;
    bar:    u64;
}
```

what a node keeps in the store under its id

a leaf has no children. the rest is this frame's layout, written as the
space draws.

| Field | Type | |
| :--- | :--- | :--- |
| `space` | `u64` | the space it belongs to |
| `parent` | `u64` | its parent, 0 for the root |
| `a` | `u64` | its first child, 0 for a leaf |
| `b` | `u64` | its second child |
| `axis` | `u8` | a left of b along x, a above b along y |
| `ratio` | `f32` | a's share of the split |
| `front` | `u64` | a leaf's shown window, 0 for none |
| `live` | `bool` | it holds a window drawn this frame or the last, or is the open central node |
| `open` | `bool` | it is the central node and holds no live window |
| `laid` | `u64` | the stamp it was last laid out in |
| `min` | `blit.core.geom.Vec2` | least size it can take |
| `rect` | `blit.core.geom.Rect` | its rect |
| `strip` | `f32` | bottom of a leaf's tab bar, its top when it shows none |
| `bar` | `u64` | a leaf's tab bar id this frame |

## Functions

### root

```mach
pub fun root(u: *blit.core.ui.Ui, space: u64) u64
```

the root node of a dock space, made as an empty leaf when it has none

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `space` | the space's id |
| **returns** | the root's id |

### central

```mach
pub fun central(u: *blit.core.ui.Ui, space: u64) u64
```

the central node of a dock space, made from the root the first time it is
asked for

ask for it before splitting the root, and split it to dock panels around
it: it keeps its id through every split, so it stays the centre.

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `space` | the space's id |
| **returns** | its id, 0 when the space has none and its root is already split |

### central_area

```mach
pub fun central_area(u: *blit.core.ui.Ui, space: u64) opt[blit.core.geom.Rect]
```

where a space's empty central node lies this frame, for the app to draw into

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `space` | the space's id |
| **returns** | its rect, none while it holds a window or was not laid out |

### split

```mach
pub fun split(u: *blit.core.ui.Ui, id: u64, side: Side, share: f32) u64
```

split a node, making a new empty leaf on one side of it

the node keeps its id and everything it holds, and takes what the new leaf
leaves. a new split node takes its place in the tree, holding both.

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `id` | the node to split |
| `side` | the side the new leaf goes on |
| `share` | the new leaf's share of the node's rect, in (0, 1) |
| **returns** | the new leaf's id, 0 when id is no node |

### add

```mach
pub fun add(u: *blit.core.ui.Ui, leaf: u64, window_id: u64)
```

dock a window into a leaf as its last tab, shown

a window docked elsewhere moves, and the leaf it left collapses when it
held only it. a window is its title's id, ui.id(u, title).

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `leaf` | the leaf |
| `window_id` | the window |

### insert

```mach
pub fun insert(u: *blit.core.ui.Ui, leaf: u64, window_id: u64, at: usize)
```

dock a window into a leaf at index at among its tabs, shown

0 puts it first and an index past the last tab puts it last. a window
already in the leaf moves there.

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `leaf` | the leaf |
| `window_id` | the window |
| `at` | its index among the leaf's tabs |

### select

```mach
pub fun select(u: *blit.core.ui.Ui, window_id: u64)
```

bring a docked window to the front of its leaf, its tab shown

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `window_id` | the window |

### remove

```mach
pub fun remove(u: *blit.core.ui.Ui, window_id: u64)
```

float a docked window again, as it last floated

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `window_id` | the window |

### node_of

```mach
pub fun node_of(u: *blit.core.ui.Ui, window_id: u64) u64
```

the leaf a window is docked in

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `window_id` | the window |
| **returns** | its leaf, 0 while it floats |

### empty

```mach
pub fun empty(u: *blit.core.ui.Ui, space: u64) bool
```

whether a space holds no layout yet, no split and no window, as before a
default layout is built

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `space` | the space's id |
| **returns** | true when empty |

### set_suppress

```mach
pub fun set_suppress(u: *blit.core.ui.Ui, space: u64, mods: u8)
```

choose the io.MOD_* bits that, held while dragging, keep a drag from docking

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `space` | the space's id |
| `mods` | the modifier bits, 0 for none |

### space

```mach
pub fun space(u: *blit.core.ui.Ui, key: str, rect: blit.core.geom.Rect) u64
```

draw a dock space filling rect, once a frame, before its windows

it lays its tree out over the rect, draws its splitters, its tab bars and,
under a window being dragged, its drop zones, and places every window
docked in it for their window.begin calls this frame.

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `key` | the space's key in the current id scope |
| `rect` | the rect it fills |
| **returns** | the space's id, for root, central, empty and set_suppress |


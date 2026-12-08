[blit](../README.md) / [core](README.md) / **layer**

# blit.core.layer

floating layers: surfaces that paint and take input above what came before

a layer has an order tier, base \< window \< popup \< modal \< tooltip, and a
layer opened inside another never sits below it, so a popup in a modal
stays above the modal. windows keep a z that a press inside raises, pinned
ones above the rest, and other layers stack in the order they open. a layer
claims its whole rect, so the pointer over it never reaches what is
beneath, and reports a press outside it on frames after the first, for a
popup to close on.

Source: [`src/core/layer.mach`](../../../src/core/layer.mach)

Uses types from [`blit.core.geom`](geom.md), [`blit.core.ui`](ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Order`](#order) | `tag` | the tier a layer sits in |
| [`Layer`](#layer) | `rec` | an open layer |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a layer over r until end |
| [`raise`](#raise) | bring a window layer to the front of the window tier from its next begin |
| [`end`](#end) | close the layer, restoring the clip, layer and layout frames it opened over |
| [`floating`](#floating) | whether a layer is open, so the current draws float |

---

## Types

### Order

```mach
pub tag Order: u8 {
    base;
    window;
    pinned;
    popup;
    modal;
    tooltip;
}
```

the tier a layer sits in

| Case | Payload | |
| :--- | :--- | :--- |
| `base` |  | the frame's own surface |
| `window` |  | a floating window |
| `pinned` |  | a window above every unpinned one |
| `popup` |  | menus, selects and other popups |
| `modal` |  | a dialog that blocks what is beneath |
| `tooltip` |  | above everything |

### Layer

```mach
pub rec Layer {
    id:      u64;
    key:     u64;
    rect:    blit.core.geom.Rect;
    hovered: bool;
    outside: bool;
    fresh:   bool;
}
```

an open layer

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the layer's id |
| `key` | `u64` | the layer key its draws and claims carry |
| `rect` | `blit.core.geom.Rect` | the rect it claims |
| `hovered` | `bool` | the pointer is over it and nothing above it |
| `outside` | `bool` | a button went down outside it and anything above it |
| `fresh` | `bool` | this is the first frame it is shown |

## Functions

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, id: u64, o: Order, r: blit.core.geom.Rect) Layer
```

open a layer over r until end

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `id` | the layer's id |
| `o` | the tier it sits in |
| `r` | the rect it claims |
| **returns** | the open layer, for end |

### raise

```mach
pub fun raise(u: *blit.core.ui.Ui, id: u64)
```

bring a window layer to the front of the window tier from its next begin

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `id` | the window layer's id |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, l: Layer)
```

close the layer, restoring the clip, layer and layout frames it opened over

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `l` | the layer begin opened |

### floating

```mach
pub fun floating(u: *blit.core.ui.Ui) bool
```

whether a layer is open, so the current draws float

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| **returns** | a layer is open |


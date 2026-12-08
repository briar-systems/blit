[blit](../README.md) / [widgets](README.md) / **popup**

# blit.widgets.popup

a popup: a floating column of widgets anchored under a rect

a popup opens under its anchor, or above it when there is no room below,
at least as wide as the anchor and sized to its content as last measured.
a press outside it or escape closes it by clearing the caller's open flag.
draw the content only while the popup is open, and call end either way.

Source: [`src/widgets/popup.mach`](../../../src/widgets/popup.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.layer`](../core/layer.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Popup`](#popup) | `rec` | an open or closed popup, passed from begin to end |

| Functions | |
| :--- | :--- |
| [`place`](#place) | where a popup of size w x h goes under or above an anchor, kept on screen |
| [`begin`](#begin) | open a popup under anchor while @open holds |
| [`end`](#end) | close a popup, measuring its content for the next frame |

---

## Types

### Popup

```mach
pub rec Popup {
    id:    u64;
    open:  bool;
    rect:  blit.core.geom.Rect;
    layer: blit.core.layer.Layer;
}
```

an open or closed popup, passed from begin to end

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the popup's id |
| `open` | `bool` | shown this frame, so its content should be drawn |
| `rect` | `blit.core.geom.Rect` | where it sits on screen |
| `layer` | `blit.core.layer.Layer` | the layer it draws into |

## Functions

### place

```mach
pub fun place(u: *blit.core.ui.Ui, anchor: blit.core.geom.Rect, w: f32, h: f32) blit.core.geom.Rect
```

where a popup of size w x h goes under or above an anchor, kept on screen

| Parameter | |
| :--- | :--- |
| `u` | the ui whose screen bounds it |
| `anchor` | the rect it hangs from |
| `w` | the popup's width |
| `h` | the popup's height |
| **returns** | the popup's rect |

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, key: str, anchor: blit.core.geom.Rect, open: *bool) Popup
```

open a popup under anchor while @open holds

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the popup's id key |
| `anchor` | the rect it hangs from |
| `open` | the caller's open flag, cleared when the popup closes |
| **returns** | the popup, to pass to end |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, p: Popup)
```

close a popup, measuring its content for the next frame

| Parameter | |
| :--- | :--- |
| `u` | the ui it was drawn into |
| `p` | the popup begin returned |


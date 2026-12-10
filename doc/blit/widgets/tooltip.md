[blit](../README.md) / [widgets](README.md) / **tooltip**

# blit.widgets.tooltip

tooltips: text or custom content near the pointer once it rests on a widget

a tooltip waits until the pointer has rested on its widget for DELAY
seconds, asking the host to wake for it, then floats in the tooltip tier
beside the pointer, kept on screen and never under the pointer itself.

Source: [`src/widgets/tooltip.mach`](../../../src/widgets/tooltip.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.layer`](../core/layer.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Tip`](#tip) | `rec` | an open or closed custom tooltip, passed from begin to end |

| Functions | |
| :--- | :--- |
| [`due`](#due) | whether the pointer has rested on rs long enough to show its tooltip |
| [`begin`](#begin) | open custom tooltip content for the widget rs once due, as a padded column |
| [`end`](#end) | close a custom tooltip, measuring its content for the next frame |
| [`show`](#show) | show s beside the pointer once it rests on rs, returning whether it shows |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `DELAY` | `f64` | `ui.TIP_DELAY` | seconds the pointer rests before a tooltip shows |
| `WIDTH` | `f32` | `ui.TIP_WIDTH` | widest a text tooltip grows before it wraps |

## Types

### Tip

```mach
pub rec Tip {
    id:    u64;
    open:  bool;
    rect:  blit.core.geom.Rect;
    layer: blit.core.layer.Layer;
}
```

an open or closed custom tooltip, passed from begin to end

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the tooltip's id |
| `open` | `bool` | shown this frame, so its content should be drawn |
| `rect` | `blit.core.geom.Rect` | where it sits on screen |
| `layer` | `blit.core.layer.Layer` | the layer it draws into |

## Functions

### due

```mach
pub fun due(u: *blit.core.ui.Ui, rs: blit.core.ui.Response) bool
```

whether the pointer has rested on rs long enough to show its tooltip

| Parameter | |
| :--- | :--- |
| `u` | the ui the widget is in |
| `rs` | the widget's response |
| **returns** | the tooltip should show |

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, rs: blit.core.ui.Response) Tip
```

open custom tooltip content for the widget rs once due, as a padded column

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `rs` | the widget's response |
| **returns** | the tooltip, to pass to end |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, t: Tip)
```

close a custom tooltip, measuring its content for the next frame

| Parameter | |
| :--- | :--- |
| `u` | the ui it was drawn into |
| `t` | the tooltip begin returned |

### show

```mach
pub fun show(u: *blit.core.ui.Ui, rs: blit.core.ui.Response, s: str) bool
```

show s beside the pointer once it rests on rs, returning whether it shows

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `rs` | the widget's response |
| `s` | the text to show, wrapped at WIDTH |
| **returns** | the tooltip showed |


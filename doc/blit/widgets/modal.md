[blit](../README.md) / [widgets](README.md) / **modal**

# blit.widgets.modal

modal dialogs: a centred dialog over a scrim that blocks everything beneath

the scrim claims the whole screen in the modal tier, so nothing under it is
hovered, pressed or scrolled while the dialog's own widgets work as usual.
escape or the close button clears the caller's open flag. draw the content
only while the modal is open, and call end either way.

Source: [`src/widgets/modal.mach`](../../../src/widgets/modal.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.layer`](../core/layer.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Modal`](#modal) | `rec` | an open or closed dialog, passed from begin to end |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a dialog titled title while @open holds |
| [`end`](#end) | close a dialog, measuring its body for the next frame |
| [`confirm`](#confirm) | ask a question with n answers, escape or the close button picking the last |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MIN_W` | `f32` | `320.0` | narrowest a dialog is drawn |

## Types

### Modal

```mach
pub rec Modal {
    id:    u64;
    open:  bool;
    rect:  blit.core.geom.Rect;
    layer: blit.core.layer.Layer;
}
```

an open or closed dialog, passed from begin to end

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the dialog's id |
| `open` | `bool` | shown this frame, so its content should be drawn |
| `rect` | `blit.core.geom.Rect` | where it sits on screen, title bar included |
| `layer` | `blit.core.layer.Layer` | the layer it draws into |

## Functions

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, title: str, open: *bool) Modal
```

open a dialog titled title while @open holds

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `title` | the title, also its id key |
| `open` | the caller's open flag, cleared when the dialog closes |
| **returns** | the dialog, to pass to end |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, m: Modal)
```

close a dialog, measuring its body for the next frame

| Parameter | |
| :--- | :--- |
| `u` | the ui it was drawn into |
| `m` | the dialog begin returned |

### confirm

```mach
pub fun confirm(u: *blit.core.ui.Ui, key: str, title: str, message: str, labels: *str, n: usize) usize
```

ask a question with n answers, escape or the close button picking the last

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the dialog's id key |
| `title` | the dialog's title |
| `message` | the question |
| `labels` | the answer button labels |
| `n` | how many answers there are |
| **returns** | the index chosen, or n while undecided |


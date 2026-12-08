[blit](../README.md) / [widgets](README.md) / **panel**

# blit.widgets.panel

a padded surface holding a column of widgets

a panel takes the next rect of the flow, or the rect pinned with
layout.put, and fits its height to its content when that rect has none.
the height it fits to is last frame's, so content that grows settles in one
frame.

Source: [`src/widgets/panel.mach`](../../../src/widgets/panel.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Panel`](#panel) | `rec` | an open panel, handed back to end_panel |

| Functions | |
| :--- | :--- |
| [`begin_panel`](#begin_panel) | open a panel and a padded column inside it, closed with end_panel |
| [`end_panel`](#end_panel) | close a panel, keeping its content height for next frame |

---

## Types

### Panel

```mach
pub rec Panel {
    id:   u64;
    rect: blit.core.geom.Rect;
    fit:  bool;
}
```

an open panel, handed back to end_panel

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the panel's id |
| `rect` | `blit.core.geom.Rect` | the panel's outer rect |
| `fit` | `bool` | its height follows its content |

## Functions

### begin_panel

```mach
pub fun begin_panel(u: *blit.core.ui.Ui, key: str) Panel
```

open a panel and a padded column inside it, closed with end_panel

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the panel's id |
| **returns** | the open panel |

### end_panel

```mach
pub fun end_panel(u: *blit.core.ui.Ui, p: Panel)
```

close a panel, keeping its content height for next frame

| Parameter | |
| :--- | :--- |
| `u` | the ui the panel is in |
| `p` | the panel begin_panel opened |


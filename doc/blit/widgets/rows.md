[blit](../README.md) / [widgets](README.md) / **rows**

# blit.widgets.rows

rows: the kind lists, trees and tables are built on

a rows view is a viewport over count rows of one height that visits only
the rows inside it, so a million rows cost what the visible ones cost. the
offset is kept as f64 so rows far down stay exact. next pins each row's
rect in the layout, so a widget drawn after it lands in the row. select is
the shared single-selection model: it claims the row, highlights it, moves
the selection on click and, while the viewport holds the focus, on the
arrows, page keys, home and end, scrolling the selection into view.

Source: [`src/widgets/rows.mach`](../../../src/widgets/rows.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Rows`](#rows) | `rec` | an open rows view |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a view of count rows row_h tall in a viewport h tall, row_h 0 for the theme's row |
| [`next`](#next) | move to the next visible row, pinning its rect in the layout, false when none remain |
| [`reveal`](#reveal) | scroll so row i is inside the viewport, from the next frame |
| [`select`](#select) | claim the current row for the selection held in @selected, n or more for none |
| [`end`](#end) | close the view and draw its scroll bar |

---

## Types

### Rows

```mach
pub rec Rows {
    id:      u64;
    area:    blit.core.geom.Rect;
    view:    blit.core.geom.Rect;
    rect:    blit.core.geom.Rect;
    count:   usize;
    row_h:   f32;
    first:   usize;
    last:    usize;
    index:   usize;
    off:     f64;
    started: bool;
    focused: bool;
    step:    i64;
    jump:    u8;
    applied: bool;
}
```

an open rows view

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the view's id, the scope of its row ids |
| `area` | `blit.core.geom.Rect` | the viewport |
| `view` | `blit.core.geom.Rect` | the viewport less the scroll bar |
| `rect` | `blit.core.geom.Rect` | the current row's rect |
| `count` | `usize` | rows in all |
| `row_h` | `f32` | height of one row |
| `first` | `usize` | the first visible row |
| `last` | `usize` | one past the last visible row |
| `index` | `usize` | the current row |
| `off` | `f64` | the scroll offset |
| `started` | `bool` | whether next has run |
| `focused` | `bool` | the viewport holds the keyboard focus |
| `step` | `i64` | rows the keys moved the selection by this frame |
| `jump` | `u8` | 1 for home and 2 for end this frame, else 0 |
| `applied` | `bool` | whether select has applied the keys |

## Functions

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, key: str, count: usize, row_h: f32, h: blit.core.ui.Size) Rows
```

open a view of count rows row_h tall in a viewport h tall, row_h 0 for the theme's row

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the view's id |
| `count` | rows in all |
| `row_h` | height of one row, 0 for the theme's unit |
| `h` | the viewport's height |
| **returns** | the open view, before its first row |

### next

```mach
pub fun next(u: *blit.core.ui.Ui, r: *Rows) bool
```

move to the next visible row, pinning its rect in the layout, false when none remain

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view |
| **returns** | whether there is a row to draw |

### reveal

```mach
pub fun reveal(u: *blit.core.ui.Ui, r: *Rows, i: usize)
```

scroll so row i is inside the viewport, from the next frame

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view |
| `i` | the row to show |

### select

```mach
pub fun select(u: *blit.core.ui.Ui, r: *Rows, selected: *usize) blit.core.ui.Response
```

claim the current row for the selection held in @selected, n or more for none

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view, on the row to claim |
| `selected` | the selection |
| **returns** | the row's response, changed when the selection moved |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, r: *Rows)
```

close the view and draw its scroll bar

| Parameter | |
| :--- | :--- |
| `u` | the ui the view is in |
| `r` | the view |


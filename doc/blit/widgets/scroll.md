[blit](../README.md) / [widgets](README.md) / **scroll**

# blit.widgets.scroll

a viewport scrolling a column of content taller than it

the content's height is last frame's, so the bar settles a frame after the
content changes. the wheel scrolls the innermost scroller under the pointer
and the bar's thumb drags.

Source: [`src/widgets/scroll.mach`](../../../src/widgets/scroll.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Scroll`](#scroll) | `rec` | an open scroll area, handed back to end_scroll |

| Functions | |
| :--- | :--- |
| [`begin_scroll`](#begin_scroll) | scroll the content until end_scroll inside a viewport h logical pixels tall, or the rest of the frame for fill |
| [`end_scroll`](#end_scroll) | close a scroll area, taking the wheel and drawing its bar when the content overflows |
| [`scroll_by`](#scroll_by) | scroll a viewport by d logical pixels, as a list does to keep its selection shown |

---

## Types

### Scroll

```mach
pub rec Scroll {
    id:   u64;
    rect: blit.core.geom.Rect;
}
```

an open scroll area, handed back to end_scroll

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the area's id |
| `rect` | `blit.core.geom.Rect` | the viewport |

## Functions

### begin_scroll

```mach
pub fun begin_scroll(u: *blit.core.ui.Ui, key: str, h: blit.core.ui.Size) Scroll
```

scroll the content until end_scroll inside a viewport h logical pixels tall, or the rest of the frame for fill

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the area's id |
| `h` | the viewport's height |
| **returns** | the open scroll area |

### end_scroll

```mach
pub fun end_scroll(u: *blit.core.ui.Ui, s: Scroll)
```

close a scroll area, taking the wheel and drawing its bar when the content overflows

| Parameter | |
| :--- | :--- |
| `u` | the ui the area is in |
| `s` | the area begin_scroll opened |

### scroll_by

```mach
pub fun scroll_by(u: *blit.core.ui.Ui, s: Scroll, d: f32)
```

scroll a viewport by d logical pixels, as a list does to keep its selection shown

| Parameter | |
| :--- | :--- |
| `u` | the ui the area is in |
| `s` | the area to scroll |
| `d` | logical pixels to scroll, down when positive |


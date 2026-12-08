[blit](../README.md) / [widgets](README.md) / **canvas**

# blit.widgets.canvas

a rect of the flow with its input, for drawing a widget of your own

begin_canvas takes the next rect, claims it for clicks, drags and the
keyboard, clips drawing to it and scopes ids under it, so claims made inside
(markers on a minimap, handles in a viewer) sit above the canvas and keep
their own ids. any mouse button pressed on it is held by it until released,
so a drag that leaves the rect keeps reporting. the wheel is reported but not
taken: take it with ui.take_wheel(u, c.rect) when the canvas acts on it, so a
canvas that ignores it leaves an enclosing scroll area scrolling. a host
texture drawn into the rect wants rect.w * u.scale by rect.h * u.scale device
pixels.

Source: [`src/widgets/canvas.mach`](../../../src/widgets/canvas.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Canvas`](#canvas) | `rec` | what a canvas got this frame |

| Functions | |
| :--- | :--- |
| [`begin_canvas`](#begin_canvas) | take a w x h rect of the flow and its input, drawing clipped to it until end_canvas |
| [`end_canvas`](#end_canvas) | close a canvas, ending its clip and id scope |

---

## Types

### Canvas

```mach
pub rec Canvas {
    id:       u64;
    rect:     blit.core.geom.Rect;
    rs:       blit.core.ui.Response;
    inside:   bool;
    mouse:    blit.core.geom.Vec2;
    down:     u8;
    pressed:  u8;
    released: u8;
    delta:    blit.core.geom.Vec2;
    wheel:    blit.core.geom.Vec2;
}
```

what a canvas got this frame

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the canvas's id, the scope of ids claimed inside it |
| `rect` | `blit.core.geom.Rect` | where it sits, in logical pixels |
| `rs` | `blit.core.ui.Response` | the left button and keyboard response, as any control's |
| `inside` | `bool` | the pointer is over it, even over a claim made inside it |
| `mouse` | `blit.core.geom.Vec2` | the pointer from the rect's top left corner |
| `down` | `u8` | io.BUTTON_ bits pressed on the canvas and still held |
| `pressed` | `u8` | io.BUTTON_ bits pressed on the canvas this frame |
| `released` | `u8` | io.BUTTON_ bits it held that came up this frame |
| `delta` | `blit.core.geom.Vec2` | pointer motion this frame while it holds a button |
| `wheel` | `blit.core.geom.Vec2` | wheel motion over it, not taken |

## Functions

### begin_canvas

```mach
pub fun begin_canvas(u: *blit.core.ui.Ui, key: str, w: blit.core.ui.Size, h: blit.core.ui.Size) Canvas
```

take a w x h rect of the flow and its input, drawing clipped to it until end_canvas

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the canvas's id |
| `w` | the rect's width |
| `h` | the rect's height |
| **returns** | what the canvas got this frame |

### end_canvas

```mach
pub fun end_canvas(u: *blit.core.ui.Ui, c: Canvas)
```

close a canvas, ending its clip and id scope

| Parameter | |
| :--- | :--- |
| `u` | the ui the canvas is in |
| `c` | the canvas begin_canvas returned |


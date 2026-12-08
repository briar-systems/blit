[blit](../README.md) / [core](README.md) / **layout**

# blit.core.layout

layout: where the next widget goes

the ui keeps a stack of frames. a widget asks next for a rect of a size per
axis and the top frame places it and moves its pen. a size is px, fill to
take the rest or frac for a share of the frame. a fill names the least size
its content needs, so a frame knows both what its items covered and what
they need, and a container that fits its content (a popup, menu or tooltip)
sizes to the need. fill is greedy, so in a row it belongs last, and shares
split a row in proportion. row, column and grid open a frame inside the
current one over the space left and end advances the parent by what the
items used. an aligned row or column places its items at the start, centre
or end, from the length they took the frame before. put pins the next rect,
and size and width override the next widget's own sizes. a grid cell always
takes its column's full width.

Source: [`src/core/layout.mach`](../../../src/core/layout.mach)

Uses types from [`blit.core.geom`](geom.md), [`blit.core.ui`](ui.md).

| Functions | |
| :--- | :--- |
| [`px`](#px) | a fixed size |
| [`fill`](#fill) | the rest of the frame |
| [`fill_min`](#fill_min) | the rest of the frame, needing at least least logical pixels |
| [`frac`](#frac) | a share of the frame from 0 to 1, so frac(0.5) twice splits a row in two |
| [`next`](#next) | the rect for the next widget |
| [`put`](#put) | pin the rect the next widget takes, outside the flow |
| [`size`](#size) | override the next widget's own sizes |
| [`width`](#width) | override the next widget's own width, keeping its height |
| [`avail`](#avail) | the space left in the current frame |
| [`space`](#space) | leave d logical pixels of space along the current axis |
| [`push`](#push) | open a frame over r, as a container does over its content box |
| [`pop`](#pop) | close a frame opened by push |
| [`row`](#row) | place the items until end side by side |
| [`column`](#column) | place the items until end one under another |
| [`row_at`](#row_at) | a row with its items aligned along it and each shorter item aligned down it |
| [`column_at`](#column_at) | a column with its items aligned down it and each narrower item aligned across it |
| [`grid`](#grid) | place the items until end in cols equal columns, wrapping into rows |
| [`end`](#end) | close a row, column or grid and advance the parent past what it used |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `START` | `f32` | `0.0` | alignments along or across a frame |
| `CENTER` | `f32` | `0.5` |  |
| `END` | `f32` | `1.0` |  |

## Functions

### px

```mach
pub fun px(v: f32) blit.core.ui.Size
```

a fixed size

| Parameter | |
| :--- | :--- |
| `v` | logical pixels |
| **returns** | the size |

### fill

```mach
pub fun fill() blit.core.ui.Size
```

the rest of the frame

| Parameter | |
| :--- | :--- |
| **returns** | the size |

### fill_min

```mach
pub fun fill_min(least: f32) blit.core.ui.Size
```

the rest of the frame, needing at least least logical pixels

| Parameter | |
| :--- | :--- |
| `least` | the least its content needs |
| **returns** | the size |

### frac

```mach
pub fun frac(f: f32) blit.core.ui.Size
```

a share of the frame from 0 to 1, so frac(0.5) twice splits a row in two

| Parameter | |
| :--- | :--- |
| `f` | the share |
| **returns** | the size |

### next

```mach
pub fun next(u: *blit.core.ui.Ui, w: blit.core.ui.Size, h: blit.core.ui.Size) blit.core.geom.Rect
```

the rect for the next widget

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `w` | the widget's own width |
| `h` | the widget's own height |
| **returns** | where it goes |

### put

```mach
pub fun put(u: *blit.core.ui.Ui, r: blit.core.geom.Rect)
```

pin the rect the next widget takes, outside the flow

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `r` | the rect |

### size

```mach
pub fun size(u: *blit.core.ui.Ui, w: blit.core.ui.Size, h: blit.core.ui.Size)
```

override the next widget's own sizes

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `w` | the width to take |
| `h` | the height to take |

### width

```mach
pub fun width(u: *blit.core.ui.Ui, w: blit.core.ui.Size)
```

override the next widget's own width, keeping its height

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `w` | the width to take |

### avail

```mach
pub fun avail(u: *blit.core.ui.Ui) blit.core.geom.Rect
```

the space left in the current frame

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| **returns** | the rect from the pen to the frame's end |

### space

```mach
pub fun space(u: *blit.core.ui.Ui, d: f32)
```

leave d logical pixels of space along the current axis

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `d` | the space |

### push

```mach
pub fun push(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, axis: blit.core.ui.Axis, gap: f32)
```

open a frame over r, as a container does over its content box

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `r` | the content box |
| `axis` | the direction items advance in |
| `gap` | space between items |

### pop

```mach
pub fun pop(u: *blit.core.ui.Ui) blit.core.ui.Extent
```

close a frame opened by push

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| **returns** | what its items covered and need |

### row

```mach
pub fun row(u: *blit.core.ui.Ui)
```

place the items until end side by side

| Parameter | |
| :--- | :--- |
| `u` | the ui |

### column

```mach
pub fun column(u: *blit.core.ui.Ui)
```

place the items until end one under another

| Parameter | |
| :--- | :--- |
| `u` | the ui |

### row_at

```mach
pub fun row_at(u: *blit.core.ui.Ui, along: f32, across: f32)
```

a row with its items aligned along it and each shorter item aligned down it

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `along` | START, CENTER or END along the row |
| `across` | START, CENTER or END down it |

### column_at

```mach
pub fun column_at(u: *blit.core.ui.Ui, along: f32, across: f32)
```

a column with its items aligned down it and each narrower item aligned across it

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `along` | START, CENTER or END down the column |
| `across` | START, CENTER or END across it |

### grid

```mach
pub fun grid(u: *blit.core.ui.Ui, cols: u32)
```

place the items until end in cols equal columns, wrapping into rows

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `cols` | the column count, 0 taken as 1 |

### end

```mach
pub fun end(u: *blit.core.ui.Ui)
```

close a row, column or grid and advance the parent past what it used

| Parameter | |
| :--- | :--- |
| `u` | the ui |

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `Size` | `tag` | [`blit.core.ui.Size`](ui.md#size) | a size a widget asks the layout for along one axis |
| `Axis` | `tag` | [`blit.core.ui.Axis`](ui.md#axis) | the direction a layout frame places items in |
| `Frame` | `rec` | [`blit.core.ui.Frame`](ui.md#frame) | one level of layout: a content box and a pen moving through it |
| `Extent` | `rec` | [`blit.core.ui.Extent`](ui.md#extent) | what a closed frame's items took |


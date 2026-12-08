[blit](../README.md) / [widgets](README.md) / **plot**

# blit.widgets.plot

plots: axes with marks drawn from series over the caller's own data

a series reads its points through an accessor over the caller's data, so
any layout plots with no copy. begin draws the axes, ticks and grid and
clips the marks to the data area. an axis whose lo equals its hi fits the
data the marks reported last frame, settling in one frame. end shows
the point nearest the pointer and a legend of the labelled series.

Source: [`src/widgets/plot.mach`](../../../src/widgets/plot.mach)

Uses types from [`blit.core.color`](../core/color.md), [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Series`](#series) | `rec` | points the caller holds, read through at(self, i) for i below n |
| [`Axes`](#axes) | `rec` | the ranges shown, an axis fitting the data where lo equals hi |
| [`Plot`](#plot) | `rec` | an open plot: its rects, the ranges shown and what the marks reported |

| Functions | |
| :--- | :--- |
| [`f32s`](#f32s) | a series of n values at x = 0, 1, 2 and on |
| [`points`](#points) | a series of n points |
| [`to_screen`](#to_screen) | the screen point of a data point in an open plot |
| [`begin`](#begin) | open a plot across the frame h tall and draw its axes |
| [`line`](#line) | a line through the series' points |
| [`area`](#area) | a line with the area under it down to zero filled |
| [`bars`](#bars) | a bar from zero to each point, sized to the spacing of the points |
| [`scatter`](#scatter) | a dot at each point |
| [`end`](#end) | close a plot, showing the nearest point and the legend |
| [`sparkline`](#sparkline) | a bare line of n values across the frame h tall, scaled to their range |

---

## Types

### Series

```mach
pub rec Series {
    self:  ptr;
    n:     usize;
    at:    fun(ptr, usize) blit.core.geom.Vec2;
    label: str;
    color: blit.core.color.Color;
}
```

points the caller holds, read through at(self, i) for i below n

| Field | Type | |
| :--- | :--- | :--- |
| `self` | `ptr` | the caller's data |
| `n` | `usize` | how many points |
| `at` | `fun(ptr, usize) blit.core.geom.Vec2` | the point at an index |
| `label` | `str` | the name in the legend, or nil for none |
| `color` | `blit.core.color.Color` | the mark's color, or zero alpha for the theme's series color by draw order |

### Axes

```mach
pub rec Axes {
    x_lo: f32;
    x_hi: f32;
    y_lo: f32;
    y_hi: f32;
    grid: bool;
}
```

the ranges shown, an axis fitting the data where lo equals hi

| Field | Type | |
| :--- | :--- | :--- |
| `x_lo` | `f32` | the left of the x range |
| `x_hi` | `f32` | the right of the x range |
| `y_lo` | `f32` | the bottom of the y range |
| `y_hi` | `f32` | the top of the y range |
| `grid` | `bool` | draw grid lines at the ticks |

### Plot

```mach
pub rec Plot {
    id:       u64;
    rect:     blit.core.geom.Rect;
    area:     blit.core.geom.Rect;
    x0:       f32;
    x1:       f32;
    y0:       f32;
    y1:       f32;
    xs:       f32;
    ys:       f32;
    count:    usize;
    lo:       blit.core.geom.Vec2;
    hi:       blit.core.geom.Vec2;
    seen:     bool;
    hovered:  bool;
    has:      bool;
    near:     f32;
    near_at:  blit.core.geom.Vec2;
    near_val: blit.core.geom.Vec2;
    near_c:   blit.core.color.Color;
    legend:   [8]Entry;
    nlegend:  usize;
    rs:       blit.core.ui.Response;
}
```

an open plot: its rects, the ranges shown and what the marks reported

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the plot's id |
| `rect` | `blit.core.geom.Rect` | the whole plot, labels included |
| `area` | `blit.core.geom.Rect` | the data area the marks clip to |
| `x0` | `f32` | the left of the x range shown |
| `x1` | `f32` | the right of the x range shown |
| `y0` | `f32` | the bottom of the y range shown |
| `y1` | `f32` | the top of the y range shown |
| `xs` | `f32` | the x tick step |
| `ys` | `f32` | the y tick step |
| `count` | `usize` | series marked so far |
| `lo` | `blit.core.geom.Vec2` | the least point the marks reported |
| `hi` | `blit.core.geom.Vec2` | the greatest point the marks reported |
| `seen` | `bool` | the marks reported any point |
| `hovered` | `bool` | the pointer is over the data area |
| `has` | `bool` | a nearest point was found |
| `near` | `f32` | its distance to the pointer, squared with y weighted down |
| `near_at` | `blit.core.geom.Vec2` | its screen position |
| `near_val` | `blit.core.geom.Vec2` | its data value |
| `near_c` | `blit.core.color.Color` | its series' color |
| `legend` | `[8]Entry` | the labelled series |
| `nlegend` | `usize` | how many legend lines |
| `rs` | `blit.core.ui.Response` | the data area's response |

## Functions

### f32s

```mach
pub fun f32s(xs: *f32, n: usize) Series
```

a series of n values at x = 0, 1, 2 and on

| Parameter | |
| :--- | :--- |
| `xs` | the values |
| `n` | how many |
| **returns** | the series, unlabelled in the theme's color |

### points

```mach
pub fun points(ps: *blit.core.geom.Vec2, n: usize) Series
```

a series of n points

| Parameter | |
| :--- | :--- |
| `ps` | the points |
| `n` | how many |
| **returns** | the series, unlabelled in the theme's color |

### to_screen

```mach
pub fun to_screen(p: *Plot, v: blit.core.geom.Vec2) blit.core.geom.Vec2
```

the screen point of a data point in an open plot

| Parameter | |
| :--- | :--- |
| `p` | the plot |
| `v` | the data point |
| **returns** | where it lands on screen |

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, key: str, h: blit.core.ui.Size, axes: Axes) Plot
```

open a plot across the frame h tall and draw its axes. marks follow, then end

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the plot's id |
| `h` | the plot's height |
| `axes` | the ranges and grid |
| **returns** | the open plot, clipped to its data area |

### line

```mach
pub fun line(u: *blit.core.ui.Ui, p: *Plot, s: Series)
```

a line through the series' points

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `p` | the open plot |
| `s` | the series |

### area

```mach
pub fun area(u: *blit.core.ui.Ui, p: *Plot, s: Series)
```

a line with the area under it down to zero filled

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `p` | the open plot |
| `s` | the series |

### bars

```mach
pub fun bars(u: *blit.core.ui.Ui, p: *Plot, s: Series)
```

a bar from zero to each point, sized to the spacing of the points

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `p` | the open plot |
| `s` | the series |

### scatter

```mach
pub fun scatter(u: *blit.core.ui.Ui, p: *Plot, s: Series)
```

a dot at each point

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `p` | the open plot |
| `s` | the series |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, p: *Plot) blit.core.ui.Response
```

close a plot, showing the nearest point and the legend

| Parameter | |
| :--- | :--- |
| `u` | the ui the plot is in |
| `p` | the open plot |
| **returns** | the data area's response |

### sparkline

```mach
pub fun sparkline(u: *blit.core.ui.Ui, xs: *f32, n: usize, h: f32) blit.core.ui.Response
```

a bare line of n values across the frame h tall, scaled to their range

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `xs` | the values, their address also the line's id |
| `n` | how many |
| `h` | the line's height |
| **returns** | the line's response this frame |


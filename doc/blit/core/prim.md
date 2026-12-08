[blit](../README.md) / [core](README.md) / **prim**

# blit.core.prim

primitives: what a draw list records, one tagged record per kind of shape

a primitive is final. its coordinates are device pixels, its colors are
premultiplied rgba8, and nothing from the list it came from is needed to draw
it. data whose length varies lives in side buffers the list owns, points,
quads and contours, and a primitive names a range of one. primitives sharing a
layer and a clip form a span, and a host walks the spans in order, then each
span's primitives. blit.core.expand is the stock backend, turning them into
triangles, and a host may draw them in its own shaders instead.

a new kind is a record here, a case in Prim, a recording call in draw and a
case in every backend.

Source: [`src/core/prim.mach`](../../../src/core/prim.mach)

Uses types from [`blit.core.color`](color.md), [`blit.core.geom`](geom.md), [`blit.core.tess`](tess.md).

| Type | | |
| :--- | :--- | :--- |
| [`Rect`](#rect) | `rec` | a solid axis-aligned rect on whole device pixels, unfeathered |
| [`Round`](#round) | `rec` | a filled rect with rounded corners and a feathered edge |
| [`Border`](#border) | `rec` | the outline of a rect with rounded or square corners, w wide and inside r |
| [`Gradient`](#gradient) | `rec` | a rect with rounded or square corners shaded along a line, c0 at a to c1 at b |
| [`Shadow`](#shadow) | `rec` | a soft shadow under a rounded rect, reaching spread past it and fading out |
| [`Image`](#image) | `rec` | a host texture drawn into a rect, unfeathered |
| [`Quad`](#quad) | `rec` | one textured quad of a run, as a glyph is drawn |
| [`Quads`](#quads) | `rec` | a run of quads sampling one atlas page in one color, the glyphs of a line |
| [`Triangle`](#triangle) | `rec` | a filled triangle with a feathered edge |
| [`Polyline`](#polyline) | `rec` | a line through points with round joins and feathered ends, w wide |
| [`Trace`](#trace) | `rec` | a thin line through points, each segment a feathered quad and the joins open |
| [`Area`](#area) | `rec` | the area between a polyline whose x never decreases and a horizontal line |
| [`Polygon`](#polygon) | `rec` | a filled convex polygon with a feathered edge |
| [`Circle`](#circle) | `rec` | a filled circle with a feathered edge |
| [`Ring`](#ring) | `rec` | the outline of a circle, w wide and inside its radius |
| [`Arc`](#arc) | `rec` | an arc of a circle stroked w wide with feathered ends |
| [`Contour`](#contour) | `rec` | one contour of a flattened path, a range of the list's points |
| [`Fill`](#fill) | `rec` | a flattened path filled by the nonzero rule, with a feathered edge |
| [`Stroke`](#stroke) | `rec` | a flattened path stroked w wide, with round joins and feathered open ends |
| [`Prim`](#prim) | `tag` | one primitive, a case per kind |
| [`Span`](#span) | `rec` | a run of primitives drawn on one layer under one clip, in recording order |

---

## Types

### Rect

```mach
pub rec Rect {
    r: blit.core.geom.Rect;
    c: blit.core.color.Rgba8;
}
```

a solid axis-aligned rect on whole device pixels, unfeathered

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `blit.core.geom.Rect` | the rect, its edges on whole device pixels |
| `c` | `blit.core.color.Rgba8` | the color |

### Round

```mach
pub rec Round {
    r: blit.core.geom.Rect;
    q: blit.core.geom.Radii;
    c: blit.core.color.Rgba8;
}
```

a filled rect with rounded corners and a feathered edge

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `blit.core.geom.Rect` | the rect |
| `q` | `blit.core.geom.Radii` | the corner radii, fitted to r, at least one positive |
| `c` | `blit.core.color.Rgba8` | the color |

### Border

```mach
pub rec Border {
    r: blit.core.geom.Rect;
    q: blit.core.geom.Radii;
    w: f32;
    c: blit.core.color.Rgba8;
}
```

the outline of a rect with rounded or square corners, w wide and inside r

the stock backend draws a square border thinner than half of r as four rects
on whole device pixels, and any other as a feathered stroke along a line half
a width in.

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `blit.core.geom.Rect` | the outer rect |
| `q` | `blit.core.geom.Radii` | the outer corner radii, fitted to r |
| `w` | `f32` | the width |
| `c` | `blit.core.color.Rgba8` | the color |

### Gradient

```mach
pub rec Gradient {
    r:  blit.core.geom.Rect;
    q:  blit.core.geom.Radii;
    a:  blit.core.geom.Vec2;
    b:  blit.core.geom.Vec2;
    c0: blit.core.color.Rgba8;
    c1: blit.core.color.Rgba8;
}
```

a rect with rounded or square corners shaded along a line, c0 at a to c1 at b

the shade is clamped beyond either end, and coincident ends give c1
throughout. square corners put r on whole device pixels, unfeathered, and
rounded ones feather the edge as round does.

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `blit.core.geom.Rect` | the rect |
| `q` | `blit.core.geom.Radii` | the corner radii, fitted to r, all zero for square corners |
| `a` | `blit.core.geom.Vec2` | where the shade is c0 |
| `b` | `blit.core.geom.Vec2` | where the shade is c1 |
| `c0` | `blit.core.color.Rgba8` | the color at a |
| `c1` | `blit.core.color.Rgba8` | the color at b |

### Shadow

```mach
pub rec Shadow {
    r:      blit.core.geom.Rect;
    radius: f32;
    spread: f32;
    c:      blit.core.color.Rgba8;
}
```

a soft shadow under a rounded rect, reaching spread past it and fading out

the stock backend stacks up to six rounded rects from spread / 2 inside r to
spread / 2 outside it, each a share of c.

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `blit.core.geom.Rect` | the rect casting it |
| `radius` | `f32` | the rect's corner radius |
| `spread` | `f32` | how far the shadow reaches across its edge |
| `c` | `blit.core.color.Rgba8` | the shadow's color at full strength |

### Image

```mach
pub rec Image {
    tex: u64;
    r:   blit.core.geom.Rect;
    uv:  blit.core.geom.Rect;
    c:   blit.core.color.Rgba8;
}
```

a host texture drawn into a rect, unfeathered

| Field | Type | |
| :--- | :--- | :--- |
| `tex` | `u64` | the host texture handle |
| `r` | `blit.core.geom.Rect` | the rect |
| `uv` | `blit.core.geom.Rect` | the part of the texture sampled, 0 to 1 |
| `c` | `blit.core.color.Rgba8` | the tint |

### Quad

```mach
pub rec Quad {
    x0: f32;
    y0: f32;
    x1: f32;
    y1: f32;
    tl: blit.core.tess.Uv;
    br: blit.core.tess.Uv;
}
```

one textured quad of a run, as a glyph is drawn

| Field | Type | |
| :--- | :--- | :--- |
| `x0` | `f32` | left |
| `y0` | `f32` | top |
| `x1` | `f32` | right |
| `y1` | `f32` | bottom |
| `tl` | `blit.core.tess.Uv` | the top-left uv, packed |
| `br` | `blit.core.tess.Uv` | the bottom-right uv, packed |

### Quads

```mach
pub rec Quads {
    page:  u32;
    first: u32;
    count: u32;
    c:     blit.core.color.Rgba8;
}
```

a run of quads sampling one atlas page in one color, the glyphs of a line

a run crossing atlas pages records one of these a page.

| Field | Type | |
| :--- | :--- | :--- |
| `page` | `u32` | the atlas page |
| `first` | `u32` | the first quad, in the list's quads |
| `count` | `u32` | the number of quads |
| `c` | `blit.core.color.Rgba8` | the color every texel is multiplied by |

### Triangle

```mach
pub rec Triangle {
    a: blit.core.geom.Vec2;
    b: blit.core.geom.Vec2;
    d: blit.core.geom.Vec2;
    c: blit.core.color.Rgba8;
}
```

a filled triangle with a feathered edge

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `blit.core.geom.Vec2` | the first corner |
| `b` | `blit.core.geom.Vec2` | the second corner |
| `d` | `blit.core.geom.Vec2` | the third corner |
| `c` | `blit.core.color.Rgba8` | the color |

### Polyline

```mach
pub rec Polyline {
    first:  u32;
    n:      u32;
    closed: bool;
    w:      f32;
    c:      blit.core.color.Rgba8;
}
```

a line through points with round joins and feathered ends, w wide

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first point, in the list's points |
| `n` | `u32` | the number of points, at least 2 |
| `closed` | `bool` | the last point joins back to the first |
| `w` | `f32` | the width |
| `c` | `blit.core.color.Rgba8` | the color |

### Trace

```mach
pub rec Trace {
    first: u32;
    n:     u32;
    w:     f32;
    c:     blit.core.color.Rgba8;
}
```

a thin line through points, each segment a feathered quad and the joins open

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first point, in the list's points |
| `n` | `u32` | the number of points, at least 2 |
| `w` | `f32` | the width, a core w - 1 wide and a pixel of fade either side |
| `c` | `blit.core.color.Rgba8` | the color |

### Area

```mach
pub rec Area {
    first: u32;
    n:     u32;
    base:  f32;
    c:     blit.core.color.Rgba8;
}
```

the area between a polyline whose x never decreases and a horizontal line

the sloped edge is unfeathered, for a polyline stroked over it.

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first point, in the list's points, left to right |
| `n` | `u32` | the number of points, at least 2 |
| `base` | `f32` | the line's y, on a whole device pixel |
| `c` | `blit.core.color.Rgba8` | the color |

### Polygon

```mach
pub rec Polygon {
    first: u32;
    n:     u32;
    c:     blit.core.color.Rgba8;
}
```

a filled convex polygon with a feathered edge

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first point, in the list's points |
| `n` | `u32` | the number of points, at least 3 |
| `c` | `blit.core.color.Rgba8` | the color |

### Circle

```mach
pub rec Circle {
    o: blit.core.geom.Vec2;
    r: f32;
    c: blit.core.color.Rgba8;
}
```

a filled circle with a feathered edge

| Field | Type | |
| :--- | :--- | :--- |
| `o` | `blit.core.geom.Vec2` | the centre |
| `r` | `f32` | the radius |
| `c` | `blit.core.color.Rgba8` | the color |

### Ring

```mach
pub rec Ring {
    o: blit.core.geom.Vec2;
    r: f32;
    w: f32;
    c: blit.core.color.Rgba8;
}
```

the outline of a circle, w wide and inside its radius

| Field | Type | |
| :--- | :--- | :--- |
| `o` | `blit.core.geom.Vec2` | the centre |
| `r` | `f32` | the outer radius, more than w / 2 |
| `w` | `f32` | the width |
| `c` | `blit.core.color.Rgba8` | the color |

### Arc

```mach
pub rec Arc {
    o:  blit.core.geom.Vec2;
    r:  f32;
    a0: f32;
    a1: f32;
    w:  f32;
    c:  blit.core.color.Rgba8;
}
```

an arc of a circle stroked w wide with feathered ends

angles are radians from +x, clockwise on screen since y runs down.

| Field | Type | |
| :--- | :--- | :--- |
| `o` | `blit.core.geom.Vec2` | the centre |
| `r` | `f32` | the radius of the arc's middle line |
| `a0` | `f32` | the start angle |
| `a1` | `f32` | the end angle |
| `w` | `f32` | the width |
| `c` | `blit.core.color.Rgba8` | the color |

### Contour

```mach
pub rec Contour {
    first:  u32;
    n:      u32;
    closed: bool;
}
```

one contour of a flattened path, a range of the list's points

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first point, in the list's points |
| `n` | `u32` | the number of points |
| `closed` | `bool` | the last point joins back to the first |

### Fill

```mach
pub rec Fill {
    first: u32;
    count: u32;
    c:     blit.core.color.Rgba8;
}
```

a flattened path filled by the nonzero rule, with a feathered edge

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first contour, in the list's contours |
| `count` | `u32` | the number of contours |
| `c` | `blit.core.color.Rgba8` | the color |

### Stroke

```mach
pub rec Stroke {
    first: u32;
    count: u32;
    w:     f32;
    c:     blit.core.color.Rgba8;
}
```

a flattened path stroked w wide, with round joins and feathered open ends

| Field | Type | |
| :--- | :--- | :--- |
| `first` | `u32` | the first contour, in the list's contours |
| `count` | `u32` | the number of contours |
| `w` | `f32` | the width |
| `c` | `blit.core.color.Rgba8` | the color |

### Prim

```mach
pub tag Prim: u8 {
    rect:     Rect;
    round:    Round;
    border:   Border;
    gradient: Gradient;
    shadow:   Shadow;
    image:    Image;
    quads:    Quads;
    triangle: Triangle;
    polyline: Polyline;
    trace:    Trace;
    area:     Area;
    polygon:  Polygon;
    circle:   Circle;
    ring:     Ring;
    arc:      Arc;
    fill:     Fill;
    stroke:   Stroke;
}
```

one primitive, a case per kind

| Case | Payload | |
| :--- | :--- | :--- |
| `rect` | `Rect` | a pixel-snapped solid rect |
| `round` | `Round` | a feathered rounded rect |
| `border` | `Border` | the outline of a rect |
| `gradient` | `Gradient` | a rect shaded along a line |
| `shadow` | `Shadow` | a soft shadow under a rect |
| `image` | `Image` | a host texture in a rect |
| `quads` | `Quads` | a run of atlas quads, glyphs or texels |
| `triangle` | `Triangle` | a filled triangle |
| `polyline` | `Polyline` | a joined line through points |
| `trace` | `Trace` | a thin line through points |
| `area` | `Area` | the area under a polyline |
| `polygon` | `Polygon` | a filled convex polygon |
| `circle` | `Circle` | a filled circle |
| `ring` | `Ring` | the outline of a circle |
| `arc` | `Arc` | a stroked arc |
| `fill` | `Fill` | a filled path |
| `stroke` | `Stroke` | a stroked path |

### Span

```mach
pub rec Span {
    layer: u64;
    clip:  blit.core.geom.Rect;
    first: u32;
    count: u32;
}
```

a run of primitives drawn on one layer under one clip, in recording order

| Field | Type | |
| :--- | :--- | :--- |
| `layer` | `u64` | the layer key the list orders spans by |
| `clip` | `blit.core.geom.Rect` | the clip rect |
| `first` | `u32` | the first primitive, in the list's primitives |
| `count` | `u32` | the number of primitives |


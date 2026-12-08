[blit](../README.md) / [core](README.md) / **draw**

# blit.core.draw

the draw list: shapes, glyphs and images recorded as primitives in spans

every call takes logical pixels, culls against the clip, scales to device
pixels, fades by the list's opacity and records one primitive (see
blit.core.prim) whose colors are premultiplied. variable data goes to side
buffers the list owns: points, quads and the contours of flattened paths.
primitives sharing a layer key and a clip form a span. finish orders spans by
layer, keeping call order within one, so a floating surface paints above what
was drawn before it whatever the call order. blit.core.expand turns a
finished list into triangles, and a host may draw the primitives itself.

Source: [`src/core/draw.mach`](../../../src/core/draw.mach)

Uses types from [`blit.core.color`](color.md), [`blit.core.geom`](geom.md), [`blit.core.path`](path.md), [`blit.core.prim`](prim.md), [`blit.core.tess`](tess.md).

| Type | | |
| :--- | :--- | :--- |
| [`List`](#list) | `rec` | a frame's primitives, the side buffers they read and the spans they form |
| [`Run`](#run) | `rec` | a run of atlas quads in one color, as the glyphs of a line, set up once |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up an empty list |
| [`free`](#free) | release a list's buffers, carrying on past a refusal |
| [`begin`](#begin) | empty the list for a frame over a logical screen at a device scale |
| [`finish`](#finish) | close the last span and order every span by layer, keeping call order within one |
| [`spans`](#spans) | the spans of the frame, in draw order once finished |
| [`span_count`](#span_count) | the number of spans in the frame |
| [`prims`](#prims) | the primitives of the frame in call order, which spans index |
| [`prim_count`](#prim_count) | the number of primitives in the frame |
| [`points`](#points) | the points that point and path primitives index, in device pixels |
| [`point_count`](#point_count) | the number of points in the frame |
| [`quads`](#quads) | the quads that quads primitives index, in device pixels |
| [`quad_count`](#quad_count) | the number of quads in the frame |
| [`contours`](#contours) | the contours that path primitives index |
| [`contour_count`](#contour_count) | the number of contours in the frame |
| [`set_layer`](#set_layer) | the layer key spans drawn from here on carry |
| [`layer`](#layer) | the layer key spans drawn now carry |
| [`set_alpha`](#set_alpha) | set the opacity every later call is multiplied by |
| [`clip`](#clip) | the current clip rect in logical pixels |
| [`push_clip`](#push_clip) | clip later calls to r within the current clip |
| [`pop_clip`](#pop_clip) | restore the clip the last push_clip saved |
| [`set_clip`](#set_clip) | replace the clip outright, as a floating layer does to escape its parent's |
| [`rect`](#rect) | a solid axis-aligned rect, unfeathered |
| [`texel`](#texel) | a rect of an atlas page in device pixels, as glyphs are drawn |
| [`run`](#run-1) | start a run of up to n atlas quads inside box |
| [`run_quad`](#run_quad) | one quad of a run sampling an atlas page, in device pixels |
| [`image`](#image) | a host texture drawn into r, sampling uv (0..1), tinted by c |
| [`round`](#round) | a filled rect with rounded corners, antialiased |
| [`gradient`](#gradient) | a rounded rect shaded from c0 at logical point a to c1 at logical point b |
| [`stroke`](#stroke) | the outline of a rounded rect, w wide and inside r |
| [`shadow`](#shadow) | a soft shadow under a rounded rect, spread logical pixels wide |
| [`triangle`](#triangle) | a filled triangle |
| [`line`](#line) | a straight line w wide |
| [`polyline`](#polyline) | a line through n points, joined at each |
| [`area`](#area) | the area between a polyline whose x never decreases and a horizontal line |
| [`trace`](#trace) | a thin line through n points |
| [`polygon`](#polygon) | a convex polygon through n points |
| [`circle`](#circle) | a filled circle |
| [`ring`](#ring) | the outline of a circle, w wide and inside its radius |
| [`arc`](#arc) | an arc of radius r from angle a0 to a1 in radians, clockwise from +x, w wide |
| [`fill_path`](#fill_path) | a path filled by the nonzero rule, its coordinates scaled by s and moved to at |
| [`stroke_path`](#stroke_path) | a path stroked w wide, its coordinates scaled by s and moved to at |

---

## Types

### List

```mach
pub rec List {
    prims:    std.collections.vector.Vector[blit.core.prim.Prim];
    points:   std.collections.vector.Vector[blit.core.geom.Vec2];
    quads:    std.collections.vector.Vector[blit.core.prim.Quad];
    contours: std.collections.vector.Vector[blit.core.prim.Contour];
    spans:    std.collections.vector.Vector[blit.core.prim.Span];
    spare:    std.collections.vector.Vector[blit.core.prim.Span];
    clips:    std.collections.vector.Vector[blit.core.geom.Rect];
    sc:       blit.core.tess.Scratch;
    clip:     blit.core.geom.Rect;
    key:      u64;
    first:    usize;
    scale:    f32;
    alpha:    f32;
    screen:   blit.core.geom.Rect;
    oom:      bool;
}
```

a frame's primitives, the side buffers they read and the spans they form

| Field | Type | |
| :--- | :--- | :--- |
| `prims` | `std.collections.vector.Vector[blit.core.prim.Prim]` | the primitives, in call order |
| `points` | `std.collections.vector.Vector[blit.core.geom.Vec2]` | the points of polylines, traces, areas, polygons and paths |
| `quads` | `std.collections.vector.Vector[blit.core.prim.Quad]` | the quads of glyph runs and texels |
| `contours` | `std.collections.vector.Vector[blit.core.prim.Contour]` | the contours of flattened paths, ranges of points |
| `spans` | `std.collections.vector.Vector[blit.core.prim.Span]` | the closed spans, in layer order once finished |
| `spare` | `std.collections.vector.Vector[blit.core.prim.Span]` | scratch for the stable sort in finish |
| `clips` | `std.collections.vector.Vector[blit.core.geom.Rect]` | the saved clips push_clip restores |
| `sc` | `blit.core.tess.Scratch` | the scratch paths are flattened in |
| `clip` | `blit.core.geom.Rect` | the clip later calls cull against, in logical pixels |
| `key` | `u64` | the layer key later spans carry |
| `first` | `usize` | the first primitive of the open span |
| `scale` | `f32` | device pixels per logical pixel |
| `alpha` | `f32` | the opacity every call is multiplied by |
| `screen` | `blit.core.geom.Rect` | the logical screen of the frame |
| `oom` | `bool` | set once an allocation failed this frame |

### Run

```mach
pub rec Run {
    ic:   blit.core.color.Rgba8;
    inv:  f32;
    clip: bool;
    ok:   bool;
    page: u32;
    at:   usize;
}
```

a run of atlas quads in one color, as the glyphs of a line, set up once

| Field | Type | |
| :--- | :--- | :--- |
| `ic` | `blit.core.color.Rgba8` | the premultiplied color, packed |
| `inv` | `f32` | logical pixels per device pixel |
| `clip` | `bool` | some quad may fall outside the clip, so each is tested |
| `ok` | `bool` | room was reserved and the run is visible |
| `page` | `u32` | the atlas page of the run's open quads primitive |
| `at` | `usize` | one past the open quads primitive in the list, 0 while none is open |

## Functions

### init

```mach
pub fun init(l: *List, a: *std.allocator.Allocator) err[std.allocator.Error]
```

set up an empty list

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `a` | the allocator its buffers grow from |
| **returns** | an error when the first buffers cannot be reserved |

### free

```mach
pub fun free(l: *List) err[std.allocator.Error]
```

release a list's buffers, carrying on past a refusal

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first error a release gave |

### begin

```mach
pub fun begin(l: *List, screen: blit.core.geom.Rect, scale: f32)
```

empty the list for a frame over a logical screen at a device scale

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `screen` | the logical screen, the first clip |
| `scale` | device pixels per logical pixel |

### finish

```mach
pub fun finish(l: *List)
```

close the last span and order every span by layer, keeping call order within
one

| Parameter | |
| :--- | :--- |
| `l` | the list |

### spans

```mach
pub fun spans(l: *List) *blit.core.prim.Span
```

the spans of the frame, in draw order once finished

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first span |

### span_count

```mach
pub fun span_count(l: *List) usize
```

the number of spans in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the span count |

### prims

```mach
pub fun prims(l: *List) *blit.core.prim.Prim
```

the primitives of the frame in call order, which spans index

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first primitive |

### prim_count

```mach
pub fun prim_count(l: *List) usize
```

the number of primitives in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the primitive count |

### points

```mach
pub fun points(l: *List) *blit.core.geom.Vec2
```

the points that point and path primitives index, in device pixels

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first point |

### point_count

```mach
pub fun point_count(l: *List) usize
```

the number of points in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the point count |

### quads

```mach
pub fun quads(l: *List) *blit.core.prim.Quad
```

the quads that quads primitives index, in device pixels

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first quad |

### quad_count

```mach
pub fun quad_count(l: *List) usize
```

the number of quads in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the quad count |

### contours

```mach
pub fun contours(l: *List) *blit.core.prim.Contour
```

the contours that path primitives index

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first contour |

### contour_count

```mach
pub fun contour_count(l: *List) usize
```

the number of contours in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the contour count |

### set_layer

```mach
pub fun set_layer(l: *List, key: u64)
```

the layer key spans drawn from here on carry

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `key` | the layer key |

### layer

```mach
pub fun layer(l: *List) u64
```

the layer key spans drawn now carry

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the layer key |

### set_alpha

```mach
pub fun set_alpha(l: *List, a: f32) f32
```

set the opacity every later call is multiplied by

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `a` | the opacity, 0 to 1 |
| **returns** | the previous opacity, to restore |

### clip

```mach
pub fun clip(l: *List) blit.core.geom.Rect
```

the current clip rect in logical pixels

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the clip rect |

### push_clip

```mach
pub fun push_clip(l: *List, r: blit.core.geom.Rect)
```

clip later calls to r within the current clip

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the clip rect, in logical pixels |

### pop_clip

```mach
pub fun pop_clip(l: *List)
```

restore the clip the last push_clip saved

| Parameter | |
| :--- | :--- |
| `l` | the list |

### set_clip

```mach
pub fun set_clip(l: *List, r: blit.core.geom.Rect)
```

replace the clip outright, as a floating layer does to escape its parent's

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the clip rect, in logical pixels |

### rect

```mach
pub fun rect(l: *List, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

a solid axis-aligned rect, unfeathered

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the rect, in logical pixels |
| `c` | the color |

### texel

```mach
pub fun texel(l: *List, page: u32, x0: f32, y0: f32, x1: f32, y1: f32, u0: f32, v0: f32, u1: f32, v1: f32, c: blit.core.color.Color)
```

a rect of an atlas page in device pixels, as glyphs are drawn

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `page` | the atlas page |
| `x0` | left, in device pixels |
| `y0` | top, in device pixels |
| `x1` | right, in device pixels |
| `y1` | bottom, in device pixels |
| `u0` | left u |
| `v0` | top v |
| `u1` | right u |
| `v1` | bottom v |
| `c` | the tint |

### run

```mach
pub fun run(l: *List, n: usize, box: blit.core.geom.Rect, c: blit.core.color.Color) Run
```

start a run of up to n atlas quads inside box

the room for every quad and the color are settled here, and a box wholly
inside the clip spares each quad its own test. the run records one quads
primitive per atlas page its quads sample.

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `n` | the most quads the run holds |
| `box` | a rect holding every quad, in logical pixels |
| `c` | the color |
| **returns** | the run, not ok when nothing of it shows or room was refused |

### run_quad

```mach
#[inline("always")]
pub fun run_quad(l: *List, r: *Run, page: u32, x0: f32, y0: f32, x1: f32, y1: f32, tl: blit.core.tess.Uv, br: blit.core.tess.Uv)
```

one quad of a run sampling an atlas page, in device pixels

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the run, ok |
| `page` | the atlas page |
| `x0` | left |
| `y0` | top |
| `x1` | right |
| `y1` | bottom |
| `tl` | the top-left uv, packed |
| `br` | the bottom-right uv, packed |

### image

```mach
pub fun image(l: *List, tex: u64, r: blit.core.geom.Rect, uv: blit.core.geom.Rect, c: blit.core.color.Color)
```

a host texture drawn into r, sampling uv (0..1), tinted by c

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `tex` | the host texture handle |
| `r` | the rect to fill, in logical pixels |
| `uv` | the part of the texture to sample |
| `c` | the tint |

### round

```mach
pub fun round(l: *List, r: blit.core.geom.Rect, q: blit.core.geom.Radii, c: blit.core.color.Color)
```

a filled rect with rounded corners, antialiased

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the rect, in logical pixels |
| `q` | the corner radii |
| `c` | the color |

### gradient

```mach
pub fun gradient(l: *List, r: blit.core.geom.Rect, q: blit.core.geom.Radii, a: blit.core.geom.Vec2, c0: blit.core.color.Color, b: blit.core.geom.Vec2, c1: blit.core.color.Color)
```

a rounded rect shaded from c0 at logical point a to c1 at logical point b

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the rect, in logical pixels |
| `q` | the corner radii |
| `a` | where c0 is, in logical pixels |
| `c0` | the start color |
| `b` | where c1 is, in logical pixels |
| `c1` | the end color |

### stroke

```mach
pub fun stroke(l: *List, r: blit.core.geom.Rect, q: blit.core.geom.Radii, w: f32, c: blit.core.color.Color)
```

the outline of a rounded rect, w wide and inside r

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the rect, in logical pixels |
| `q` | the outer corner radii |
| `w` | the stroke width, in logical pixels |
| `c` | the color |

### shadow

```mach
pub fun shadow(l: *List, r: blit.core.geom.Rect, radius: f32, spread: f32, c: blit.core.color.Color)
```

a soft shadow under a rounded rect, spread logical pixels wide

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `r` | the rect casting it, in logical pixels |
| `radius` | the rect's corner radius |
| `spread` | how far the shadow reaches, in logical pixels |
| `c` | the shadow color at full strength |

### triangle

```mach
pub fun triangle(l: *List, a: blit.core.geom.Vec2, b: blit.core.geom.Vec2, d: blit.core.geom.Vec2, c: blit.core.color.Color)
```

a filled triangle

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `a` | the first corner, in logical pixels |
| `b` | the second corner |
| `d` | the third corner |
| `c` | the color |

### line

```mach
pub fun line(l: *List, a: blit.core.geom.Vec2, b: blit.core.geom.Vec2, w: f32, c: blit.core.color.Color)
```

a straight line w wide

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `a` | one end, in logical pixels |
| `b` | the other end |
| `w` | the width, in logical pixels |
| `c` | the color |

### polyline

```mach
pub fun polyline(l: *List, pts: *blit.core.geom.Vec2, n: usize, closed: bool, w: f32, c: blit.core.color.Color)
```

a line through n points, joined at each

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `pts` | the points, in logical pixels |
| `n` | the number of points |
| `closed` | true to join the last point back to the first |
| `w` | the width, in logical pixels |
| `c` | the color |

### area

```mach
pub fun area(l: *List, pts: *blit.core.geom.Vec2, n: usize, base: f32, c: blit.core.color.Color)
```

the area between a polyline whose x never decreases and a horizontal line

two vertices a point, one on the polyline and one on the line below it, and a
segment crossing the line splits there, so it costs n whatever the shape. its
sloped edge is unfeathered, for a polyline stroked over it as a plot does, and
the line lands on whole device pixels.

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `pts` | the points, left to right, in logical pixels |
| `n` | the number of points |
| `base` | the line's y, in logical pixels |
| `c` | the color |

### trace

```mach
pub fun trace(l: *List, pts: *blit.core.geom.Vec2, n: usize, w: f32, c: blit.core.color.Color)
```

a thin line through n points

each segment is its own quad across the line: a core w wide with a pixel of
fade either side. it costs n whatever the shape and keeps its width on every
slope. the joins are left open, a notch at a sharp turn that a line a few
pixels wide barely shows, where a miter would run past the point it turns at.

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `pts` | the points, in logical pixels |
| `n` | the number of points |
| `w` | the width, in logical pixels |
| `c` | the color |

### polygon

```mach
pub fun polygon(l: *List, pts: *blit.core.geom.Vec2, n: usize, c: blit.core.color.Color)
```

a convex polygon through n points

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `pts` | the points, in logical pixels |
| `n` | the number of points |
| `c` | the color |

### circle

```mach
pub fun circle(l: *List, o: blit.core.geom.Vec2, r: f32, c: blit.core.color.Color)
```

a filled circle

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `o` | the centre, in logical pixels |
| `r` | the radius, in logical pixels |
| `c` | the color |

### ring

```mach
pub fun ring(l: *List, o: blit.core.geom.Vec2, r: f32, w: f32, c: blit.core.color.Color)
```

the outline of a circle, w wide and inside its radius

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `o` | the centre, in logical pixels |
| `r` | the outer radius, in logical pixels |
| `w` | the width, in logical pixels |
| `c` | the color |

### arc

```mach
pub fun arc(l: *List, o: blit.core.geom.Vec2, r: f32, a0: f32, a1: f32, w: f32, c: blit.core.color.Color)
```

an arc of radius r from angle a0 to a1 in radians, clockwise from +x, w wide

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `o` | the centre, in logical pixels |
| `r` | the radius, in logical pixels |
| `a0` | the start angle |
| `a1` | the end angle |
| `w` | the width, in logical pixels |
| `c` | the color |

### fill_path

```mach
pub fun fill_path(l: *List, p: *blit.core.path.Path, at: blit.core.geom.Vec2, s: f32, c: blit.core.color.Color)
```

a path filled by the nonzero rule, its coordinates scaled by s and moved to at

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `p` | the path |
| `at` | where its origin goes, in logical pixels |
| `s` | the scale of its coordinates |
| `c` | the color |

### stroke_path

```mach
pub fun stroke_path(l: *List, p: *blit.core.path.Path, at: blit.core.geom.Vec2, s: f32, w: f32, c: blit.core.color.Color)
```

a path stroked w wide, its coordinates scaled by s and moved to at

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `p` | the path |
| `at` | where its origin goes, in logical pixels |
| `s` | the scale of its coordinates |
| `w` | the width, in logical pixels |
| `c` | the color |


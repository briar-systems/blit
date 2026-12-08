[blit](../README.md) / [core](README.md) / **draw**

# blit.core.draw

the draw list: shapes, glyphs and images as indexed triangles in commands

every call takes logical pixels and emits device pixels, scaled by the
list's scale. a command is a range of indices sharing a texture, a clip rect
and a layer key. finish orders commands by layer, so a floating surface
paints above what was drawn before it whatever the call order. vertex colors
are premultiplied, and solid shapes sample the white block of an atlas page
so they batch with text.

Source: [`src/core/draw.mach`](../../../src/core/draw.mach)

Uses types from [`blit.core.color`](color.md), [`blit.core.geom`](geom.md), [`blit.core.path`](path.md), [`blit.core.tess`](tess.md).

| Type | | |
| :--- | :--- | :--- |
| [`Tex`](#tex) | `tag` | what a command samples: an atlas page the host uploads, or a host texture |
| [`Cmd`](#cmd) | `rec` | a run of triangles sharing one texture, clip and layer |
| [`List`](#list) | `rec` | a frame's triangles and the commands that draw them |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up an empty list |
| [`free`](#free) | release a list's buffers, carrying on past a refusal |
| [`begin`](#begin) | empty the list for a frame over a logical screen at a device scale |
| [`finish`](#finish) | close the last command and order every command by layer, keeping call order within one |
| [`verts`](#verts) | the vertices of the frame, for upload |
| [`vert_count`](#vert_count) | the number of vertices in the frame |
| [`indices`](#indices) | the triangle indices of the frame, for upload |
| [`index_count`](#index_count) | the number of indices in the frame |
| [`cmds`](#cmds) | the commands of the frame, in draw order once finished |
| [`cmd_count`](#cmd_count) | the number of commands in the frame |
| [`set_layer`](#set_layer) | the layer key commands drawn from here on carry |
| [`layer`](#layer) | the layer key commands drawn now carry |
| [`set_alpha`](#set_alpha) | set the opacity every later call is multiplied by |
| [`clip`](#clip) | the current clip rect in logical pixels |
| [`push_clip`](#push_clip) | clip later calls to r within the current clip |
| [`pop_clip`](#pop_clip) | restore the clip the last push_clip saved |
| [`set_clip`](#set_clip) | replace the clip outright, as a floating layer does to escape its parent's |
| [`rect`](#rect) | a solid axis-aligned rect, unfeathered |
| [`texel`](#texel) | a rect of an atlas page in device pixels, as glyphs are drawn |
| [`image`](#image) | a host texture drawn into r, sampling uv (0..1), tinted by c |
| [`round`](#round) | a filled rect with rounded corners, antialiased |
| [`gradient`](#gradient) | a rounded rect shaded from c0 at logical point a to c1 at logical point b |
| [`stroke`](#stroke) | the outline of a rounded rect, w wide and inside r |
| [`shadow`](#shadow) | a soft shadow under a rounded rect, spread logical pixels wide |
| [`triangle`](#triangle) | a filled triangle |
| [`line`](#line) | a straight line w wide |
| [`polyline`](#polyline) | a line through n points, joined at each |
| [`polygon`](#polygon) | a convex polygon through n points |
| [`circle`](#circle) | a filled circle |
| [`ring`](#ring) | the outline of a circle, w wide and inside its radius |
| [`arc`](#arc) | an arc of radius r from angle a0 to a1 in radians, clockwise from +x, w wide |
| [`fill_path`](#fill_path) | a path filled by the nonzero rule, its coordinates scaled by s and moved to at |
| [`stroke_path`](#stroke_path) | a path stroked w wide, its coordinates scaled by s and moved to at |

---

## Types

### Tex

```mach
pub tag Tex: u8 {
    atlas: u32;
    image: u64;
}
```

what a command samples: an atlas page the host uploads, or a host texture

| Case | Payload | |
| :--- | :--- | :--- |
| `atlas` | `u32` | an atlas page index |
| `image` | `u64` | a host texture handle |

### Cmd

```mach
pub rec Cmd {
    tex:   Tex;
    clip:  blit.core.geom.Rect;
    start: u32;
    count: u32;
    layer: u64;
}
```

a run of triangles sharing one texture, clip and layer

| Field | Type | |
| :--- | :--- | :--- |
| `tex` | `Tex` | what the run samples |
| `clip` | `blit.core.geom.Rect` | the clip rect, in device pixels once closed |
| `start` | `u32` | the first index of the run |
| `count` | `u32` | the number of indices in the run |
| `layer` | `u64` | the layer key finish orders by |

### List

```mach
pub rec List {
    mesh:   blit.core.tess.Mesh;
    cmds:   std.collections.vector.Vector[Cmd];
    spare:  std.collections.vector.Vector[Cmd];
    clips:  std.collections.vector.Vector[blit.core.geom.Rect];
    sc:     blit.core.tess.Scratch;
    cur:    Cmd;
    page:   u32;
    start:  usize;
    scale:  f32;
    alpha:  f32;
    screen: blit.core.geom.Rect;
    oom:    bool;
}
```

a frame's triangles and the commands that draw them

| Field | Type | |
| :--- | :--- | :--- |
| `mesh` | `blit.core.tess.Mesh` | the vertices and indices of the frame |
| `cmds` | `std.collections.vector.Vector[Cmd]` | the closed commands of the frame |
| `spare` | `std.collections.vector.Vector[Cmd]` | scratch for the stable sort in finish |
| `clips` | `std.collections.vector.Vector[blit.core.geom.Rect]` | the saved clips push_clip restores |
| `sc` | `blit.core.tess.Scratch` | the tessellator's contour scratch |
| `cur` | `Cmd` | the open command |
| `page` | `u32` | the atlas page solid shapes sample |
| `start` | `usize` | the first index of the open command |
| `scale` | `f32` | device pixels per logical pixel |
| `alpha` | `f32` | the opacity every call is multiplied by |
| `screen` | `blit.core.geom.Rect` | the logical screen of the frame |
| `oom` | `bool` | set once an allocation failed this frame |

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

close the last command and order every command by layer, keeping call order
within one

| Parameter | |
| :--- | :--- |
| `l` | the list |

### verts

```mach
pub fun verts(l: *List) *blit.core.tess.Vert
```

the vertices of the frame, for upload

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first vertex |

### vert_count

```mach
pub fun vert_count(l: *List) usize
```

the number of vertices in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the vertex count |

### indices

```mach
pub fun indices(l: *List) *u32
```

the triangle indices of the frame, for upload

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first index |

### index_count

```mach
pub fun index_count(l: *List) usize
```

the number of indices in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the index count |

### cmds

```mach
pub fun cmds(l: *List) *Cmd
```

the commands of the frame, in draw order once finished

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the first command |

### cmd_count

```mach
pub fun cmd_count(l: *List) usize
```

the number of commands in the frame

| Parameter | |
| :--- | :--- |
| `l` | the list |
| **returns** | the command count |

### set_layer

```mach
pub fun set_layer(l: *List, key: u64)
```

the layer key commands drawn from here on carry

| Parameter | |
| :--- | :--- |
| `l` | the list |
| `key` | the layer key |

### layer

```mach
pub fun layer(l: *List) u64
```

the layer key commands drawn now carry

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


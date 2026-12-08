[blit](../README.md) / [core](README.md) / **tess**

# blit.core.tess

tessellation: vertex buffers and antialiased filled and stroked shapes

shapes are contours of device-pixel points in a Scratch, filled or stroked
into a Mesh with a feathered edge so coverage falls off with no shader help.
colors are premultiplied. a shape is written whole or not at all.

Source: [`src/core/tess.mach`](../../../src/core/tess.mach)

Uses types from [`blit.core.color`](color.md), [`blit.core.geom`](geom.md), [`blit.core.path`](path.md).

| Type | | |
| :--- | :--- | :--- |
| [`Vert`](#vert) | `rec` | a vertex, 16 bytes, which a backend reads as two f32, two unorm16 and four unorm8 |
| [`Mesh`](#mesh) | `rec` | growable vertex and triangle index buffers |
| [`Cursor`](#cursor) | `rec` | a write position in reserved room, for a run of vertices and indices that keeps its place in registers and writes the mesh's lengths once, at commit |
| [`Uv`](#uv) | `def` | a texture coordinate as a vertex holds it, u in the low half and v in the high, unorm16 |
| [`Brush`](#brush) | `rec` | how a shape's vertices are colored: a solid color, or a linear gradient |
| [`Scratch`](#scratch) | `rec` | the buffers shapes are built and tessellated in, reused across shapes |

| Functions | |
| :--- | :--- |
| [`mesh_init`](#mesh_init) | set up empty buffers with some room reserved |
| [`mesh_free`](#mesh_free) | release both buffers, carrying on past a refusal |
| [`mesh_reset`](#mesh_reset) | drop every vertex and index, keeping capacity |
| [`mesh_count`](#mesh_count) | number of vertices in the mesh |
| [`mesh_data`](#mesh_data) | the mesh's vertices |
| [`index_count`](#index_count) | number of indices in the mesh |
| [`indices`](#indices) | the mesh's triangle indices |
| [`reserve`](#reserve) | make room for nv more vertices and ni more indices |
| [`put`](#put) | append a vertex into reserved room |
| [`tri`](#tri) | append a triangle into reserved room |
| [`quad_tris`](#quad_tris) | append a quad as two triangles into reserved room |
| [`cursor`](#cursor-1) | a cursor at the end of a mesh with room reserved |
| [`emit`](#emit) | write a vertex at a cursor as one aligned 128-bit store |
| [`emit_tri`](#emit_tri) | write a triangle at a cursor |
| [`emit_quad`](#emit_quad) | write a quad as two triangles at a cursor |
| [`emit_rect`](#emit_rect) | write an axis-aligned quad of one color between two packed corner uvs at a cursor |
| [`commit`](#commit) | write a cursor's position back into its mesh |
| [`uv`](#uv-1) | a texture coordinate packed for a vertex |
| [`vert`](#vert-1) | a vertex from a position, a packed uv and a packed premultiplied color |
| [`solid`](#solid) | a brush of one premultiplied color sampling (u, v) |
| [`linear`](#linear) | a brush running from c0 at (x0, y0) to c1 at (x1, y1) in screen pixels |
| [`rect`](#rect) | an axis-aligned quad sampling (u0, v0)-(u1, v1), colored by the brush at its corners and not feathered, for glyphs, images and pixel-aligned rects |
| [`quad`](#quad) | an axis-aligned quad of one color sampling (u0, v0)-(u1, v1), into reserved room, for glyphs, images and pixel-aligned rects |
| [`quad_uv`](#quad_uv) | an axis-aligned quad of one color between two packed corner uvs, into reserved room, for glyphs whose uvs were packed once when placed |
| [`init`](#init) | empty scratch buffers growing from a, owning nothing yet |
| [`free`](#free) | release every scratch buffer, carrying on past a refusal |
| [`begin`](#begin) | drop every contour to start building a new shape |
| [`contour`](#contour) | start a contour, open or closed |
| [`shut`](#shut) | mark the current contour closed |
| [`point`](#point) | append a point to the current contour, starting one when there is none, and skipping a point on top of the one before it |
| [`segments`](#segments) | segments an arc of radius r sweeping the angle needs to stay within TOLERANCE of the true arc |
| [`arc`](#arc) | append the points of an arc of radius r around (cx, cy) from angle a0 to a1 |
| [`quarter`](#quarter) | append a quarter arc of radius r around (cx, cy) from quarter turn q to q+1, clockwise on screen, with its ends exact |
| [`flatten`](#flatten) | append a path's contours, each point at (ox + x * s, oy + y * s) |
| [`flatten_data`](#flatten_data) | append the contours of path data (see blit.path), as flatten does a path's |
| [`bounds`](#bounds) | the bounding box of every point built since begin, false when there is none |
| [`fill_convex`](#fill_convex) | fill the first contour, which must be convex, with a feathered edge |
| [`stroke`](#stroke) | stroke every contour w pixels wide, centred on its points |
| [`fill`](#fill) | fill every contour by the nonzero rule, with feathered edges |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `JOIN_MITER` | `u8` | `0` | how a stroke joins two segments: a sharp point, a cut corner or an arc |
| `JOIN_BEVEL` | `u8` | `1` |  |
| `JOIN_ROUND` | `u8` | `2` |  |
| `TOLERANCE` | `f32` | `0.25` | the farthest a flattened curve or arc strays from the true one, in pixels |
| `FEATHER` | `f32` | `1.0` | the width of the antialiasing feather across every edge, in pixels |
| `MITER_LIMIT` | `f32` | `4.0` | the longest a miter join reaches, in half stroke widths, before it bevels |

## Types

### Vert

```mach
#[align(16)]
pub rec Vert {
    x:  f32;
    y:  f32;
    uv: Uv;
    c:  blit.core.color.Rgba8;
}
```

a vertex, 16 bytes, which a backend reads as two f32, two unorm16 and four unorm8

| Field | Type | |
| :--- | :--- | :--- |
| `x` | `f32` | x in device pixels |
| `y` | `f32` | y in device pixels |
| `uv` | `Uv` | texture u in the low half and v in the high, 0 to 65535 over 0 to 1 |
| `c` | `blit.core.color.Rgba8` | premultiplied rgba8, red in the low byte |

### Mesh

```mach
pub rec Mesh {
    verts: std.collections.vector.Vector[Vert];
    idx:   std.collections.vector.Vector[u32];
}
```

growable vertex and triangle index buffers

| Field | Type | |
| :--- | :--- | :--- |
| `verts` | `std.collections.vector.Vector[Vert]` | the vertices |
| `idx` | `std.collections.vector.Vector[u32]` | triangle indices into verts, three per triangle |

### Cursor

```mach
pub rec Cursor {
    v:  *u32x4;
    i:  *u32;
    n:  u32;
    ni: usize;
}
```

a write position in reserved room, for a run of vertices and indices that
keeps its place in registers and writes the mesh's lengths once, at commit

| Field | Type | |
| :--- | :--- | :--- |
| `v` | `*u32x4` | where the next vertex goes |
| `i` | `*u32` | where the next index goes |
| `n` | `u32` | the index of the next vertex |
| `ni` | `usize` | the number of indices once the next is written |

### Uv

```mach
pub def Uv: u32
```

a texture coordinate as a vertex holds it, u in the low half and v in the high, unorm16

### Brush

```mach
pub rec Brush {
    c0: blit.core.color.Color;
    c1: blit.core.color.Color;
    ox: f32;
    oy: f32;
    gx: f32;
    gy: f32;
    uv: Uv;
}
```

how a shape's vertices are colored: a solid color, or a linear gradient

colors are premultiplied. a vertex at (x, y) takes c0 + (c1 - c0) * t where
t = (x - ox) * gx + (y - oy) * gy clamped to [0, 1], so a solid brush has a
zero gradient. every vertex samples (u, v).

| Field | Type | |
| :--- | :--- | :--- |
| `c0` | `blit.core.color.Color` | color at t = 0, premultiplied |
| `c1` | `blit.core.color.Color` | color at t = 1, premultiplied |
| `ox` | `f32` | gradient start x in screen pixels |
| `oy` | `f32` | gradient start y in screen pixels |
| `gx` | `f32` | gradient axis x over its length squared |
| `gy` | `f32` | gradient axis y over its length squared |
| `uv` | `Uv` | the packed texture coordinate every vertex samples |

### Scratch

```mach
pub rec Scratch {
    pts:   std.collections.vector.Vector[blit.core.geom.Vec2];
    marks: std.collections.vector.Vector[usize];
    shut:  std.collections.vector.Vector[u8];
    line:  std.collections.vector.Vector[blit.core.geom.Vec2];
    sects: std.collections.vector.Vector[Section];
    ring:  std.collections.vector.Vector[blit.core.geom.Vec2];
    aux:   std.collections.vector.Vector[blit.core.geom.Vec2];
    edges: std.collections.vector.Vector[Edge];
    ys:    std.collections.vector.Vector[f32];
    act:   std.collections.vector.Vector[Cross];
    cuts:  std.collections.vector.Vector[f32];
    traps: std.collections.vector.Vector[Trap];
    split: std.collections.vector.Vector[Split];
    bad:   u8;
}
```

the buffers shapes are built and tessellated in, reused across shapes

| Field | Type | |
| :--- | :--- | :--- |
| `pts` | `std.collections.vector.Vector[blit.core.geom.Vec2]` | contour points in screen pixels |
| `marks` | `std.collections.vector.Vector[usize]` | where each contour starts in pts |
| `shut` | `std.collections.vector.Vector[u8]` | 1 for each closed contour, parallel to marks |
| `line` | `std.collections.vector.Vector[blit.core.geom.Vec2]` | one contour's points, closing duplicate dropped |
| `sects` | `std.collections.vector.Vector[Section]` | a stroke's cross-sections |
| `ring` | `std.collections.vector.Vector[blit.core.geom.Vec2]` | each fill point inset by half the feather |
| `aux` | `std.collections.vector.Vector[blit.core.geom.Vec2]` | each fill point outset by half the feather |
| `edges` | `std.collections.vector.Vector[Edge]` | a fill's edges, sorted by their tops while it sweeps |
| `ys` | `std.collections.vector.Vector[f32]` | the heights of a fill's points |
| `act` | `std.collections.vector.Vector[Cross]` | the edges the sweep's current band crosses, in order across it |
| `cuts` | `std.collections.vector.Vector[f32]` | the heights inside the current band where its edges cross |
| `traps` | `std.collections.vector.Vector[Trap]` | a fill's trapezoids |
| `split` | `std.collections.vector.Vector[Split]` | heights where trapezoid corners sit along a ring segment |
| `bad` | `u8` | 1 once a buffer could not grow since begin, else 0 |

## Functions

### mesh_init

```mach
pub fun mesh_init(m: *Mesh, a: *std.allocator.Allocator) err[std.allocator.Error]
```

set up empty buffers with some room reserved

| Parameter | |
| :--- | :--- |
| `m` | mesh to set up |
| `a` | allocator backing the buffers |
| **returns** | ok, or the allocator's refusal |

### mesh_free

```mach
pub fun mesh_free(m: *Mesh) err[std.allocator.Error]
```

release both buffers, carrying on past a refusal

| Parameter | |
| :--- | :--- |
| `m` | mesh to free |
| **returns** | ok, or the first refusal |

### mesh_reset

```mach
pub fun mesh_reset(m: *Mesh)
```

drop every vertex and index, keeping capacity

| Parameter | |
| :--- | :--- |
| `m` | mesh to reset |

### mesh_count

```mach
pub fun mesh_count(m: *Mesh) usize
```

number of vertices in the mesh

| Parameter | |
| :--- | :--- |
| `m` | mesh |
| **returns** | vertex count |

### mesh_data

```mach
pub fun mesh_data(m: *Mesh) *Vert
```

the mesh's vertices

| Parameter | |
| :--- | :--- |
| `m` | mesh |
| **returns** | pointer to the first of mesh_count vertices |

### index_count

```mach
pub fun index_count(m: *Mesh) usize
```

number of indices in the mesh

| Parameter | |
| :--- | :--- |
| `m` | mesh |
| **returns** | index count, three per triangle |

### indices

```mach
pub fun indices(m: *Mesh) *u32
```

the mesh's triangle indices

| Parameter | |
| :--- | :--- |
| `m` | mesh |
| **returns** | pointer to the first of index_count indices |

### reserve

```mach
pub fun reserve(m: *Mesh, nv: usize, ni: usize) err[std.allocator.Error]
```

make room for nv more vertices and ni more indices

| Parameter | |
| :--- | :--- |
| `m` | mesh |
| `nv` | vertices to make room for |
| `ni` | indices to make room for |
| **returns** | ok, overflow past VERT_MAX, or the allocator's refusal |

### put

```mach
#[inline("always")]
pub fun put(m: *Mesh, v: Vert) u32
```

append a vertex into reserved room

| Parameter | |
| :--- | :--- |
| `m` | mesh with room reserved |
| `v` | the vertex |
| **returns** | its index |

### tri

```mach
#[inline("always")]
pub fun tri(m: *Mesh, a: u32, b: u32, c: u32)
```

append a triangle into reserved room

| Parameter | |
| :--- | :--- |
| `m` | mesh with room reserved |
| `a` | first vertex index |
| `b` | second vertex index |
| `c` | third vertex index |

### quad_tris

```mach
#[inline("always")]
pub fun quad_tris(m: *Mesh, a: u32, b: u32, c: u32, d: u32)
```

append a quad as two triangles into reserved room

| Parameter | |
| :--- | :--- |
| `m` | mesh with room reserved |
| `a` | first corner index |
| `b` | second corner index |
| `c` | third corner index |
| `d` | fourth corner index |

### cursor

```mach
#[inline("always")]
pub fun cursor(m: *Mesh) Cursor
```

a cursor at the end of a mesh with room reserved

| Parameter | |
| :--- | :--- |
| `m` | mesh with room reserved |
| **returns** | the cursor |

### emit

```mach
#[inline("always")]
pub fun emit(c: *Cursor, x: f32, y: f32, uv: Uv, col: blit.core.color.Rgba8) u32
```

write a vertex at a cursor as one aligned 128-bit store

| Parameter | |
| :--- | :--- |
| `c` | the cursor |
| `x` | x in device pixels |
| `y` | y in device pixels |
| `uv` | the packed texture coordinate |
| `col` | the packed premultiplied color |
| **returns** | the vertex's index |

### emit_tri

```mach
#[inline("always")]
pub fun emit_tri(c: *Cursor, a: u32, b: u32, d: u32)
```

write a triangle at a cursor

| Parameter | |
| :--- | :--- |
| `c` | the cursor |
| `a` | first vertex index |
| `b` | second vertex index |
| `d` | third vertex index |

### emit_quad

```mach
#[inline("always")]
pub fun emit_quad(c: *Cursor, a: u32, b: u32, d: u32, e: u32)
```

write a quad as two triangles at a cursor

| Parameter | |
| :--- | :--- |
| `c` | the cursor |
| `a` | first corner index |
| `b` | second corner index |
| `d` | third corner index |
| `e` | fourth corner index |

### emit_rect

```mach
#[inline("always")]
pub fun emit_rect(c: *Cursor, x0: f32, y0: f32, x1: f32, y1: f32, tl: Uv, br: Uv, col: blit.core.color.Rgba8)
```

write an axis-aligned quad of one color between two packed corner uvs at a cursor

| Parameter | |
| :--- | :--- |
| `c` | the cursor |
| `x0` | left x |
| `y0` | top y |
| `x1` | right x |
| `y1` | bottom y |
| `tl` | the top-left uv |
| `br` | the bottom-right uv |
| `col` | packed premultiplied color |

### commit

```mach
#[inline("always")]
pub fun commit(m: *Mesh, c: *Cursor)
```

write a cursor's position back into its mesh

| Parameter | |
| :--- | :--- |
| `m` | the mesh the cursor was made from |
| `c` | the cursor |

### uv

```mach
#[inline("always")]
pub fun uv(u: f32, v: f32) Uv
```

a texture coordinate packed for a vertex

| Parameter | |
| :--- | :--- |
| `u` | texture u, 0 to 1 |
| `v` | texture v, 0 to 1 |
| **returns** | u in the low half, v in the high |

### vert

```mach
#[inline("always")]
pub fun vert(x: f32, y: f32, uv: Uv, c: blit.core.color.Rgba8) Vert
```

a vertex from a position, a packed uv and a packed premultiplied color

| Parameter | |
| :--- | :--- |
| `x` | x in device pixels |
| `y` | y in device pixels |
| `uv` | the packed texture coordinate |
| `c` | the packed premultiplied color |
| **returns** | the vertex |

### solid

```mach
pub fun solid(c: blit.core.color.Color, u: f32, v: f32) Brush
```

a brush of one premultiplied color sampling (u, v)

| Parameter | |
| :--- | :--- |
| `c` | premultiplied color |
| `u` | texture u |
| `v` | texture v |
| **returns** | the brush |

### linear

```mach
pub fun linear(x0: f32, y0: f32, c0: blit.core.color.Color, x1: f32, y1: f32, c1: blit.core.color.Color, u: f32, v: f32) Brush
```

a brush running from c0 at (x0, y0) to c1 at (x1, y1) in screen pixels

coincident ends give c1 everywhere.

| Parameter | |
| :--- | :--- |
| `x0` | start x |
| `y0` | start y |
| `c0` | premultiplied color at the start |
| `x1` | end x |
| `y1` | end y |
| `c1` | premultiplied color at the end |
| `u` | texture u |
| `v` | texture v |
| **returns** | the brush |

### rect

```mach
pub fun rect(dl: *Mesh, x0: f32, y0: f32, x1: f32, y1: f32, u0: f32, v0: f32, u1: f32, v1: f32, b: *Brush) err[std.allocator.Error]
```

an axis-aligned quad sampling (u0, v0)-(u1, v1), colored by the brush at its
corners and not feathered, for glyphs, images and pixel-aligned rects

| Parameter | |
| :--- | :--- |
| `dl` | draw list |
| `x0` | left x |
| `y0` | top y |
| `x1` | right x |
| `y1` | bottom y |
| `u0` | left u |
| `v0` | top v |
| `u1` | right u |
| `v1` | bottom v |
| `b` | brush, whose own uv is ignored |
| **returns** | ok, or the allocator's refusal with nothing written |

### quad

```mach
#[inline("always")]
pub fun quad(dl: *Mesh, x0: f32, y0: f32, x1: f32, y1: f32, u0: f32, v0: f32, u1: f32, v1: f32, c: blit.core.color.Rgba8)
```

an axis-aligned quad of one color sampling (u0, v0)-(u1, v1), into reserved
room, for glyphs, images and pixel-aligned rects

| Parameter | |
| :--- | :--- |
| `dl` | draw list with room reserved for 4 vertices and 6 indices |
| `x0` | left x |
| `y0` | top y |
| `x1` | right x |
| `y1` | bottom y |
| `u0` | left u |
| `v0` | top v |
| `u1` | right u |
| `v1` | bottom v |
| `c` | packed premultiplied color |

### quad_uv

```mach
#[inline("always")]
pub fun quad_uv(dl: *Mesh, x0: f32, y0: f32, x1: f32, y1: f32, tl: Uv, br: Uv, c: blit.core.color.Rgba8)
```

an axis-aligned quad of one color between two packed corner uvs, into
reserved room, for glyphs whose uvs were packed once when placed

| Parameter | |
| :--- | :--- |
| `dl` | draw list with room reserved for 4 vertices and 6 indices |
| `x0` | left x |
| `y0` | top y |
| `x1` | right x |
| `y1` | bottom y |
| `tl` | the top-left uv |
| `br` | the bottom-right uv |
| `c` | packed premultiplied color |

### init

```mach
pub fun init(a: *std.allocator.Allocator) Scratch
```

empty scratch buffers growing from a, owning nothing yet

| Parameter | |
| :--- | :--- |
| `a` | allocator |
| **returns** | the scratch |

### free

```mach
pub fun free(sc: *Scratch) err[std.allocator.Error]
```

release every scratch buffer, carrying on past a refusal

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| **returns** | ok, or the first refusal |

### begin

```mach
pub fun begin(sc: *Scratch)
```

drop every contour to start building a new shape

| Parameter | |
| :--- | :--- |
| `sc` | scratch |

### contour

```mach
pub fun contour(sc: *Scratch, closed: u8)
```

start a contour, open or closed

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `closed` | 1 when the contour's last point joins back to its first |

### shut

```mach
pub fun shut(sc: *Scratch)
```

mark the current contour closed

| Parameter | |
| :--- | :--- |
| `sc` | scratch |

### point

```mach
pub fun point(sc: *Scratch, x: f32, y: f32)
```

append a point to the current contour, starting one when there is none,
and skipping a point on top of the one before it

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `x` | x in screen pixels |
| `y` | y in screen pixels |

### segments

```mach
pub fun segments(r: f32, sweep: f32) usize
```

segments an arc of radius r sweeping the angle needs to stay within
TOLERANCE of the true arc

| Parameter | |
| :--- | :--- |
| `r` | radius in screen pixels |
| `sweep` | angle in radians, either sign |
| **returns** | segment count, at least 1 |

### arc

```mach
pub fun arc(sc: *Scratch, cx: f32, cy: f32, r: f32, a0: f32, a1: f32)
```

append the points of an arc of radius r around (cx, cy) from angle a0 to a1

angles are in radians from +x, increasing clockwise on screen since y runs
down. both ends are appended.

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `cx` | centre x in screen pixels |
| `cy` | centre y in screen pixels |
| `r` | radius in pixels |
| `a0` | start angle |
| `a1` | end angle |

### quarter

```mach
pub fun quarter(sc: *Scratch, cx: f32, cy: f32, r: f32, q: usize)
```

append a quarter arc of radius r around (cx, cy) from quarter turn q to q+1,
clockwise on screen, with its ends exact

quarter 0 starts at +x, 1 at +y (down), 2 at -x and 3 at -y. a radius of
zero appends the centre alone.

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `cx` | centre x |
| `cy` | centre y |
| `r` | radius |
| `q` | starting quarter turn, 0 to 3 |

### flatten

```mach
pub fun flatten(sc: *Scratch, p: *blit.core.path.Path, ox: f32, oy: f32, s: f32)
```

append a path's contours, each point at (ox + x * s, oy + y * s)

a contour ends at the next move or at close. a command after close and
before a move starts a new contour where the closed one began.

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `p` | path |
| `ox` | x offset in screen pixels |
| `oy` | y offset in screen pixels |
| `s` | scale from path units to pixels |

### flatten_data

```mach
pub fun flatten_data(sc: *Scratch, data: *f32, n: usize, ox: f32, oy: f32, s: f32)
```

append the contours of path data (see blit.path), as flatten does a path's

the stream is read up to its end or the first malformed command.

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `data` | the stream |
| `n` | floats in the stream |
| `ox` | x offset in screen pixels |
| `oy` | y offset in screen pixels |
| `s` | scale from path units to pixels |

### bounds

```mach
pub fun bounds(sc: *Scratch, x0: *f32, y0: *f32, x1: *f32, y1: *f32) bool
```

the bounding box of every point built since begin, false when there is none

| Parameter | |
| :--- | :--- |
| `sc` | scratch |
| `x0` | receives the left edge |
| `y0` | receives the top edge |
| `x1` | receives the right edge |
| `y1` | receives the bottom edge |
| **returns** | true if any point was built |

### fill_convex

```mach
pub fun fill_convex(dl: *Mesh, sc: *Scratch, b: *Brush) err[std.allocator.Error]
```

fill the first contour, which must be convex, with a feathered edge

| Parameter | |
| :--- | :--- |
| `dl` | draw list |
| `sc` | scratch holding the contour |
| `b` | brush |
| **returns** | ok, or the allocator's refusal with nothing written |

### stroke

```mach
pub fun stroke(dl: *Mesh, sc: *Scratch, w: f32, join: u8, b: *Brush) err[std.allocator.Error]
```

stroke every contour w pixels wide, centred on its points

open contours end square at their points, feathered. a stroke narrower than
a pixel is drawn a pixel wide with its coverage scaled by its width.

| Parameter | |
| :--- | :--- |
| `dl` | draw list |
| `sc` | scratch holding the contours |
| `w` | stroke width in pixels |
| `join` | JOIN_MITER, JOIN_BEVEL or JOIN_ROUND |
| `b` | brush |
| **returns** | ok, or the allocator's refusal with the contours before it written |

### fill

```mach
pub fun fill(dl: *Mesh, sc: *Scratch, b: *Brush) err[std.allocator.Error]
```

fill every contour by the nonzero rule, with feathered edges

the contours are inset by half the feather, cut into trapezoids between the
heights where their edges start, end or cross, and ringed by the feather.
a sweep down the edges, sorted once, keeps only those crossing the current
band, so e edges cost e log e plus the edges each band holds and the
crossings, where comparing every pair would cost e squared.

| Parameter | |
| :--- | :--- |
| `dl` | draw list |
| `sc` | scratch holding the contours |
| `b` | brush |
| **returns** | ok, or the allocator's refusal with nothing written |


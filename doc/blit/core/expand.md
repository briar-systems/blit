[blit](../README.md) / [core](README.md) / **expand**

# blit.core.expand

the stock backend: a finished draw list expanded into indexed triangles

build walks a list's spans in order and tessellates each primitive into a
mesh of 16-byte vertices (see blit.core.tess), with commands split on
texture as well as layer and clip. a command is a range of indices sharing
a texture, a device clip rect and a layer key, already in draw order. solid
shapes sample the white block of the atlas page drawn last, so they batch
with text. the buffers grow and are reused frame to frame.

Source: [`src/core/expand.mach`](../../../src/core/expand.mach)

Uses types from [`blit.core.draw`](draw.md), [`blit.core.geom`](geom.md), [`blit.core.tess`](tess.md).

| Type | | |
| :--- | :--- | :--- |
| [`Tex`](#tex) | `tag` | what a command samples: an atlas page the host uploads, or a host texture |
| [`Cmd`](#cmd) | `rec` | a run of triangles sharing one texture, clip and layer |
| [`Expander`](#expander) | `rec` | the triangles of a frame and the commands that draw them |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up an empty expander |
| [`free`](#free) | release an expander's buffers, carrying on past a refusal |
| [`build`](#build) | expand a finished list into triangles, replacing the last build |
| [`verts`](#verts) | the vertices of the last build, for upload |
| [`vert_count`](#vert_count) | the number of vertices in the last build |
| [`indices`](#indices) | the triangle indices of the last build, for upload |
| [`index_count`](#index_count) | the number of indices in the last build |
| [`cmds`](#cmds) | the commands of the last build, in draw order |
| [`cmd_count`](#cmd_count) | the number of commands in the last build |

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
| `clip` | `blit.core.geom.Rect` | the clip rect, in device pixels |
| `start` | `u32` | the first index of the run |
| `count` | `u32` | the number of indices in the run |
| `layer` | `u64` | the layer key of the span it came from |

### Expander

```mach
pub rec Expander {
    mesh:  blit.core.tess.Mesh;
    cmds:  std.collections.vector.Vector[Cmd];
    sc:    blit.core.tess.Scratch;
    cur:   Cmd;
    start: usize;
    page:  u32;
    wu:    f32;
    wv:    f32;
    white: blit.core.tess.Uv;
    oom:   bool;
}
```

the triangles of a frame and the commands that draw them

| Field | Type | |
| :--- | :--- | :--- |
| `mesh` | `blit.core.tess.Mesh` | the vertices and indices |
| `cmds` | `std.collections.vector.Vector[Cmd]` | the closed commands, in draw order |
| `sc` | `blit.core.tess.Scratch` | the tessellator's contour scratch |
| `cur` | `Cmd` | the open command |
| `start` | `usize` | the first index of the open command |
| `page` | `u32` | the atlas page solid shapes sample |
| `wu` | `f32` | the u of the atlas's white block |
| `wv` | `f32` | the v of the atlas's white block |
| `white` | `blit.core.tess.Uv` | the white block's uv, packed |
| `oom` | `bool` | set once an allocation failed in the last build |

## Functions

### init

```mach
pub fun init(e: *Expander, a: *std.allocator.Allocator) err[std.allocator.Error]
```

set up an empty expander

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| `a` | the allocator its buffers grow from |
| **returns** | an error when the first buffers cannot be reserved |

### free

```mach
pub fun free(e: *Expander) err[std.allocator.Error]
```

release an expander's buffers, carrying on past a refusal

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the first error a release gave |

### build

```mach
pub fun build(e: *Expander, l: *blit.core.draw.List)
```

expand a finished list into triangles, replacing the last build

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| `l` | the list, finished |

### verts

```mach
pub fun verts(e: *Expander) *blit.core.tess.Vert
```

the vertices of the last build, for upload

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the first vertex |

### vert_count

```mach
pub fun vert_count(e: *Expander) usize
```

the number of vertices in the last build

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the vertex count |

### indices

```mach
pub fun indices(e: *Expander) *u32
```

the triangle indices of the last build, for upload

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the first index |

### index_count

```mach
pub fun index_count(e: *Expander) usize
```

the number of indices in the last build

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the index count |

### cmds

```mach
pub fun cmds(e: *Expander) *Cmd
```

the commands of the last build, in draw order

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the first command |

### cmd_count

```mach
pub fun cmd_count(e: *Expander) usize
```

the number of commands in the last build

| Parameter | |
| :--- | :--- |
| `e` | the expander |
| **returns** | the command count |


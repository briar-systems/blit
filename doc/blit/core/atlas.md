[blit](../README.md) / [core](README.md) / **atlas**

# blit.core.atlas

the glyph atlas: fixed RGBA8 pages glyphs are packed into on demand

texels are premultiplied white coverage and every page holds an opaque white
block solid shapes sample, so text and shapes share one shader. a full set of
pages evicts the least recently drawn page, never one drawn this frame. each
write grows the page's dirty rect for the host to upload and clean.

Source: [`src/core/atlas.mach`](../../../src/core/atlas.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Region`](#region) | `rec` | a rect of texels, [x0, x1) x [y0, y1), empty when x1 \<= x0 |
| [`Slot`](#slot) | `rec` | where a packed bitmap landed |
| [`Page`](#page) | `rec` | one page of texels and its packing state |
| [`Atlas`](#atlas) | `rec` | the pages glyphs are packed into |

| Functions | |
| :--- | :--- |
| [`init`](#init) | open an atlas with its first page, so solid quads always have a white texel |
| [`free`](#free) | release every page, carrying on past a refusal |
| [`reset`](#reset) | forget every packed glyph, keeping the pages allocated |
| [`tick`](#tick) | start a frame, so pages drawn from in earlier frames become evictable |
| [`touch`](#touch) | mark a page drawn from this frame, keeping it from eviction until the next |
| [`pack`](#pack) | pack a w x h coverage bitmap into the open page, opening a page when it is full, or past PAGE_MAX clearing the least recently used one |
| [`white_uv`](#white_uv) | uv of the centre of the white block, the same on every page |
| [`page_count`](#page_count) | number of pages the consumer uploads, each as a PAGE_SIDE square RGBA8 texture |
| [`page_pixels`](#page_pixels) | RGBA8 texels of one page, PAGE_SIDE * PAGE_SIDE * 4 bytes |
| [`page_version`](#page_version) | a page's version, bumped on every write to it |
| [`page_gen`](#page_gen) | a page's generation, bumped every time it is cleared and its glyphs dropped |
| [`page_dirty`](#page_dirty) | texels written to a page since its last page_clean |
| [`page_clean`](#page_clean) | mark a page uploaded, emptying its dirty rect |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `PAGE_SIDE` | `usize` | `512` | side of every page in texels |
| `PAGE_MAX` | `usize` | `16` | most pages one atlas opens before it refuses glyphs |

## Types

### Region

```mach
pub rec Region {
    x0: u32;
    y0: u32;
    x1: u32;
    y1: u32;
}
```

a rect of texels, [x0, x1) x [y0, y1), empty when x1 \<= x0

| Field | Type | |
| :--- | :--- | :--- |
| `x0` | `u32` | left texel (inclusive) |
| `y0` | `u32` | top texel (inclusive) |
| `x1` | `u32` | right texel (exclusive) |
| `y1` | `u32` | bottom texel (exclusive) |

### Slot

```mach
pub rec Slot {
    page: u32;
    x:    u32;
    y:    u32;
}
```

where a packed bitmap landed

| Field | Type | |
| :--- | :--- | :--- |
| `page` | `u32` | page index below page_count |
| `x` | `u32` | left texel of the bitmap |
| `y` | `u32` | top texel of the bitmap |

### Page

```mach
pub rec Page {
    pixels:  *u8;
    version: u64;
    dirty:   Region;
    shelf_x: usize;
    shelf_y: usize;
    shelf_h: usize;
    used:    u64;
    gen:     u32;
}
```

one page of texels and its packing state

| Field | Type | |
| :--- | :--- | :--- |
| `pixels` | `*u8` | PAGE_SIDE * PAGE_SIDE RGBA8 texels |
| `version` | `u64` | bumped on every write, so a consumer can tell a stale upload |
| `dirty` | `Region` | texels written since the last page_clean |
| `shelf_x` | `usize` | next free x on the open shelf |
| `shelf_y` | `usize` | top of the open shelf |
| `shelf_h` | `usize` | height of the open shelf, the tallest bitmap on it |
| `used` | `u64` | last frame the page was drawn from, 0 for never |
| `gen` | `u32` | bumped every time the page is cleared, dropping what was packed on it |

### Atlas

```mach
pub rec Atlas {
    a:     *std.allocator.Allocator;
    pages: [PAGE_MAX]Page;
    count: usize;
    open:  usize;
    frame: u64;
}
```

the pages glyphs are packed into

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | allocator backing the pages |
| `pages` | `[PAGE_MAX]Page` | the pages, `count` of them live |
| `count` | `usize` | pages opened |
| `open` | `usize` | page glyphs are packed into next |
| `frame` | `u64` | frame counter, advanced by tick |

## Functions

### init

```mach
pub fun init(at: *Atlas, a: *std.allocator.Allocator) err[std.allocator.Error]
```

open an atlas with its first page, so solid quads always have a white texel

| Parameter | |
| :--- | :--- |
| `at` | atlas to initialize |
| `a` | allocator backing the pages |
| **returns** | ok, or the allocator's refusal with nothing allocated |

### free

```mach
pub fun free(at: *Atlas) err[std.allocator.Error]
```

release every page, carrying on past a refusal

| Parameter | |
| :--- | :--- |
| `at` | atlas to free |
| **returns** | ok, or the first refusal |

### reset

```mach
pub fun reset(at: *Atlas)
```

forget every packed glyph, keeping the pages allocated

for a glyph source swapped between frames. every page is cleared back to its
white block and marked wholly dirty.

| Parameter | |
| :--- | :--- |
| `at` | atlas to reset |

### tick

```mach
pub fun tick(at: *Atlas)
```

start a frame, so pages drawn from in earlier frames become evictable

| Parameter | |
| :--- | :--- |
| `at` | atlas |

### touch

```mach
#[inline("always")]
pub fun touch(at: *Atlas, index: usize)
```

mark a page drawn from this frame, keeping it from eviction until the next

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| `index` | page index below page_count |

### pack

```mach
pub fun pack(at: *Atlas, cov: *u8, stride: usize, w: usize, h: usize) opt[Slot]
```

pack a w x h coverage bitmap into the open page, opening a page when it is
full, or past PAGE_MAX clearing the least recently used one

the page it lands on counts as drawn from this frame. a bitmap larger than a
page, or one arriving with every page drawn from this frame, is refused
rather than cropped.

| Parameter | |
| :--- | :--- |
| `at` | atlas to pack into |
| `cov` | w * h coverage bytes, row-major with rows `stride` bytes apart |
| `stride` | bytes between rows of cov |
| `w` | bitmap width in texels |
| `h` | bitmap height in texels |
| **returns** | where the bitmap landed, or none when refused |

### white_uv

```mach
pub fun white_uv(u: *f32, v: *f32)
```

uv of the centre of the white block, the same on every page

| Parameter | |
| :--- | :--- |
| `u` | receives the white u in [0, 1] |
| `v` | receives the white v in [0, 1] |

### page_count

```mach
pub fun page_count(at: *Atlas) usize
```

number of pages the consumer uploads, each as a PAGE_SIDE square RGBA8 texture

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| **returns** | page count |

### page_pixels

```mach
pub fun page_pixels(at: *Atlas, index: usize) *u8
```

RGBA8 texels of one page, PAGE_SIDE * PAGE_SIDE * 4 bytes

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| `index` | page index below page_count |
| **returns** | texels, or nil for an index out of range |

### page_version

```mach
pub fun page_version(at: *Atlas, index: usize) u64
```

a page's version, bumped on every write to it

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| `index` | page index below page_count |
| **returns** | version, 0 for an index out of range |

### page_gen

```mach
#[inline("always")]
pub fun page_gen(at: *Atlas, index: usize) u32
```

a page's generation, bumped every time it is cleared and its glyphs dropped

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| `index` | page index below page_count |
| **returns** | generation, 0 for an index out of range |

### page_dirty

```mach
pub fun page_dirty(at: *Atlas, index: usize) Region
```

texels written to a page since its last page_clean

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| `index` | page index below page_count |
| **returns** | the dirty rect, empty when nothing changed |

### page_clean

```mach
pub fun page_clean(at: *Atlas, index: usize)
```

mark a page uploaded, emptying its dirty rect

| Parameter | |
| :--- | :--- |
| `at` | atlas |
| `index` | page index below page_count |


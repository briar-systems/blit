[blit](../README.md) / [core](README.md) / **glyph**

# blit.core.glyph

the glyph source contract: where text gets its metrics and coverage

a source answers for one face at a pixel size px: line metrics, one glyph's
metrics, pair kerning, a coverage bitmap and, when it shapes, the glyphs a
run of codepoints becomes. a source with shape nil maps codepoints to glyph
ids one to one and kerns pair by pair. metrics are floats in device pixels,
y down from the pen on the baseline. a shaper's glyph id 0 is its missing
glyph, and a non-shaping source reports a codepoint it lacks by returning false.

Source: [`src/core/glyph.mach`](../../../src/core/glyph.mach)

| Type | | |
| :--- | :--- | :--- |
| [`LineMetrics`](#linemetrics) | `rec` | vertical metrics of a line at one px, in pixels |
| [`Glyph`](#glyph) | `rec` | what one glyph measures at one px |
| [`Shaped`](#shaped) | `rec` | one glyph a shaper placed, in run order |
| [`Source`](#source) | `rec` | a face blit draws text from, as functions over the source's own state |

| Functions | |
| :--- | :--- |
| [`line_height`](#line_height) | the height of one line box: ascent, descent and gap |

---

## Types

### LineMetrics

```mach
pub rec LineMetrics {
    ascent:  f32;
    descent: f32;
    gap:     f32;
}
```

vertical metrics of a line at one px, in pixels

| Field | Type | |
| :--- | :--- | :--- |
| `ascent` | `f32` | distance from the line's top to its baseline |
| `descent` | `f32` | distance from the baseline to the line's bottom, positive downward |
| `gap` | `f32` | extra space from one line's bottom to the next line's top |

### Glyph

```mach
pub rec Glyph {
    advance: f32;
    x0:      f32;
    y0:      f32;
    x1:      f32;
    y1:      f32;
    w:       u32;
    h:       u32;
}
```

what one glyph measures at one px

x0..y1 is the rect its bitmap covers on screen, relative to the pen on the
baseline, and w x h is the bitmap in texels. the two differ when a source
rasterises at another resolution than it lays out, as an oversampling face
does. a glyph with nothing to draw, such as a space, has w or h zero.

| Field | Type | |
| :--- | :--- | :--- |
| `advance` | `f32` | pen movement after the glyph, in pixels |
| `x0` | `f32` | left of the bitmap's rect from the pen, in pixels |
| `y0` | `f32` | top of the bitmap's rect from the baseline, in pixels (negative above) |
| `x1` | `f32` | right of the bitmap's rect from the pen, in pixels |
| `y1` | `f32` | bottom of the bitmap's rect from the baseline, in pixels |
| `w` | `u32` | bitmap width in texels |
| `h` | `u32` | bitmap height in texels |

### Shaped

```mach
pub rec Shaped {
    id:      u32;
    cluster: u32;
    advance: f32;
    dx:      f32;
    dy:      f32;
}
```

one glyph a shaper placed, in run order

the pen starts at the run's origin and moves by each glyph's advance in
turn. a glyph's bitmap is drawn at the pen offset by (dx, dy). kerning and
any other pair adjustment are already in the advances.

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u32` | glyph id, passed back to glyph and raster |
| `cluster` | `u32` | index in the run of the first codepoint the glyph came from, not decreasing along the run |
| `advance` | `f32` | pen movement after the glyph, in pixels |
| `dx` | `f32` | x offset of the glyph from the pen, in pixels |
| `dy` | `f32` | y offset of the glyph from the pen, in pixels, positive downward |

### Source

```mach
pub rec Source {
    self:   ptr;
    line:   fun(ptr, f32) LineMetrics;
    glyph:  fun(ptr, u32, f32, *Glyph) bool;
    kern:   fun(ptr, u32, u32, f32) f32;
    raster: fun(ptr, u32, f32, *u8, usize) bool;
    shape:  fun(ptr, *u32, usize, f32, *Shaped, usize) usize;
}
```

a face blit draws text from, as functions over the source's own state

every function takes `self` first. glyph and raster must agree: raster
writes exactly the w x h bitmap glyph reported for the same glyph id and
px. kern may be nil for a face without kerning, and shape nil for a face
whose glyph ids are its codepoints. blit never calls kern on a source that
shapes, since its shaper has already kerned.

shape writes at most cap glyphs to out and returns how many the run makes.
a run of n codepoints may make more glyphs than n, and a return above cap
asks blit to call it again with room for that many.

| Field | Type | |
| :--- | :--- | :--- |
| `self` | `ptr` | opaque pointer to the source's state, passed back to every function |
| `line` | `fun(ptr, f32) LineMetrics` | (self, px) -> the line metrics at px |
| `glyph` | `fun(ptr, u32, f32, *Glyph) bool` | (self, id, px, out) -> whether the face has the glyph, filling out when it does |
| `kern` | `fun(ptr, u32, u32, f32) f32` | (self, left, right, px) -> the pen adjustment between two glyph ids, in pixels, or nil for none |
| `raster` | `fun(ptr, u32, f32, *u8, usize) bool` | (self, id, px, coverage, stride) -> whether it wrote h rows of w coverage bytes, stride bytes apart |
| `shape` | `fun(ptr, *u32, usize, f32, *Shaped, usize) usize` | (self, run, n, px, out, cap) -> glyphs the n codepoints of run make, or nil to map codepoints one to one |

## Functions

### line_height

```mach
pub fun line_height(m: LineMetrics) f32
```

the height of one line box: ascent, descent and gap

| Parameter | |
| :--- | :--- |
| `m` | line metrics |
| **returns** | distance from one line's top to the next line's top, in pixels |


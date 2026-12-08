[blit](../README.md) / [core](README.md) / **text**

# blit.core.text

text: glyph sources, the glyph cache and atlas, and lines of utf-8 text

a Font names a face (a glyph source held here, 0 being the built-in bitmap)
and a size in logical pixels. the calls that take a scale k work in logical
pixels and rasterise at size * k, so text stays crisp at any interface
scale. a glyph is measured when first laid out, rasterised when first drawn,
and cached by face, glyph and device size.

Source: [`src/core/text.mach`](../../../src/core/text.mach)

Uses types from [`blit.core.atlas`](atlas.md), [`blit.core.color`](color.md), [`blit.core.draw`](draw.md), [`blit.core.glyph`](glyph.md), [`blit.core.tess`](tess.md).

| Type | | |
| :--- | :--- | :--- |
| [`Font`](#font) | `rec` | a face and a size in logical pixels |
| [`Placed`](#placed) | `rec` | a glyph ready to draw: its metrics and where its bitmap sits in the atlas |
| [`Text`](#text) | `rec` | the faces text draws from, with their glyph cache and atlas |

| Functions | |
| :--- | :--- |
| [`init`](#init) | open over the built-in bitmap face |
| [`free`](#free) | release the cache and atlas |
| [`set_face`](#set_face) | replace face 0, the default every font starts on, dropping cached glyphs |
| [`add_face`](#add_face) | hold one more face |
| [`begin_frame`](#begin_frame) | advance the atlas clock once per frame |
| [`next`](#next) | decode one codepoint at byte i |
| [`is_control`](#is_control) | whether a codepoint takes no space |
| [`shape`](#shape) | shape the first n bytes as one line into the run shaped() returns |
| [`shaped`](#shaped) | the run the last shape filled |
| [`covers`](#covers) | whether a font's face has its own glyph for a codepoint |
| [`place`](#place) | a glyph ready to draw at device size, rasterised on first use |
| [`missing`](#missing) | glyphs a source could not rasterise or the atlas could not hold |
| [`height`](#height) | the height of one line box in logical pixels |
| [`ascent`](#ascent) | the distance from a line box's top to its baseline in logical pixels |
| [`width_n`](#width_n) | the width of the widest line of the first n bytes in logical pixels |
| [`width`](#width) | the width of the widest line of a NUL-terminated string in logical pixels |
| [`step`](#step) | the width of one codepoint after another, for stepping a caret |
| [`index_at`](#index_at) | the byte boundary of a line nearest x logical pixels from its start |
| [`wrap`](#wrap) | the end of the line starting at byte i that fits w logical pixels, breaking after a space where it can |
| [`lines`](#lines) | how many lines the first n bytes take wrapped to w logical pixels |
| [`draw_line`](#draw_line) | draw the first n bytes of one line with its box's top-left at (x, y) |
| [`draw_text`](#draw_text) | draw text, one line per newline, with its top-left at (x, y) |
| [`draw_wrapped`](#draw_wrapped) | draw the first n bytes wrapped to w logical pixels |
| [`draw_fit`](#draw_fit) | draw one line cut to w logical pixels with an ellipsis where it overflows |
| [`draw_fit_n`](#draw_fit_n) | draw the first n bytes on one line cut to w logical pixels with an ellipsis where they overflow |
| [`number`](#number) | write v with a fixed number of decimal places into out, NUL-terminated |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `REPLACEMENT` | `u32` | `0xFFFD` | the codepoint drawn for bytes that are not valid utf-8 |
| `NEWLINE` | `u32` | `10` | the codepoint that ends a line |
| `SOURCE_MAX` | `usize` | `16` | most faces one Text holds |
| `NUMBER` | `usize` | `32` | bytes text.number writes at most, the terminator included |

## Types

### Font

```mach
pub rec Font {
    face: u32;
    size: f32;
}
```

a face and a size in logical pixels

| Field | Type | |
| :--- | :--- | :--- |
| `face` | `u32` | index of a face held by the Text, 0 for the built-in bitmap |
| `size` | `f32` | size in logical pixels |

### Placed

```mach
pub rec Placed {
    g:     blit.core.glyph.Glyph;
    drawn: u8;
    page:  u32;
    u0:    f32;
    v0:    f32;
    u1:    f32;
    v1:    f32;
    tl:    blit.core.tess.Uv;
    br:    blit.core.tess.Uv;
}
```

a glyph ready to draw: its metrics and where its bitmap sits in the atlas

| Field | Type | |
| :--- | :--- | :--- |
| `g` | `blit.core.glyph.Glyph` | the glyph's metrics at device size |
| `drawn` | `u8` | 1 when the bitmap is on an atlas page, 0 for nothing to draw |
| `page` | `u32` | the atlas page holding it |
| `u0` | `f32` | left u |
| `v0` | `f32` | top v |
| `u1` | `f32` | right u |
| `v1` | `f32` | bottom v |
| `tl` | `blit.core.tess.Uv` | the top-left uv packed for a vertex |
| `br` | `blit.core.tess.Uv` | the bottom-right uv packed for a vertex |

### Text

```mach
pub rec Text {
    a:       *std.allocator.Allocator;
    srcs:    [SOURCE_MAX]blit.core.glyph.Source;
    nsrc:    usize;
    atlas:   blit.core.atlas.Atlas;
    cache:   std.collections.map.Map[Key, Entry];
    scratch: *u8;
    cap:     usize;
    cps:     *u32;
    cps_cap: usize;
    run:     *blit.core.glyph.Shaped;
    run_cap: usize;
    hot:     *Hot;
    last:    Last;
    missing: usize;
    oom:     u8;
}
```

the faces text draws from, with their glyph cache and atlas

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator every buffer comes from |
| `srcs` | `[SOURCE_MAX]blit.core.glyph.Source` | the faces, nsrc of them held |
| `nsrc` | `usize` | the number of faces held |
| `atlas` | `blit.core.atlas.Atlas` | the atlas glyphs are packed into |
| `cache` | `std.collections.map.Map[Key, Entry]` | every glyph resolved, by face, id and device size |
| `scratch` | `*u8` | the raster buffer, cap bytes |
| `cap` | `usize` | the raster buffer's size |
| `cps` | `*u32` | the codepoints of the run being shaped, room for cps_cap |
| `cps_cap` | `usize` | the room in cps |
| `run` | `*blit.core.glyph.Shaped` | the glyphs the last shape made, room for run_cap |
| `run_cap` | `usize` | the room in run |
| `hot` | `*Hot` | HOT_SLOTS slots in front of the cache |
| `last` | `Last` | what the run was last shaped from, so the same line shapes once |
| `missing` | `usize` | glyphs a source could not rasterise or the atlas could not hold |
| `oom` | `u8` | 1 once an allocation failed |

## Functions

### init

```mach
pub fun init(f: *Text, a: *std.allocator.Allocator) err[std.allocator.Error]
```

open over the built-in bitmap face

| Parameter | |
| :--- | :--- |
| `f` | the text to open |
| `a` | the allocator every buffer comes from |
| **returns** | ok, or the allocator's refusal |

### free

```mach
pub fun free(f: *Text) err[std.allocator.Error]
```

release the cache and atlas

| Parameter | |
| :--- | :--- |
| `f` | the text |
| **returns** | ok, or the first refusal |

### set_face

```mach
pub fun set_face(f: *Text, src: blit.core.glyph.Source)
```

replace face 0, the default every font starts on, dropping cached glyphs

| Parameter | |
| :--- | :--- |
| `f` | the text |
| `src` | the new face |

### add_face

```mach
pub fun add_face(f: *Text, src: blit.core.glyph.Source) opt[u32]
```

hold one more face

| Parameter | |
| :--- | :--- |
| `f` | the text |
| `src` | the face |
| **returns** | its index, or none when SOURCE_MAX faces are held |

### begin_frame

```mach
pub fun begin_frame(f: *Text)
```

advance the atlas clock once per frame

| Parameter | |
| :--- | :--- |
| `f` | the text |

### next

```mach
#[inline("always")]
pub fun next(s: str, i: usize, n: usize, cp: *u32) usize
```

decode one codepoint at byte i

| Parameter | |
| :--- | :--- |
| `s` | the text |
| `i` | the byte to decode at |
| `n` | the length of s in bytes |
| `cp` | receives the codepoint, REPLACEMENT for an invalid sequence |
| **returns** | the bytes it took, 1 for an invalid sequence |

### is_control

```mach
#[inline("always")]
pub fun is_control(cp: u32) bool
```

whether a codepoint takes no space

| Parameter | |
| :--- | :--- |
| `cp` | the codepoint |
| **returns** | true for a control character other than NEWLINE |

### shape

```mach
pub fun shape(f: *Text, id: Font, scale: f32, s: str, n: usize) usize
```

shape the first n bytes as one line into the run shaped() returns

| Parameter | |
| :--- | :--- |
| `f` | the text |
| `id` | the font |
| `scale` | device pixels per logical pixel |
| `s` | the text |
| `n` | the number of bytes, newlines and control characters dropped |
| **returns** | the number of glyphs in the run |

### shaped

```mach
pub fun shaped(f: *Text) *blit.core.glyph.Shaped
```

the run the last shape filled

| Parameter | |
| :--- | :--- |
| `f` | the text |
| **returns** | the first shaped glyph |

### covers

```mach
pub fun covers(f: *Text, id: Font, scale: f32, cp: u32) bool
```

whether a font's face has its own glyph for a codepoint

| Parameter | |
| :--- | :--- |
| `f` | the text |
| `id` | the font |
| `scale` | device pixels per logical pixel |
| `cp` | the codepoint |
| **returns** | true when it draws without a fallback or missing glyph |

### place

```mach
pub fun place(f: *Text, id: Font, scale: f32, g: u32) Placed
```

a glyph ready to draw at device size, rasterised on first use

| Parameter | |
| :--- | :--- |
| `f` | the text |
| `id` | the font |
| `scale` | device pixels per logical pixel |
| `g` | the glyph id, as shaped |
| **returns** | the placed glyph |

### missing

```mach
pub fun missing(f: *Text) usize
```

glyphs a source could not rasterise or the atlas could not hold

| Parameter | |
| :--- | :--- |
| `f` | the text |
| **returns** | the count since the last set_face |

### height

```mach
pub fun height(t: *Text, f: Font, k: f32) f32
```

the height of one line box in logical pixels

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| **returns** | the height |

### ascent

```mach
pub fun ascent(t: *Text, f: Font, k: f32) f32
```

the distance from a line box's top to its baseline in logical pixels

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| **returns** | the ascent |

### width_n

```mach
pub fun width_n(t: *Text, f: Font, k: f32, s: str, n: usize) f32
```

the width of the widest line of the first n bytes in logical pixels

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| `s` | the text |
| `n` | the number of bytes |
| **returns** | the width |

### width

```mach
pub fun width(t: *Text, f: Font, k: f32, s: str) f32
```

the width of the widest line of a NUL-terminated string in logical pixels

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| `s` | the text |
| **returns** | the width, 0 for nil |

### step

```mach
pub fun step(t: *Text, f: Font, k: f32, left: u32, cp: u32) f32
```

the width of one codepoint after another, for stepping a caret

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| `left` | the codepoint before, 0 for none |
| `cp` | the codepoint |
| **returns** | its width in logical pixels |

### index_at

```mach
pub fun index_at(t: *Text, f: Font, k: f32, s: str, n: usize, x: f32) usize
```

the byte boundary of a line nearest x logical pixels from its start

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| `s` | the text |
| `n` | the number of bytes |
| `x` | the distance from the line's start |
| **returns** | the byte index, stopping at the first newline |

### wrap

```mach
pub fun wrap(t: *Text, f: Font, k: f32, s: str, n: usize, i: usize, w: f32, after: *usize) usize
```

the end of the line starting at byte i that fits w logical pixels, breaking
after a space where it can

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| `s` | the text |
| `n` | the number of bytes |
| `i` | the byte the line starts at |
| `w` | the width to fit |
| `after` | receives the byte the next line starts at |
| **returns** | the byte the line ends at, trailing blanks dropped |

### lines

```mach
pub fun lines(t: *Text, f: Font, k: f32, s: str, n: usize, w: f32) usize
```

how many lines the first n bytes take wrapped to w logical pixels

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `f` | the font |
| `k` | device pixels per logical pixel |
| `s` | the text |
| `n` | the number of bytes |
| `w` | the width to fit |
| **returns** | the line count, at least 1 |

### draw_line

```mach
pub fun draw_line(t: *Text, l: *blit.core.draw.List, f: Font, s: str, n: usize, x: f32, y: f32, c: blit.core.color.Color)
```

draw the first n bytes of one line with its box's top-left at (x, y)

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `l` | the draw list |
| `f` | the font |
| `s` | the text |
| `n` | the number of bytes |
| `x` | left, in logical pixels |
| `y` | top, in logical pixels |
| `c` | the color |

### draw_text

```mach
pub fun draw_text(t: *Text, l: *blit.core.draw.List, f: Font, s: str, x: f32, y: f32, c: blit.core.color.Color)
```

draw text, one line per newline, with its top-left at (x, y)

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `l` | the draw list |
| `f` | the font |
| `s` | the NUL-terminated text |
| `x` | left, in logical pixels |
| `y` | top, in logical pixels |
| `c` | the color |

### draw_wrapped

```mach
pub fun draw_wrapped(t: *Text, l: *blit.core.draw.List, f: Font, s: str, n: usize, x: f32, y: f32, w: f32, c: blit.core.color.Color) f32
```

draw the first n bytes wrapped to w logical pixels

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `l` | the draw list |
| `f` | the font |
| `s` | the text |
| `n` | the number of bytes |
| `x` | left, in logical pixels |
| `y` | top, in logical pixels |
| `w` | the width to wrap to |
| `c` | the color |
| **returns** | the height taken, one line for empty text |

### draw_fit

```mach
pub fun draw_fit(t: *Text, l: *blit.core.draw.List, f: Font, s: str, x: f32, y: f32, w: f32, c: blit.core.color.Color)
```

draw one line cut to w logical pixels with an ellipsis where it overflows

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `l` | the draw list |
| `f` | the font |
| `s` | the NUL-terminated text |
| `x` | left, in logical pixels |
| `y` | top, in logical pixels |
| `w` | the width to fit |
| `c` | the color |

### draw_fit_n

```mach
pub fun draw_fit_n(t: *Text, l: *blit.core.draw.List, f: Font, s: str, n: usize, x: f32, y: f32, w: f32, c: blit.core.color.Color)
```

draw the first n bytes on one line cut to w logical pixels with an ellipsis
where they overflow

| Parameter | |
| :--- | :--- |
| `t` | the text |
| `l` | the draw list |
| `f` | the font |
| `s` | the text |
| `n` | the number of bytes |
| `x` | left, in logical pixels |
| `y` | top, in logical pixels |
| `w` | the width to fit |
| `c` | the color |

### number

```mach
pub fun number(out: *[NUMBER]u8, v: f64, places: u8) str
```

write v with a fixed number of decimal places into out, NUL-terminated

| Parameter | |
| :--- | :--- |
| `out` | the buffer to write into |
| `v` | the number |
| `places` | the decimal places, at most 9 |
| **returns** | out as a string |


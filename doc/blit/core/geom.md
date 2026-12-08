[blit](../README.md) / [core](README.md) / **geom**

# blit.core.geom

points, rects, edges and corner radii in logical pixels, y down

Source: [`src/core/geom.mach`](../../../src/core/geom.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Vec2`](#vec2) | `rec` | a point or a 2d extent |
| [`Rect`](#rect) | `rec` | an axis-aligned rect from its top-left corner and size |
| [`Edges`](#edges) | `rec` | distances in from each side of a rect |
| [`Radii`](#radii) | `rec` | a radius per corner, clockwise from top-left |

| Functions | |
| :--- | :--- |
| [`vec2`](#vec2-1) | a point from its coordinates |
| [`rect`](#rect-1) | a rect from its top-left corner and size |
| [`span`](#span) | the rect spanning two corners in any order |
| [`edges`](#edges-1) | the same distance on every side |
| [`radii`](#radii-1) | the same radius on every corner |
| [`right`](#right) | the right edge of a rect |
| [`bottom`](#bottom) | the bottom edge of a rect |
| [`center`](#center) | the middle of a rect |
| [`empty`](#empty) | whether a rect has no area |
| [`contains`](#contains) | whether a point lies in a rect, right and bottom edges excluded |
| [`intersect`](#intersect) | the overlap of two rects, zero-sized when they do not meet |
| [`union`](#union) | the smallest rect holding both, an empty one ignored |
| [`inset`](#inset) | the rect moved in by d on every side, never negative in size |
| [`pad`](#pad) | the rect moved in by e, never negative in size |
| [`expand`](#expand) | the rect moved out by d on every side |
| [`offset`](#offset) | the rect moved by d |
| [`fit`](#fit) | corner radii made non-negative and scaled down together until they fit r |
| [`sharp`](#sharp) | whether no corner is rounded |
| [`scale_radii`](#scale_radii) | radii scaled by k |
| [`cut_left`](#cut_left) | cut a strip of width w off the left of r, shrinking r |
| [`cut_right`](#cut_right) | cut a strip of width w off the right of r, shrinking r |
| [`cut_top`](#cut_top) | cut a strip of height h off the top of r, shrinking r |
| [`cut_bottom`](#cut_bottom) | cut a strip of height h off the bottom of r, shrinking r |
| [`centered`](#centered) | a rect of size (w, h) centred in r |
| [`keep_inside`](#keep_inside) | r shifted to lie inside bounds where it fits |
| [`min`](#min) | the smaller of two numbers |
| [`max`](#max) | the larger of two numbers |
| [`clamp`](#clamp) | v held to a range |
| [`abs`](#abs) | the magnitude of a number |
| [`floor`](#floor) | the largest whole number not above v, for values within i64 range |
| [`ceil`](#ceil) | the smallest whole number not below v, for values within i64 range |
| [`round`](#round) | the nearest whole number, halves rounded up |
| [`lerp`](#lerp) | the number t of the way from a to b |

---

## Types

### Vec2

```mach
pub rec Vec2 {
    x: f32;
    y: f32;
}
```

a point or a 2d extent

| Field | Type | |
| :--- | :--- | :--- |
| `x` | `f32` | horizontal, rightward |
| `y` | `f32` | vertical, downward |

### Rect

```mach
pub rec Rect {
    x: f32;
    y: f32;
    w: f32;
    h: f32;
}
```

an axis-aligned rect from its top-left corner and size

| Field | Type | |
| :--- | :--- | :--- |
| `x` | `f32` | left edge |
| `y` | `f32` | top edge |
| `w` | `f32` | width |
| `h` | `f32` | height |

### Edges

```mach
pub rec Edges {
    l: f32;
    t: f32;
    r: f32;
    b: f32;
}
```

distances in from each side of a rect

| Field | Type | |
| :--- | :--- | :--- |
| `l` | `f32` | left |
| `t` | `f32` | top |
| `r` | `f32` | right |
| `b` | `f32` | bottom |

### Radii

```mach
pub rec Radii {
    tl: f32;
    tr: f32;
    br: f32;
    bl: f32;
}
```

a radius per corner, clockwise from top-left

| Field | Type | |
| :--- | :--- | :--- |
| `tl` | `f32` | top-left |
| `tr` | `f32` | top-right |
| `br` | `f32` | bottom-right |
| `bl` | `f32` | bottom-left |

## Functions

### vec2

```mach
pub fun vec2(x: f32, y: f32) Vec2
```

a point from its coordinates

| Parameter | |
| :--- | :--- |
| `x` | horizontal |
| `y` | vertical |
| **returns** | the point |

### rect

```mach
pub fun rect(x: f32, y: f32, w: f32, h: f32) Rect
```

a rect from its top-left corner and size

| Parameter | |
| :--- | :--- |
| `x` | left edge |
| `y` | top edge |
| `w` | width |
| `h` | height |
| **returns** | the rect |

### span

```mach
pub fun span(a: Vec2, b: Vec2) Rect
```

the rect spanning two corners in any order

| Parameter | |
| :--- | :--- |
| `a` | one corner |
| `b` | the opposite corner |
| **returns** | the rect between them |

### edges

```mach
pub fun edges(v: f32) Edges
```

the same distance on every side

| Parameter | |
| :--- | :--- |
| `v` | the distance |
| **returns** | edges of v all round |

### radii

```mach
pub fun radii(v: f32) Radii
```

the same radius on every corner

| Parameter | |
| :--- | :--- |
| `v` | the radius |
| **returns** | radii of v on every corner |

### right

```mach
pub fun right(r: Rect) f32
```

the right edge of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| **returns** | x + w |

### bottom

```mach
pub fun bottom(r: Rect) f32
```

the bottom edge of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| **returns** | y + h |

### center

```mach
pub fun center(r: Rect) Vec2
```

the middle of a rect

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| **returns** | its center point |

### empty

```mach
pub fun empty(r: Rect) bool
```

whether a rect has no area

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| **returns** | true when its width or height is not positive |

### contains

```mach
pub fun contains(r: Rect, p: Vec2) bool
```

whether a point lies in a rect, right and bottom edges excluded

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `p` | the point |
| **returns** | true when p is inside r |

### intersect

```mach
pub fun intersect(a: Rect, b: Rect) Rect
```

the overlap of two rects, zero-sized when they do not meet

| Parameter | |
| :--- | :--- |
| `a` | one rect |
| `b` | the other |
| **returns** | their overlap |

### union

```mach
pub fun union(a: Rect, b: Rect) Rect
```

the smallest rect holding both, an empty one ignored

| Parameter | |
| :--- | :--- |
| `a` | one rect |
| `b` | the other |
| **returns** | their bounding rect |

### inset

```mach
pub fun inset(r: Rect, d: f32) Rect
```

the rect moved in by d on every side, never negative in size

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `d` | the distance in |
| **returns** | the shrunk rect |

### pad

```mach
pub fun pad(r: Rect, e: Edges) Rect
```

the rect moved in by e, never negative in size

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `e` | the distance in from each side |
| **returns** | the shrunk rect |

### expand

```mach
pub fun expand(r: Rect, d: f32) Rect
```

the rect moved out by d on every side

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `d` | the distance out |
| **returns** | the grown rect |

### offset

```mach
pub fun offset(r: Rect, d: Vec2) Rect
```

the rect moved by d

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `d` | the shift |
| **returns** | the moved rect |

### fit

```mach
pub fun fit(r: Rect, q: Radii) Radii
```

corner radii made non-negative and scaled down together until they fit r

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `q` | the asked radii |
| **returns** | the radii that fit |

### sharp

```mach
pub fun sharp(q: Radii) bool
```

whether no corner is rounded

| Parameter | |
| :--- | :--- |
| `q` | the radii |
| **returns** | true when every radius is 0 or less |

### scale_radii

```mach
pub fun scale_radii(q: Radii, k: f32) Radii
```

radii scaled by k

| Parameter | |
| :--- | :--- |
| `q` | the radii |
| `k` | the scale |
| **returns** | every radius times k |

### cut_left

```mach
pub fun cut_left(r: *Rect, w: f32) Rect
```

cut a strip of width w off the left of r, shrinking r

| Parameter | |
| :--- | :--- |
| `r` | the rect to cut from |
| `w` | the strip width, clamped to r's |
| **returns** | the strip |

### cut_right

```mach
pub fun cut_right(r: *Rect, w: f32) Rect
```

cut a strip of width w off the right of r, shrinking r

| Parameter | |
| :--- | :--- |
| `r` | the rect to cut from |
| `w` | the strip width, clamped to r's |
| **returns** | the strip |

### cut_top

```mach
pub fun cut_top(r: *Rect, h: f32) Rect
```

cut a strip of height h off the top of r, shrinking r

| Parameter | |
| :--- | :--- |
| `r` | the rect to cut from |
| `h` | the strip height, clamped to r's |
| **returns** | the strip |

### cut_bottom

```mach
pub fun cut_bottom(r: *Rect, h: f32) Rect
```

cut a strip of height h off the bottom of r, shrinking r

| Parameter | |
| :--- | :--- |
| `r` | the rect to cut from |
| `h` | the strip height, clamped to r's |
| **returns** | the strip |

### centered

```mach
pub fun centered(r: Rect, w: f32, h: f32) Rect
```

a rect of size (w, h) centred in r

| Parameter | |
| :--- | :--- |
| `r` | the rect to centre in |
| `w` | width |
| `h` | height |
| **returns** | the centred rect |

### keep_inside

```mach
pub fun keep_inside(r: Rect, bounds: Rect) Rect
```

r shifted to lie inside bounds where it fits

| Parameter | |
| :--- | :--- |
| `r` | the rect |
| `bounds` | the rect to keep it in |
| **returns** | the shifted rect, top-left pinned when it does not fit |

### min

```mach
#[inline("always")]
pub fun min(a: f32, b: f32) f32
```

the smaller of two numbers

| Parameter | |
| :--- | :--- |
| `a` | one number |
| `b` | the other |
| **returns** | the smaller |

### max

```mach
#[inline("always")]
pub fun max(a: f32, b: f32) f32
```

the larger of two numbers

| Parameter | |
| :--- | :--- |
| `a` | one number |
| `b` | the other |
| **returns** | the larger |

### clamp

```mach
#[inline("always")]
pub fun clamp(v: f32, lo: f32, hi: f32) f32
```

v held to a range

| Parameter | |
| :--- | :--- |
| `v` | the number |
| `lo` | the lowest it may be |
| `hi` | the highest it may be |
| **returns** | v clamped to [lo, hi] |

### abs

```mach
pub fun abs(v: f32) f32
```

the magnitude of a number

| Parameter | |
| :--- | :--- |
| `v` | the number |
| **returns** | v without its sign |

### floor

```mach
#[inline("always")]
pub fun floor(v: f32) f32
```

the largest whole number not above v, for values within i64 range

| Parameter | |
| :--- | :--- |
| `v` | the number |
| **returns** | v rounded down |

### ceil

```mach
#[inline("always")]
pub fun ceil(v: f32) f32
```

the smallest whole number not below v, for values within i64 range

| Parameter | |
| :--- | :--- |
| `v` | the number |
| **returns** | v rounded up |

### round

```mach
#[inline("always")]
pub fun round(v: f32) f32
```

the nearest whole number, halves rounded up

| Parameter | |
| :--- | :--- |
| `v` | the number |
| **returns** | v rounded |

### lerp

```mach
pub fun lerp(a: f32, b: f32, t: f32) f32
```

the number t of the way from a to b

| Parameter | |
| :--- | :--- |
| `a` | at t 0 |
| `b` | at t 1 |
| `t` | how far, usually 0 to 1 |
| **returns** | a + (b - a) * t |


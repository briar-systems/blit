[blit](../README.md) / [core](README.md) / **color**

# blit.core.color

straight-alpha colors with components in [0, 1]

Source: [`src/core/color.mach`](../../../src/core/color.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Color`](#color) | `rec` | a straight-alpha color |
| [`Rgba8`](#rgba8) | `def` | a premultiplied color packed as rgba8, red in the low byte, as a vertex holds it |

| Functions | |
| :--- | :--- |
| [`rgba`](#rgba) | a color from its four channels |
| [`rgb`](#rgb) | an opaque color from its three color channels |
| [`hex`](#hex) | a color from 0xRRGGBBAA |
| [`mix`](#mix) | the color a fraction t of the way from a to b |
| [`fade`](#fade) | c with its alpha scaled by k |
| [`with_alpha`](#with_alpha) | c with its alpha replaced |
| [`premultiply`](#premultiply) | c with its color scaled by its alpha, as vertices carry it |
| [`pack`](#pack) | a premultiplied color packed for a vertex |
| [`unpack`](#unpack) | a packed color back as four channels, the inverse of pack |
| [`luma`](#luma) | relative luminance, for picking legible text over a fill |
| [`same`](#same) | whether two colors match channel for channel |

---

## Types

### Color

```mach
pub rec Color {
    r: f32;
    g: f32;
    b: f32;
    a: f32;
}
```

a straight-alpha color

| Field | Type | |
| :--- | :--- | :--- |
| `r` | `f32` | red, 0 to 1 |
| `g` | `f32` | green, 0 to 1 |
| `b` | `f32` | blue, 0 to 1 |
| `a` | `f32` | alpha, 0 to 1 |

### Rgba8

```mach
pub def Rgba8: u32
```

a premultiplied color packed as rgba8, red in the low byte, as a vertex holds it

## Functions

### rgba

```mach
#[inline("always")]
pub fun rgba(r: f32, g: f32, b: f32, a: f32) Color
```

a color from its four channels

| Parameter | |
| :--- | :--- |
| `r` | red, 0 to 1 |
| `g` | green, 0 to 1 |
| `b` | blue, 0 to 1 |
| `a` | alpha, 0 to 1 |
| **returns** | the color |

### rgb

```mach
pub fun rgb(r: f32, g: f32, b: f32) Color
```

an opaque color from its three color channels

| Parameter | |
| :--- | :--- |
| `r` | red, 0 to 1 |
| `g` | green, 0 to 1 |
| `b` | blue, 0 to 1 |
| **returns** | the color at full alpha |

### hex

```mach
pub fun hex(v: u32) Color
```

a color from 0xRRGGBBAA

| Parameter | |
| :--- | :--- |
| `v` | the packed channels, red in the top byte |
| **returns** | the color |

### mix

```mach
pub fun mix(a: Color, b: Color, t: f32) Color
```

the color a fraction t of the way from a to b

| Parameter | |
| :--- | :--- |
| `a` | at t 0 |
| `b` | at t 1 |
| `t` | how far, usually 0 to 1 |
| **returns** | the mixed color, channel by channel |

### fade

```mach
#[inline("always")]
pub fun fade(c: Color, k: f32) Color
```

c with its alpha scaled by k

| Parameter | |
| :--- | :--- |
| `c` | the color |
| `k` | the alpha scale |
| **returns** | c with alpha c.a * k |

### with_alpha

```mach
pub fun with_alpha(c: Color, a: f32) Color
```

c with its alpha replaced

| Parameter | |
| :--- | :--- |
| `c` | the color |
| `a` | the new alpha |
| **returns** | c with alpha a |

### premultiply

```mach
#[inline("always")]
pub fun premultiply(c: Color) Color
```

c with its color scaled by its alpha, as vertices carry it

| Parameter | |
| :--- | :--- |
| `c` | the straight-alpha color |
| **returns** | the premultiplied color |

### pack

```mach
#[inline("always")]
pub fun pack(c: Color) Rgba8
```

a premultiplied color packed for a vertex

| Parameter | |
| :--- | :--- |
| `c` | the premultiplied color |
| **returns** | the packed color |

### unpack

```mach
#[inline("always")]
pub fun unpack(c: Rgba8) Color
```

a packed color back as four channels, the inverse of pack

| Parameter | |
| :--- | :--- |
| `c` | the packed premultiplied color |
| **returns** | the premultiplied color, each channel a byte over 255 |

### luma

```mach
pub fun luma(c: Color) f32
```

relative luminance, for picking legible text over a fill

| Parameter | |
| :--- | :--- |
| `c` | the color |
| **returns** | its luminance, 0 to 1, alpha ignored |

### same

```mach
pub fun same(a: Color, b: Color) bool
```

whether two colors match channel for channel

| Parameter | |
| :--- | :--- |
| `a` | one color |
| `b` | the other |
| **returns** | true when every channel is equal |


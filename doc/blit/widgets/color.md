[blit](../README.md) / [widgets](README.md) / **color**

# blit.widgets.color

color helpers and widgets: hsv, hex text, a clickable swatch and an inline picker

Source: [`src/widgets/color.mach`](../../../src/widgets/color.mach)

Uses types from [`blit.core.color`](../core/color.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Hsv`](#hsv) | `rec` | a color as hue, saturation and value |

| Functions | |
| :--- | :--- |
| [`to_hsv`](#to_hsv) | the hsv of a color, alpha dropped |
| [`from_hsv`](#from_hsv) | the color of an hsv with alpha a |
| [`hex_text`](#hex_text) | c as #RRGGBB, or #RRGGBBAA when alpha is true, written into out |
| [`parse_hex`](#parse_hex) | the color of n bytes of RRGGBB or RRGGBBAA text, with or without a leading # |
| [`swatch`](#swatch) | a small chip of color c, a checker showing through its transparency |
| [`picker`](#picker) | an inline picker: a saturation and value square, a hue strip, an alpha strip when alpha holds, and the hex text labelled key |

---

## Types

### Hsv

```mach
pub rec Hsv {
    h: f32;
    s: f32;
    v: f32;
}
```

a color as hue, saturation and value

| Field | Type | |
| :--- | :--- | :--- |
| `h` | `f32` | hue, 0 to 1 around the wheel from red |
| `s` | `f32` | saturation, 0 to 1 |
| `v` | `f32` | value, 0 to 1 |

## Functions

### to_hsv

```mach
pub fun to_hsv(c: blit.core.color.Color) Hsv
```

the hsv of a color, alpha dropped

| Parameter | |
| :--- | :--- |
| `c` | the color |
| **returns** | its hue, saturation and value, hue 0 for grays |

### from_hsv

```mach
pub fun from_hsv(x: Hsv, a: f32) blit.core.color.Color
```

the color of an hsv with alpha a

| Parameter | |
| :--- | :--- |
| `x` | the hue, saturation and value |
| `a` | the alpha |
| **returns** | the color |

### hex_text

```mach
pub fun hex_text(c: blit.core.color.Color, alpha: bool, out: *[16]u8) str
```

c as #RRGGBB, or #RRGGBBAA when alpha is true, written into out

| Parameter | |
| :--- | :--- |
| `c` | the color |
| `alpha` | include the alpha byte |
| `out` | the buffer written, NUL terminated |
| **returns** | the text, pointing into out |

### parse_hex

```mach
pub fun parse_hex(s: str, n: usize) opt[blit.core.color.Color]
```

the color of n bytes of RRGGBB or RRGGBBAA text, with or without a leading #

| Parameter | |
| :--- | :--- |
| `s` | the text |
| `n` | its length in bytes |
| **returns** | the color, opaque for RRGGBB, or none when the text is not hex |

### swatch

```mach
pub fun swatch(u: *blit.core.ui.Ui, key: str, c: blit.core.color.Color) blit.core.ui.Response
```

a small chip of color c, a checker showing through its transparency

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the swatch's id |
| `c` | the color shown |
| **returns** | the swatch's response this frame |

### picker

```mach
pub fun picker(u: *blit.core.ui.Ui, key: str, c: *blit.core.color.Color, alpha: bool) blit.core.ui.Response
```

an inline picker: a saturation and value square, a hue strip, an alpha strip when alpha holds, and the hex text labelled key

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the picker's id and the hex field's label |
| `c` | the color picked |
| `alpha` | show an alpha strip and alpha in the hex text |
| **returns** | the picker's response, held while a strip drags and changed when c moved |


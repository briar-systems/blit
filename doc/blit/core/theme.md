[blit](../README.md) / [core](README.md) / **theme**

# blit.core.theme

the theme: a palette of color roles, the fonts and a few metrics

widgets draw from roles, never from colors of their own, and derive hover
and press shades from the role by fixed rules. a theme is a plain value:
assign fields to restyle, copy and push one to restyle part of a frame.

Source: [`src/core/theme.mach`](../../../src/core/theme.mach)

Uses types from [`blit.core.color`](color.md), [`blit.core.text`](text.md).

| Type | | |
| :--- | :--- | :--- |
| [`Theme`](#theme) | `rec` | a look: color roles, fonts and metrics |

| Functions | |
| :--- | :--- |
| [`dark`](#dark) | the dark theme, the default |
| [`light`](#light) | a light theme, the default with light surfaces and dark text |
| [`hover`](#hover) | a role shaded for the pointer over it, a tenth of the way to text |
| [`press`](#press) | a role shaded for a press held on it, a fifth of the way to text |
| [`selection`](#selection) | the highlight behind selected text, a neutral shade so the text stays readable |
| [`shade`](#shade) | a role shaded by interaction state, the shade every control fill takes |
| [`series`](#series) | the series color for index i of a chart, cycling the accents |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `DEFAULT` | `Theme` | `Theme{ background: color.Color{r: 0.060, g: 0.060, b: 0.060, a: 1.0}, surface: color.Color{r: 0.090, g: 0.090, b: 0.095, a: 1.0}, raised: color.Color{r: 0.200, g: 0.200, b: 0.210, a: 1.0}, overlay: color.Color{r: 0.080, g: 0.080, b: 0.080, a: 1.0}, primary: color.Color{r: 1.000, g: 0.000, b: 1.000, a: 1.0}, secondary: color.Color{r: 1.000, g: 0.700, b: 0.000, a: 1.0}, tertiary: color.Color{r: 0.000, g: 0.800, b: 1.000, a: 1.0}, text: color.Color{r: 1.000, g: 1.000, b: 1.000, a: 1.0}, muted: color.Color{r: 0.500, g: 0.500, b: 0.500, a: 1.0}, on_primary: color.Color{r: 1.000, g: 1.000, b: 1.000, a: 1.0}, border: color.Color{r: 0.245, g: 0.245, b: 0.280, a: 1.0}, shadow: color.Color{r: 0.000, g: 0.000, b: 0.000, a: 0.0}, success: color.Color{r: 0.300, g: 0.850, b: 0.400, a: 1.0}, warning: color.Color{r: 1.000, g: 0.800, b: 0.200, a: 1.0}, danger: color.Color{r: 1.000, g: 0.330, b: 0.330, a: 1.0}, font: text.Font{face: 0, size: 13.0}, mono: text.Font{face: 0, size: 13.0}, radius: 0.0, border_w: 1.0, pad: 8.0, gap: 4.0, unit: 19.0, bar: 14.0, motion: 0.08, item: 0.65 }` | the theme every ui starts with: dark, flat and pixel exact on the 7x13 face |

## Types

### Theme

```mach
pub rec Theme {
    background: blit.core.color.Color;
    surface:    blit.core.color.Color;
    raised:     blit.core.color.Color;
    overlay:    blit.core.color.Color;
    primary:    blit.core.color.Color;
    secondary:  blit.core.color.Color;
    tertiary:   blit.core.color.Color;
    text:       blit.core.color.Color;
    muted:      blit.core.color.Color;
    on_primary: blit.core.color.Color;
    border:     blit.core.color.Color;
    shadow:     blit.core.color.Color;
    success:    blit.core.color.Color;
    warning:    blit.core.color.Color;
    danger:     blit.core.color.Color;
    font:       blit.core.text.Font;
    mono:       blit.core.text.Font;
    radius:     f32;
    border_w:   f32;
    pad:        f32;
    gap:        f32;
    unit:       f32;
    bar:        f32;
    motion:     f32;
    item:       f32;
}
```

a look: color roles, fonts and metrics

| Field | Type | |
| :--- | :--- | :--- |
| `background` | `blit.core.color.Color` | behind everything |
| `surface` | `blit.core.color.Color` | panels, windows and other containers |
| `raised` | `blit.core.color.Color` | control frames at rest: buttons, tracks, fields, neutral |
| `overlay` | `blit.core.color.Color` | popups, menus, tooltips |
| `primary` | `blit.core.color.Color` | the accent, only on values and choices: marks, grabs, fills and chosen parts |
| `secondary` | `blit.core.color.Color` | a second accent, the second series of a chart |
| `tertiary` | `blit.core.color.Color` | a third accent, the third series of a chart |
| `text` | `blit.core.color.Color` | body text |
| `muted` | `blit.core.color.Color` | hints, captions and other quiet text |
| `on_primary` | `blit.core.color.Color` | text drawn over primary |
| `border` | `blit.core.color.Color` | outlines and separators |
| `shadow` | `blit.core.color.Color` | shadows under floating surfaces |
| `success` | `blit.core.color.Color` | good news |
| `warning` | `blit.core.color.Color` | caution |
| `danger` | `blit.core.color.Color` | destructive actions and errors |
| `font` | `blit.core.text.Font` | body text |
| `mono` | `blit.core.text.Font` | numbers and code |
| `radius` | `f32` | corner radius of controls and containers |
| `border_w` | `f32` | outline width of containers, controls have none |
| `pad` | `f32` | padding inside containers |
| `gap` | `f32` | space between items |
| `unit` | `f32` | frame height and the side of every square control |
| `bar` | `f32` | thickness of scroll bars |
| `motion` | `f32` | seconds hover and open transitions take, 0 for none |
| `item` | `f32` | share of a labelled row its frame takes, the label the rest |

## Functions

### dark

```mach
pub fun dark() Theme
```

the dark theme, the default

| Parameter | |
| :--- | :--- |
| **returns** | the theme |

### light

```mach
pub fun light() Theme
```

a light theme, the default with light surfaces and dark text

| Parameter | |
| :--- | :--- |
| **returns** | the theme |

### hover

```mach
pub fun hover(t: *Theme, c: blit.core.color.Color) blit.core.color.Color
```

a role shaded for the pointer over it, a tenth of the way to text

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `c` | the role's color |
| **returns** | the hover shade |

### press

```mach
pub fun press(t: *Theme, c: blit.core.color.Color) blit.core.color.Color
```

a role shaded for a press held on it, a fifth of the way to text

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `c` | the role's color |
| **returns** | the press shade |

### selection

```mach
pub fun selection(t: *Theme) blit.core.color.Color
```

the highlight behind selected text, a neutral shade so the text stays readable

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| **returns** | the selection color |

### shade

```mach
pub fun shade(t: *Theme, c: blit.core.color.Color, hot: bool, held: bool) blit.core.color.Color
```

a role shaded by interaction state, the shade every control fill takes

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `c` | the role's color |
| `hot` | the pointer is over the control |
| `held` | a press is held on it |
| **returns** | the shade for that state |

### series

```mach
pub fun series(t: *Theme, i: usize) blit.core.color.Color
```

the series color for index i of a chart, cycling the accents

| Parameter | |
| :--- | :--- |
| `t` | the theme |
| `i` | the series index |
| **returns** | its color |


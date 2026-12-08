[blit](../README.md) / [widgets](README.md) / **paint**

# blit.widgets.paint

the looks widgets share: control faces, surfaces and small marks

a custom widget draws with these to look native. every color comes from
the ui's theme.

Source: [`src/widgets/paint.mach`](../../../src/widgets/paint.mach)

Uses types from [`blit.core.color`](../core/color.md), [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Dir`](#dir) | `tag` | a direction an arrowhead points |

| Functions | |
| :--- | :--- |
| [`space`](#space) | the inset of a mark or grab inside its frame, a sixth of the unit in whole pixels |
| [`margin`](#margin) | the inset of text inside a frame, a quarter of the unit in whole pixels |
| [`item`](#item) | the width of a labelled frame in a row w wide: the theme's item share, in whole pixels |
| [`labelled`](#labelled) | split a row into its frame and a label on the right, drawing the label |
| [`cell`](#cell) | the unit square at the left of r, centred down it |
| [`mark`](#mark) | the mark inside a frame: the frame inset by space |
| [`track`](#track) | a frame with its first frac filled in the primary role |
| [`grab`](#grab) | the grab of a frame: a mark sized square centred at x, kept inside r, in c |
| [`lit`](#lit) | the color of a grab or mark in the primary role, brighter while hot |
| [`corner`](#corner) | the theme's corner radius, capped at half the short side of r |
| [`control`](#control) | the frame of a control at rest, hovered or held, in the raised role, borderless |
| [`fill`](#fill) | a filled rect in the theme's radius with the container border |
| [`accent`](#accent) | the frame of a part that is chosen, a selected segment, row, tab or option, in primary |
| [`surface`](#surface) | a container's background |
| [`overlay`](#overlay) | a floating surface's background with its shadow |
| [`title`](#title) | the title bar across the top unit of a floating surface r, inside its border, its title clear of left and right |
| [`close`](#close) | a close mark in the unit square r, its mark lit while hot |
| [`chevron`](#chevron) | a solid arrowhead of size s centred on p pointing along d |
| [`check`](#check) | a check mark filling r |
| [`cross`](#cross) | an x filling r, the mark of a close button |
| [`pin`](#pin) | a push pin filling r, the mark of a pin toggle |
| [`rule`](#rule) | a one-pixel rule across r's middle, horizontal when r is wider than tall |
| [`ink`](#ink) | the text color of a label on a control, on primary when chosen |

---

## Types

### Dir

```mach
pub tag Dir: u8 {
    right;
    down;
    left;
    up;
}
```

a direction an arrowhead points

| Case | Payload | |
| :--- | :--- | :--- |
| `right` |  | toward +x |
| `down` |  | toward +y |
| `left` |  | toward -x |
| `up` |  | toward -y |

## Functions

### space

```mach
pub fun space(u: *blit.core.ui.Ui) f32
```

the inset of a mark or grab inside its frame, a sixth of the unit in whole pixels

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the unit |
| **returns** | the inset in logical pixels, at least 1 |

### margin

```mach
pub fun margin(u: *blit.core.ui.Ui) f32
```

the inset of text inside a frame, a quarter of the unit in whole pixels

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the unit |
| **returns** | the inset in logical pixels, at least 1 |

### item

```mach
pub fun item(u: *blit.core.ui.Ui, w: f32) f32
```

the width of a labelled frame in a row w wide: the theme's item share, in whole pixels

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the share |
| `w` | the row's width |
| **returns** | the frame's width |

### labelled

```mach
pub fun labelled(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, s: str) blit.core.geom.Rect
```

split a row into its frame and a label on the right, drawing the label. without a label the frame takes the whole row

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the row |
| `s` | the label, or nil |
| **returns** | the frame |

### cell

```mach
pub fun cell(u: *blit.core.ui.Ui, r: blit.core.geom.Rect) blit.core.geom.Rect
```

the unit square at the left of r, centred down it

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the unit |
| `r` | the rect to sit in |
| **returns** | the square |

### mark

```mach
pub fun mark(u: *blit.core.ui.Ui, r: blit.core.geom.Rect) blit.core.geom.Rect
```

the mark inside a frame: the frame inset by space

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the inset |
| `r` | the frame |
| **returns** | the mark's rect |

### track

```mach
pub fun track(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, frac: f32, rs: blit.core.ui.Response)
```

a frame with its first frac filled in the primary role

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the frame |
| `frac` | the filled fraction, 0 to 1 |
| `rs` | the frame's response, for its shade |

### grab

```mach
pub fun grab(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, x: f32, c: blit.core.color.Color) blit.core.geom.Rect
```

the grab of a frame: a mark sized square centred at x, kept inside r, in c

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the frame |
| `x` | the grab's centre |
| `c` | the grab's color |
| **returns** | the grab's rect |

### lit

```mach
pub fun lit(u: *blit.core.ui.Ui, rs: blit.core.ui.Response) blit.core.color.Color
```

the color of a grab or mark in the primary role, brighter while hot

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the colors |
| `rs` | the control's response |
| **returns** | the color |

### corner

```mach
pub fun corner(u: *blit.core.ui.Ui, r: blit.core.geom.Rect) blit.core.geom.Radii
```

the theme's corner radius, capped at half the short side of r

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the radius |
| `r` | the rect to round |
| **returns** | the radii |

### control

```mach
pub fun control(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, rs: blit.core.ui.Response)
```

the frame of a control at rest, hovered or held, in the raised role, borderless

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the frame |
| `rs` | the control's response |

### fill

```mach
pub fun fill(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

a filled rect in the theme's radius with the container border

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the rect |
| `c` | the fill color |

### accent

```mach
pub fun accent(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, rs: blit.core.ui.Response)
```

the frame of a part that is chosen, a selected segment, row, tab or option, in primary

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the frame |
| `rs` | the part's response |

### surface

```mach
pub fun surface(u: *blit.core.ui.Ui, r: blit.core.geom.Rect)
```

a container's background

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the container's rect |

### overlay

```mach
pub fun overlay(u: *blit.core.ui.Ui, r: blit.core.geom.Rect)
```

a floating surface's background with its shadow

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the surface's rect |

### title

```mach
pub fun title(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, s: str, left: f32, right: f32)
```

the title bar across the top unit of a floating surface r, inside its border, its title clear of left and right

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the surface's rect |
| `s` | the title |
| `left` | room kept clear at the left |
| `right` | room kept clear at the right |

### close

```mach
pub fun close(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, rs: blit.core.ui.Response)
```

a close mark in the unit square r, its mark lit while hot

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the unit square |
| `rs` | the button's response |

### chevron

```mach
pub fun chevron(u: *blit.core.ui.Ui, p: blit.core.geom.Vec2, s: f32, d: Dir, c: blit.core.color.Color)
```

a solid arrowhead of size s centred on p pointing along d

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `p` | the centre |
| `s` | the size |
| `d` | the direction it points |
| `c` | the color |

### check

```mach
pub fun check(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

a check mark filling r

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the rect to fill |
| `c` | the color |

### cross

```mach
pub fun cross(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

an x filling r, the mark of a close button

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the rect to fill |
| `c` | the color |

### pin

```mach
pub fun pin(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

a push pin filling r, the mark of a pin toggle

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the rect to fill |
| `c` | the color |

### rule

```mach
pub fun rule(u: *blit.core.ui.Ui, r: blit.core.geom.Rect)
```

a one-pixel rule across r's middle, horizontal when r is wider than tall

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `r` | the rect to cross |

### ink

```mach
pub fun ink(u: *blit.core.ui.Ui, on: bool) blit.core.color.Color
```

the text color of a label on a control, on primary when chosen

| Parameter | |
| :--- | :--- |
| `u` | the ui whose theme sets the colors |
| `on` | the control is chosen |
| **returns** | the text color |


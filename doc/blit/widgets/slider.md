[blit](../README.md) / [widgets](README.md) / **slider**

# blit.widgets.slider

a horizontal slider over a range, its value inside the track and its label on the right

Source: [`src/widgets/slider.mach`](../../../src/widgets/slider.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Range`](#range) | `rec` | the values a slider or number moves through |

| Functions | |
| :--- | :--- |
| [`snap`](#snap) | v clamped to the range and snapped to its step |
| [`slider`](#slider) | a row-wide track whose grab follows v, dragged or stepped with the arrow keys |

---

## Types

### Range

```mach
pub rec Range {
    lo:     f32;
    hi:     f32;
    step:   f32;
    places: u8;
}
```

the values a slider or number moves through

| Field | Type | |
| :--- | :--- | :--- |
| `lo` | `f32` | one end of the range |
| `hi` | `f32` | the other end |
| `step` | `f32` | the step values snap to, 0 for none |
| `places` | `u8` | decimal places shown |

## Functions

### snap

```mach
pub fun snap(rg: Range, v: f32) f32
```

v clamped to the range and snapped to its step

| Parameter | |
| :--- | :--- |
| `rg` | the range to hold v to |
| `v` | the value to snap |
| **returns** | v inside rg on its step |

### slider

```mach
pub fun slider(u: *blit.core.ui.Ui, s: str, v: *f32, rg: Range) blit.core.ui.Response
```

a row-wide track whose grab follows v, dragged or stepped with the arrow keys

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the label, also the slider's id |
| `v` | the value the slider shows and moves |
| `rg` | the range v moves through |
| **returns** | the slider's response, changed when v moved |


[blit](../README.md) / [widgets](README.md) / **progress**

# blit.widgets.progress

a bar filled to a fraction, with an optional label over it

Source: [`src/widgets/progress.mach`](../../../src/widgets/progress.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`progress`](#progress) | a row-wide bar filled to frac, s centred over it when given |

---

## Functions

### progress

```mach
pub fun progress(u: *blit.core.ui.Ui, frac: f32, s: str) blit.core.ui.Response
```

a row-wide bar filled to frac, s centred over it when given

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `frac` | the filled fraction, 0 to 1 |
| `s` | the label over the bar, or nil |
| **returns** | the bar's response this frame |


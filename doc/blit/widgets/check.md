[blit](../README.md) / [widgets](README.md) / **check**

# blit.widgets.check

a check box that flips a bool

Source: [`src/widgets/check.mach`](../../../src/widgets/check.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`check`](#check) | a unit square box with its label on the right, flipping v when clicked |

---

## Functions

### check

```mach
pub fun check(u: *blit.core.ui.Ui, s: str, v: *bool) blit.core.ui.Response
```

a unit square box with its label on the right, flipping v when clicked

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the label, also the box's id |
| `v` | the bool the box shows and flips |
| **returns** | the box's response, changed when v flipped |


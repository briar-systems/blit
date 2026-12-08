[blit](../README.md) / [widgets](README.md) / **number**

# blit.widgets.number

a number dragged across or typed, its label on the right

dragging moves the value by the range's step per pixel, or a two-hundredth
of the range when it has none, a tenth as far while shift is held. the
arrows step it while it holds the focus. a double click or enter turns it
into a text entry, committed by enter or by losing the focus and cancelled
by escape.

Source: [`src/widgets/number.mach`](../../../src/widgets/number.mach)

Uses types from [`blit.core.ui`](../core/ui.md), [`blit.widgets.slider`](slider.md).

| Functions | |
| :--- | :--- |
| [`number`](#number) | a number dragged across or typed, changed when the value moves |

---

## Functions

### number

```mach
pub fun number(u: *blit.core.ui.Ui, label: str, v: *f32, rg: blit.widgets.slider.Range) blit.core.ui.Response
```

a number dragged across or typed, changed when the value moves

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `label` | the label on the right, also its id key |
| `v` | the value, moved in place |
| `rg` | the value's range |
| **returns** | the box's response, changed when the value moved and clicked on enter |


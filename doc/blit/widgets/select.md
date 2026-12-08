[blit](../README.md) / [widgets](README.md) / **select**

# blit.widgets.select

a dropdown choosing one of n options, its label on the right

a press on the box opens the list under it and a press on an option picks
it. while focused, up and down step the choice without opening the list.

Source: [`src/widgets/select.mach`](../../../src/widgets/select.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`select`](#select) | a dropdown over options, changed when the choice moves |

---

## Functions

### select

```mach
pub fun select(u: *blit.core.ui.Ui, label: str, choice: *usize, options: *str, n: usize) blit.core.ui.Response
```

a dropdown over options, changed when the choice moves

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `label` | the label on the right, also its id key |
| `choice` | the index of the chosen option, moved in place |
| `options` | the option texts |
| `n` | how many options there are |
| **returns** | the box's response, changed when the choice moved |


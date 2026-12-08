[blit](../README.md) / [widgets](README.md) / **segmented**

# blit.widgets.segmented

a row of joined buttons choosing one of n options

Source: [`src/widgets/segmented.mach`](../../../src/widgets/segmented.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`segmented`](#segmented) | n labels across the row, the chosen one in primary, changed when the choice moves |

---

## Functions

### segmented

```mach
pub fun segmented(u: *blit.core.ui.Ui, labels: *str, n: usize, choice: *usize) blit.core.ui.Response
```

n labels across the row, the chosen one in primary, changed when the choice moves

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `labels` | the option labels, the first also the row's id |
| `n` | how many labels |
| `choice` | the index of the chosen option |
| **returns** | the row's response, changed when choice moved |


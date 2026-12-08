[blit](../README.md) / [widgets](README.md) / **list**

# blit.widgets.list

a list of labels choosing one, on rows

Source: [`src/widgets/list.mach`](../../../src/widgets/list.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`list`](#list) | n labels in a viewport h tall with one selected, changed when the selection moves |

---

## Functions

### list

```mach
pub fun list(u: *blit.core.ui.Ui, key: str, items: *str, n: usize, selected: *usize, h: blit.core.ui.Size) blit.core.ui.Response
```

n labels in a viewport h tall with one selected, changed when the selection moves

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the list's id |
| `items` | the labels |
| `n` | how many labels |
| `selected` | the index of the selected label |
| `h` | the viewport's height |
| **returns** | the list's response, merged from its rows |


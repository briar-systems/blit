[blit](../README.md) / [widgets](README.md) / **radio**

# blit.widgets.radio

a radio button that sets a shared choice to its own value

Source: [`src/widgets/radio.mach`](../../../src/widgets/radio.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`radio`](#radio) | a round button with its label on the right, filled while choice holds value |

---

## Functions

### radio

```mach
pub fun radio(u: *blit.core.ui.Ui, s: str, choice: *usize, value: usize) blit.core.ui.Response
```

a round button with its label on the right, filled while choice holds value

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the label, also the button's id |
| `choice` | the shared choice |
| `value` | the value this button sets choice to |
| **returns** | the button's response, changed when choice moved to value |


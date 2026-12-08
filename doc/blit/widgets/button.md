[blit](../README.md) / [widgets](README.md) / **button**

# blit.widgets.button

a push button with a centred label

Source: [`src/widgets/button.mach`](../../../src/widgets/button.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`button`](#button) | a button as wide as its label, clicked on release over it or by enter or space |

---

## Functions

### button

```mach
pub fun button(u: *blit.core.ui.Ui, s: str) blit.core.ui.Response
```

a button as wide as its label, clicked on release over it or by enter or space

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the label, also the button's id |
| **returns** | the button's response this frame |


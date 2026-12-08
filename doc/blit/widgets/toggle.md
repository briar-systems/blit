[blit](../README.md) / [widgets](README.md) / **toggle**

# blit.widgets.toggle

an on/off switch sized to its label, the label on the right

Source: [`src/widgets/toggle.mach`](../../../src/widgets/toggle.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`toggle`](#toggle) | a two unit track whose grab slides to the on side, flipping v when clicked |

---

## Functions

### toggle

```mach
pub fun toggle(u: *blit.core.ui.Ui, s: str, v: *bool) blit.core.ui.Response
```

a two unit track whose grab slides to the on side, flipping v when clicked

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the label, also the switch's id |
| `v` | the bool the switch shows and flips |
| **returns** | the switch's response, changed when v flipped |


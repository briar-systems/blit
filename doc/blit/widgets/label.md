[blit](../README.md) / [widgets](README.md) / **label**

# blit.widgets.label

text in the flow: one line, or a paragraph wrapped to the width

Source: [`src/widgets/label.mach`](../../../src/widgets/label.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`label`](#label) | one line of text, a control row tall so it lines up with controls beside it |
| [`paragraph`](#paragraph) | text wrapped to the width of the frame, as tall as its lines |

---

## Functions

### label

```mach
pub fun label(u: *blit.core.ui.Ui, s: str) blit.core.ui.Response
```

one line of text, a control row tall so it lines up with controls beside it

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the text, also the label's id |
| **returns** | the label's response this frame |

### paragraph

```mach
pub fun paragraph(u: *blit.core.ui.Ui, s: str) blit.core.ui.Response
```

text wrapped to the width of the frame, as tall as its lines

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `s` | the text, also the paragraph's id |
| **returns** | the paragraph's response this frame |


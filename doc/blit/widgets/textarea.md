[blit](../README.md) / [widgets](README.md) / **textarea**

# blit.widgets.textarea

a multi-line text area editing a caller-owned buffer, wrapped to its width

editing is field's (blit.widgets.field), with enter inserting a newline.
up and down move the caret a visual line keeping its x, home and end keep
to the visual line, and the view scrolls to keep the caret shown, with the
wheel and a bar.

Source: [`src/widgets/textarea.mach`](../../../src/widgets/textarea.mach)

Uses types from [`blit.core.ui`](../core/ui.md), [`blit.widgets.field`](field.md).

| Functions | |
| :--- | :--- |
| [`textarea`](#textarea) | a text area h tall across the frame, changed when its text changes |

---

## Functions

### textarea

```mach
pub fun textarea(u: *blit.core.ui.Ui, key: str, b: *blit.widgets.field.Buffer, h: blit.core.ui.Size) blit.core.ui.Response
```

a text area h tall across the frame, changed when its text changes

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | its id key |
| `b` | the text, edited in place |
| `h` | its height |
| **returns** | its response, changed when the text changed |


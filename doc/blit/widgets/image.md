[blit](../README.md) / [widgets](README.md) / **image**

# blit.widgets.image

a host texture shown in a rect of the flow

Source: [`src/widgets/image.mach`](../../../src/widgets/image.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Functions | |
| :--- | :--- |
| [`image`](#image) | texture tex stretched whole and untinted over a w x h rect, clickable under key |

---

## Functions

### image

```mach
pub fun image(u: *blit.core.ui.Ui, key: str, tex: u64, w: blit.core.ui.Size, h: blit.core.ui.Size) blit.core.ui.Response
```

texture tex stretched whole and untinted over a w x h rect, clickable under key

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the image's id |
| `tex` | the host texture handle |
| `w` | the rect's width |
| `h` | the rect's height |
| **returns** | the image's response this frame |


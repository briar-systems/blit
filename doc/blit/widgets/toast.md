[blit](../README.md) / [widgets](README.md) / **toast**

# blit.widgets.toast

toasts: short notices stacked at the bottom right that fade out on their own

the caller owns a Toasts and posts into it, and the text is copied into
fixed buffers, so nothing allocates. show draws the live ones, newest at the
bottom, each fading in and out over FADE seconds. a click dismisses one.

Source: [`src/widgets/toast.mach`](../../../src/widgets/toast.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Toasts`](#toasts) | `rec` | the caller's set of toasts |

| Functions | |
| :--- | :--- |
| [`post`](#post) | post s for seconds from now, replacing the oldest toast when all are live |
| [`count`](#count) | how many toasts are live |
| [`show`](#show) | draw the live toasts stacked up from the bottom right corner |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `COUNT` | `usize` | `8` | most toasts shown at once, and the longest text one holds in bytes |
| `TEXT` | `usize` | `128` |  |
| `FADE` | `f64` | `0.25` | seconds a toast takes to fade in and out |
| `WIDTH` | `f32` | `320.0` | widest a toast grows before its text wraps |

## Types

### Toasts

```mach
pub rec Toasts {
    items: [COUNT]Toast;
}
```

the caller's set of toasts

| Field | Type | |
| :--- | :--- | :--- |
| `items` | `[COUNT]Toast` | every slot, live or not |

## Functions

### post

```mach
pub fun post(t: *Toasts, s: str, seconds: f32, now: f64)
```

post s for seconds from now, replacing the oldest toast when all are live

| Parameter | |
| :--- | :--- |
| `t` | the toasts to post into |
| `s` | the text, cut to fit TEXT |
| `seconds` | how long it shows |
| `now` | the current time |

### count

```mach
pub fun count(t: *Toasts) usize
```

how many toasts are live

| Parameter | |
| :--- | :--- |
| `t` | the toasts to count |
| **returns** | the live count |

### show

```mach
pub fun show(u: *blit.core.ui.Ui, t: *Toasts)
```

draw the live toasts stacked up from the bottom right corner

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `t` | the toasts to draw, expired and clicked ones made dead |


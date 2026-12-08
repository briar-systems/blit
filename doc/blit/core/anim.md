[blit](../README.md) / [core](README.md) / **anim**

# blit.core.anim

animated values: numbers easing toward a target over the theme's motion time

a value is kept by id, so a widget asks for it each frame with the target it
wants, and it eases out from where it stands. while one moves the ui asks the
host for another frame. a motion time of 0 snaps every value.

Source: [`src/core/anim.mach`](../../../src/core/anim.mach)

Uses types from [`blit.core.ui`](ui.md).

| Functions | |
| :--- | :--- |
| [`value`](#value) | the value an id eases toward target |
| [`fade`](#fade) | 0 to 1 as on turns true, 1 to 0 as it turns false |
| [`snap`](#snap) | jump an id's value to v with no easing |

---

## Functions

### value

```mach
pub fun value(u: *blit.core.ui.Ui, id: u64, target: f32) f32
```

the value an id eases toward target

| Parameter | |
| :--- | :--- |
| `u` | the ui to get the value from |
| `id` | the id of the value to get |
| `target` | the value to ease toward |
| **returns** | the value at this frame, eased toward target |

### fade

```mach
pub fun fade(u: *blit.core.ui.Ui, id: u64, on: bool) f32
```

0 to 1 as on turns true, 1 to 0 as it turns false

| Parameter | |
| :--- | :--- |
| `u` | the ui to get the value from |
| `id` | the id of the value to get |
| `on` | the state to fade toward |
| **returns** | the value at this frame |

### snap

```mach
pub fun snap(u: *blit.core.ui.Ui, id: u64, v: f32)
```

jump an id's value to v with no easing

| Parameter | |
| :--- | :--- |
| `u` | the ui holding the value |
| `id` | the id of the value |
| `v` | the value to jump to |


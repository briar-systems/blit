[blit](../README.md) / [widgets](README.md) / **dnd**

# blit.widgets.dnd

drag and drop: one typed payload in flight per ui

a source starts a drag once its control is held and the pointer has moved
past THRESHOLD, copying up to PAYLOAD_MAX bytes of payload, so a source may
hand over a record on its stack. the drag belongs to the ui, not the
source, and lives in the state store under a fixed id, so it reaches
targets in any container or layer. a target names the kind it takes, and
kinds compare as strings. the frame the button is released is the drop
frame: a target under the pointer reports dropped, and the next frame the
drag is gone whether a target took it or not. escape cancels a drag.

Source: [`src/widgets/dnd.mach`](../../../src/widgets/dnd.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Drop`](#drop) | `rec` | what a target saw this frame |

| Functions | |
| :--- | :--- |
| [`source`](#source) | make rs a drag source of n payload bytes at data |
| [`dragging`](#dragging) | whether a drag of kind is in flight, the drop frame included |
| [`peek`](#peek) | the payload of a drag of kind in flight |
| [`released`](#released) | whether a drag of kind is released this frame, wherever it is |
| [`target`](#target) | a drop target over r taking drags of kind, highlighted while one hovers it |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `THRESHOLD` | `f32` | `4.0` | logical pixels the pointer moves while held before a drag starts |
| `PAYLOAD_MAX` | `usize` | `512` | most payload bytes a drag carries |

## Types

### Drop

```mach
pub rec Drop {
    hovering: bool;
    dropped:  bool;
    data:     ptr;
    n:        usize;
}
```

what a target saw this frame

| Field | Type | |
| :--- | :--- | :--- |
| `hovering` | `bool` | a drag of its kind is over it |
| `dropped` | `bool` | that drag was released over it this frame |
| `data` | `ptr` | the payload, valid this frame |
| `n` | `usize` | payload bytes |

## Functions

### source

```mach
pub fun source(u: *blit.core.ui.Ui, rs: blit.core.ui.Response, kind: str, data: ptr, n: usize, label: str) bool
```

make rs a drag source of n payload bytes at data

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `rs` | the response of the source control |
| `kind` | the payload's kind, matched by targets |
| `data` | the payload, copied when the drag starts |
| `n` | payload bytes, cut to PAYLOAD_MAX |
| `label` | shown by the pointer while dragging, or nil |
| **returns** | true while its drag flies |

### dragging

```mach
pub fun dragging(u: *blit.core.ui.Ui, kind: str) bool
```

whether a drag of kind is in flight, the drop frame included

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `kind` | the kind to match |
| **returns** | true while one flies |

### peek

```mach
pub fun peek(u: *blit.core.ui.Ui, kind: str) ptr
```

the payload of a drag of kind in flight

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `kind` | the kind to match |
| **returns** | the payload, or nil |

### released

```mach
pub fun released(u: *blit.core.ui.Ui, kind: str) bool
```

whether a drag of kind is released this frame, wherever it is

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `kind` | the kind to match |
| **returns** | true on the drop frame |

### target

```mach
pub fun target(u: *blit.core.ui.Ui, r: blit.core.geom.Rect, kind: str) Drop
```

a drop target over r taking drags of kind, highlighted while one hovers it

| Parameter | |
| :--- | :--- |
| `u` | the ui |
| `r` | the target's rect |
| `kind` | the kind it takes |
| **returns** | what the target saw this frame |


[blit](../README.md) / [widgets](README.md) / **tree**

# blit.widgets.tree

a tree over a caller's data, read lazily through a source, on rows

the tree copies and allocates nothing of the data: each frame it walks the
open nodes depth first through the source, counting rows, then walks again
drawing only the rows inside the viewport. a node is open while the state
store holds a pinned entry for it, so the sweep never closes a node whose
ancestor is collapsed. the cost of a frame is linear in the children of
open nodes and the visible rows, never in the whole data.

Source: [`src/widgets/tree.mach`](../../../src/widgets/tree.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Node`](#node) | `rec` | one node a source hands out |
| [`Source`](#source) | `rec` | the caller's data, the root being key 0 |

| Functions | |
| :--- | :--- |
| [`is_open`](#is_open) | whether a node of the tree with id tid is open |
| [`set_open`](#set_open) | open or close a node of the tree with id tid |
| [`view`](#view) | the tree of src in a viewport h tall, the selection a node key in @selected, 0 for none |

---

## Types

### Node

```mach
pub rec Node {
    key:   u64;
    label: str;
    leaf:  bool;
}
```

one node a source hands out

| Field | Type | |
| :--- | :--- | :--- |
| `key` | `u64` | unique in the tree and never 0 |
| `label` | `str` | the node's label |
| `leaf` | `bool` | it can have no children |

### Source

```mach
pub rec Source {
    self:  ptr;
    count: fun(ptr, u64) usize;
    child: fun(ptr, u64, usize) Node;
}
```

the caller's data, the root being key 0

| Field | Type | |
| :--- | :--- | :--- |
| `self` | `ptr` | the caller's state, passed to both functions |
| `count` | `fun(ptr, u64) usize` | how many children a node has |
| `child` | `fun(ptr, u64, usize) Node` | the i-th child of a node |

## Functions

### is_open

```mach
pub fun is_open(u: *blit.core.ui.Ui, tid: u64, key: u64) bool
```

whether a node of the tree with id tid is open

| Parameter | |
| :--- | :--- |
| `u` | the ui holding the state |
| `tid` | the tree's id |
| `key` | the node's key |
| **returns** | whether it is open |

### set_open

```mach
pub fun set_open(u: *blit.core.ui.Ui, tid: u64, key: u64, on: bool)
```

open or close a node of the tree with id tid

| Parameter | |
| :--- | :--- |
| `u` | the ui holding the state |
| `tid` | the tree's id |
| `key` | the node's key |
| `on` | open it, else close it |

### view

```mach
pub fun view(u: *blit.core.ui.Ui, key: str, src: *Source, selected: *u64, h: blit.core.ui.Size) blit.core.ui.Response
```

the tree of src in a viewport h tall, the selection a node key in @selected, 0 for none

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the tree's id |
| `src` | the caller's data |
| `selected` | the selected node's key, 0 for none |
| `h` | the viewport's height |
| **returns** | the tree's response, changed when the selection moved |


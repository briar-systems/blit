[blit](../README.md) / [widgets](README.md) / **persist**

# blit.widgets.persist

saving and loading kept state as bytes: window places and dock layouts

state lives in the store as plain records under ids, so saving copies the
records of chosen kinds into a byte blob the app stores however it likes,
and loading puts them back, pinned, for widgets to find when they next
draw. a kind is named by a stable string, so a blob outlives builds, and a
record whose size changed is skipped rather than misread. settle clears
what only meant something in the frame a record was saved in, such as
frame stamps. an app adds kinds of its own by passing them with the
built-in ones to save_kinds and load_kinds.

the blob is the bytes "BLIT", a u32 version, then per record its kind's
name hash (u64), its id (u64), its size (u32), 4 bytes of padding and its
bytes, all in the host's byte order.

Source: [`src/widgets/persist.mach`](../../../src/widgets/persist.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Kind`](#kind) | `rec` | a kind of record to save and load |

| Functions | |
| :--- | :--- |
| [`save`](#save) | append the window and dock layout to out |
| [`load`](#load) | put back a layout save wrote |
| [`save_kinds`](#save_kinds) | append every kept record of the nk kinds at kinds to out |
| [`load_kinds`](#load_kinds) | put back the records of the nk kinds at kinds from a blob, pinned, skipping kinds it does not know |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `VERSION` | `u32` | `1` | the blob format version |
| `LAYOUT` | `[4]Kind` | `[4]Kind{WINDOW_KIND, SPACE_KIND, NODE_KIND, DOCKED_KIND}` | the kinds that make up a layout: floating windows, dock spaces, their nodes and the windows docked in them |

## Types

### Kind

```mach
pub rec Kind {
    name:   str;
    kind:   u64;
    size:   usize;
    align:  usize;
    settle: fun(ptr);
}
```

a kind of record to save and load

| Field | Type | |
| :--- | :--- | :--- |
| `name` | `str` | stable across builds, as the blob names kinds by its hash |
| `kind` | `u64` | the record's $type_id, which holds within one build |
| `size` | `usize` | the record's $size_of |
| `align` | `usize` | the record's $align_of |
| `settle` | `fun(ptr)` | clears what held only in the frame the record was saved in, or nil |

## Functions

### save

```mach
pub fun save(u: *blit.core.ui.Ui, out: *std.collections.vector.Vector[u8]) bool
```

append the window and dock layout to out

| Parameter | |
| :--- | :--- |
| `u` | the ui whose layout to save |
| `out` | the vector to append the blob to |
| **returns** | false when the allocator refuses |

### load

```mach
pub fun load(u: *blit.core.ui.Ui, b: *u8, n: usize) bool
```

put back a layout save wrote

| Parameter | |
| :--- | :--- |
| `u` | the ui to load into |
| `b` | the blob |
| `n` | bytes in the blob |
| **returns** | false when b is not a blob or is cut short |

### save_kinds

```mach
pub fun save_kinds(u: *blit.core.ui.Ui, kinds: *Kind, nk: usize, out: *std.collections.vector.Vector[u8]) bool
```

append every kept record of the nk kinds at kinds to out

| Parameter | |
| :--- | :--- |
| `u` | the ui whose records to save |
| `kinds` | the kinds to save |
| `nk` | how many kinds |
| `out` | the vector to append the blob to |
| **returns** | false when the allocator refuses |

### load_kinds

```mach
pub fun load_kinds(u: *blit.core.ui.Ui, kinds: *Kind, nk: usize, b: *u8, n: usize) bool
```

put back the records of the nk kinds at kinds from a blob, pinned, skipping
kinds it does not know

| Parameter | |
| :--- | :--- |
| `u` | the ui to load into |
| `kinds` | the kinds to recognise |
| `nk` | how many kinds |
| `b` | the blob |
| `n` | bytes in the blob |
| **returns** | false when b is not a blob, is cut short or the store runs out |


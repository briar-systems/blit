[blit](../README.md) / [core](README.md) / **state**

# blit.core.state

state that outlives a frame, kept by widget id and type

get[T] hands back the T an id keeps, zeroed the first time. one id can keep
several types, each its own allocation, so a pointer stays valid while its
entry lives. an entry no frame reached for max_age frames is dropped at the
end of a frame unless pinned, so state of widgets that stopped drawing does
not pile up. when the allocator refuses, get hands back a zeroed scratch
block and sets oom, so a widget draws its default rather than failing.

Source: [`src/core/state.mach`](../../../src/core/state.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Store`](#store) | `rec` | every kept block, by id and type |

| Functions | |
| :--- | :--- |
| [`init`](#init) | set up an empty store |
| [`free`](#free) | release every kept block and the table |
| [`get`](#get) | the T an id keeps, zeroed the first time it is asked for |
| [`find_of`](#find_of) | the T an id keeps, or nil when it keeps none, without creating one |
| [`drop`](#drop) | forget the T an id keeps |
| [`next`](#next) | the next T kept after cursor, or nil past the last |
| [`pin`](#pin) | keep the T an id keeps even while no frame reaches it |
| [`raw`](#raw) | the block an id keeps for kind, made zeroed when missing |
| [`next_raw`](#next_raw) | the next block of kind kept after cursor, or nil past the last |
| [`pin_raw`](#pin_raw) | keep the block an id keeps for kind even while no frame reaches it |
| [`sweep`](#sweep) | drop entries left unreached for max_age frames and start the next frame |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_AGE` | `u64` | `120` | frames an unreached entry lives before a sweep drops it |

## Types

### Store

```mach
pub rec Store {
    a:       *std.allocator.Allocator;
    slots:   *Entry;
    cap:     usize;
    len:     usize;
    frame:   u64;
    max_age: u64;
    oom:     bool;
    scratch: Scratch;
}
```

every kept block, by id and type

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator blocks and the table come from |
| `slots` | `*Entry` | the table, cap slots, a power of two |
| `cap` | `usize` | how many slots |
| `len` | `usize` | how many slots are used |
| `frame` | `u64` | the current frame |
| `max_age` | `u64` | frames an unreached entry lives |
| `oom` | `bool` | an allocation was refused |
| `scratch` | `Scratch` | the fallback block |

## Functions

### init

```mach
pub fun init(s: *Store, a: *std.allocator.Allocator)
```

set up an empty store

| Parameter | |
| :--- | :--- |
| `s` | the store |
| `a` | the allocator to keep blocks in |

### free

```mach
pub fun free(s: *Store) err[std.allocator.Error]
```

release every kept block and the table

| Parameter | |
| :--- | :--- |
| `s` | the store |
| **returns** | the first error the allocator gave, if any |

### get

```mach
pub fun get[T](s: *Store, id: u64) *T
```

the T an id keeps, zeroed the first time it is asked for

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `s` | the store |
| `id` | the id |
| **returns** | the kept T, or the zeroed scratch block when the allocator refuses |

### find_of

```mach
pub fun find_of[T](s: *Store, id: u64) *T
```

the T an id keeps, or nil when it keeps none, without creating one

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `s` | the store |
| `id` | the id |
| **returns** | the kept T, or nil |

### drop

```mach
pub fun drop[T](s: *Store, id: u64)
```

forget the T an id keeps

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `s` | the store |
| `id` | the id |

### next

```mach
pub fun next[T](s: *Store, cursor: *usize) *T
```

the next T kept after cursor, or nil past the last

entries must not be added or dropped while walking.

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `s` | the store |
| `cursor` | the walk's position, 0 to start |
| **returns** | the next kept T, or nil |

### pin

```mach
pub fun pin[T](s: *Store, id: u64, on: bool)
```

keep the T an id keeps even while no frame reaches it

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `s` | the store |
| `id` | the id |
| `on` | pin or unpin |

### raw

```mach
pub fun raw(s: *Store, id: u64, kind: u64, size: usize, align: usize) ptr
```

the block an id keeps for kind, made zeroed when missing

get[T] is the typed form. this one serves code that handles kinds as data,
as saving does.

| Parameter | |
| :--- | :--- |
| `s` | the store |
| `id` | the id |
| `kind` | the type id |
| `size` | the block's size in bytes |
| `align` | its alignment |
| **returns** | the block, or nil when the allocator refuses |

### next_raw

```mach
pub fun next_raw(s: *Store, kind: u64, cursor: *usize, id: *u64) ptr
```

the next block of kind kept after cursor, or nil past the last

| Parameter | |
| :--- | :--- |
| `s` | the store |
| `kind` | the type id |
| `cursor` | the walk's position, 0 to start |
| `id` | set to the id that keeps the block |
| **returns** | the next block, or nil |

### pin_raw

```mach
pub fun pin_raw(s: *Store, id: u64, kind: u64, on: bool)
```

keep the block an id keeps for kind even while no frame reaches it

| Parameter | |
| :--- | :--- |
| `s` | the store |
| `id` | the id |
| `kind` | the type id |
| `on` | pin or unpin |

### sweep

```mach
pub fun sweep(s: *Store)
```

drop entries left unreached for max_age frames and start the next frame

| Parameter | |
| :--- | :--- |
| `s` | the store |


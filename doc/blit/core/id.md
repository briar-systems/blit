[blit](../README.md) / [core](README.md) / **id**

# blit.core.id

widget ids: 64-bit hashes of keys under a parent scope, never zero

Source: [`src/core/id.mach`](../../../src/core/id.mach)

| Functions | |
| :--- | :--- |
| [`of_n`](#of_n) | the id of the first n bytes of a key under a parent |
| [`of`](#of) | the id of a string key under a parent |
| [`of_int`](#of_int) | the id of an integer key under a parent, for rows and other repeated items |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `ROOT` | `u64` | `fnv.FNV_OFFSET` | the scope every frame starts in |

## Functions

### of_n

```mach
pub fun of_n(parent: u64, s: str, n: usize) u64
```

the id of the first n bytes of a key under a parent

| Parameter | |
| :--- | :--- |
| `parent` | the scope id |
| `s` | the key bytes |
| `n` | how many bytes of s to hash |
| **returns** | the id |

### of

```mach
pub fun of(parent: u64, s: str) u64
```

the id of a string key under a parent

| Parameter | |
| :--- | :--- |
| `parent` | the scope id |
| `s` | the key, nil for the parent's own id |
| **returns** | the id |

### of_int

```mach
pub fun of_int(parent: u64, n: u64) u64
```

the id of an integer key under a parent, for rows and other repeated items

| Parameter | |
| :--- | :--- |
| `parent` | the scope id |
| `n` | the key |
| **returns** | the id |


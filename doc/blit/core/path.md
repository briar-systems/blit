[blit](../README.md) / [core](README.md) / **path**

# blit.core.path

a vector path of lines and quadratic and cubic curves, flattened when drawn

a fill takes the nonzero rule, so a hole is a contour wound against its
outline. the same commands also travel as path data, a flat f32 stream of
verb then coordinates (2 for MOVE and LINE, 4 for QUAD, 6 for CUBIC, none
for CLOSE) that can sit in a constant array.

Source: [`src/core/path.mach`](../../../src/core/path.mach)

| Type | | |
| :--- | :--- | :--- |
| [`Op`](#op) | `rec` | one path command |
| [`Path`](#path) | `rec` | a list of path commands |

| Functions | |
| :--- | :--- |
| [`init`](#init) | an empty path whose commands grow from a |
| [`free`](#free) | release the commands |
| [`reset`](#reset) | drop every command and the oom flag, keeping capacity |
| [`move`](#move) | start a new contour at (x, y) |
| [`line`](#line) | extend the contour with a line to (x, y) |
| [`quad`](#quad) | extend the contour with a quadratic curve through (cx, cy) to (x, y) |
| [`cubic`](#cubic) | extend the contour with a cubic curve through (cx0, cy0) and (cx1, cy1) to (x, y) |
| [`close`](#close) | close the contour with a line back to where it started |
| [`len`](#len) | number of commands in the path |
| [`at`](#at) | command i of the path |
| [`decode`](#decode) | read the command at offset i of path data |
| [`valid`](#valid) | whether path data is whole: every verb known and followed by all its coordinates |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MOVE` | `u8` | `0` | start a contour at (x, y) |
| `LINE` | `u8` | `1` | a line to (x, y) |
| `QUAD` | `u8` | `2` | a quadratic curve through control (cx0, cy0) to (x, y) |
| `CUBIC` | `u8` | `3` | a cubic curve through controls (cx0, cy0) and (cx1, cy1) to (x, y) |
| `CLOSE` | `u8` | `4` | close the contour with a line back to its start |

## Types

### Op

```mach
pub rec Op {
    verb: u8;
    x:    f32;
    y:    f32;
    cx0:  f32;
    cy0:  f32;
    cx1:  f32;
    cy1:  f32;
}
```

one path command

| Field | Type | |
| :--- | :--- | :--- |
| `verb` | `u8` | MOVE, LINE, QUAD, CUBIC or CLOSE |
| `x` | `f32` | end point x |
| `y` | `f32` | end point y |
| `cx0` | `f32` | first control x, for QUAD and CUBIC |
| `cy0` | `f32` | first control y, for QUAD and CUBIC |
| `cx1` | `f32` | second control x, for CUBIC |
| `cy1` | `f32` | second control y, for CUBIC |

### Path

```mach
pub rec Path {
    ops: std.collections.vector.Vector[Op];
    oom: u8;
}
```

a list of path commands

| Field | Type | |
| :--- | :--- | :--- |
| `ops` | `std.collections.vector.Vector[Op]` | the commands, in order |
| `oom` | `u8` | 1 if a command could not be appended, else 0 |

## Functions

### init

```mach
pub fun init(a: *std.allocator.Allocator) Path
```

an empty path whose commands grow from a

| Parameter | |
| :--- | :--- |
| `a` | allocator backing the commands |
| **returns** | the path, owning nothing until the first command |

### free

```mach
pub fun free(p: *Path) err[std.allocator.Error]
```

release the commands

| Parameter | |
| :--- | :--- |
| `p` | path to free |
| **returns** | ok, or the allocator's refusal with the path still owning its commands |

### reset

```mach
pub fun reset(p: *Path)
```

drop every command and the oom flag, keeping capacity

| Parameter | |
| :--- | :--- |
| `p` | path to reset |

### move

```mach
pub fun move(p: *Path, x: f32, y: f32)
```

start a new contour at (x, y)

| Parameter | |
| :--- | :--- |
| `p` | path |
| `x` | x in pixels |
| `y` | y in pixels |

### line

```mach
pub fun line(p: *Path, x: f32, y: f32)
```

extend the contour with a line to (x, y)

| Parameter | |
| :--- | :--- |
| `p` | path |
| `x` | x in pixels |
| `y` | y in pixels |

### quad

```mach
pub fun quad(p: *Path, cx: f32, cy: f32, x: f32, y: f32)
```

extend the contour with a quadratic curve through (cx, cy) to (x, y)

| Parameter | |
| :--- | :--- |
| `p` | path |
| `cx` | control x in pixels |
| `cy` | control y in pixels |
| `x` | end x in pixels |
| `y` | end y in pixels |

### cubic

```mach
pub fun cubic(p: *Path, cx0: f32, cy0: f32, cx1: f32, cy1: f32, x: f32, y: f32)
```

extend the contour with a cubic curve through (cx0, cy0) and (cx1, cy1) to
(x, y)

| Parameter | |
| :--- | :--- |
| `p` | path |
| `cx0` | first control x in pixels |
| `cy0` | first control y in pixels |
| `cx1` | second control x in pixels |
| `cy1` | second control y in pixels |
| `x` | end x in pixels |
| `y` | end y in pixels |

### close

```mach
pub fun close(p: *Path)
```

close the contour with a line back to where it started

| Parameter | |
| :--- | :--- |
| `p` | path |

### len

```mach
pub fun len(p: *Path) usize
```

number of commands in the path

| Parameter | |
| :--- | :--- |
| `p` | path |
| **returns** | command count |

### at

```mach
pub fun at(p: *Path, i: usize) Op
```

command i of the path

| Parameter | |
| :--- | :--- |
| `p` | path |
| `i` | command index below len |
| **returns** | the command |

### decode

```mach
pub fun decode(data: *f32, n: usize, i: usize, out: *Op) usize
```

read the command at offset i of path data

| Parameter | |
| :--- | :--- |
| `data` | the stream |
| `n` | floats in the stream |
| `i` | offset of a command's verb |
| `out` | receives the command |
| **returns** | floats the command takes, 0 at the end of the stream or where it is malformed |

### valid

```mach
pub fun valid(data: *f32, n: usize) bool
```

whether path data is whole: every verb known and followed by all its
coordinates

| Parameter | |
| :--- | :--- |
| `data` | the stream |
| `n` | floats in the stream |
| **returns** | true when decode reads it to its end |


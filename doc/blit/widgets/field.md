[blit](../README.md) / [widgets](README.md) / **field**

# blit.widgets.field

a single-line text field editing a caller-owned buffer

the caller owns the bytes, so a field allocates nothing. the caret,
selection, scroll and undo history live in the state store under the
field's id. typing, the arrows (with shift to select and ctrl by word),
home and end, backspace and delete, select all, cut, copy, paste, undo and
redo all work, and the input method's preedit text shows at the caret. a
field can be masked for passwords, read only, or held to a length. the
editing calls are public so other text widgets share them.

Source: [`src/widgets/field.mach`](../../../src/widgets/field.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Buffer`](#buffer) | `rec` | utf-8 text in caller-owned bytes, kept NUL-terminated within cap |
| [`Edit`](#edit) | `rec` | the editing state of a text widget |
| [`History`](#history) | `rec` | the undo and redo steps of a text widget, whole texts with their carets in one pool |
| [`Options`](#options) | `rec` | a field's options |

| Functions | |
| :--- | :--- |
| [`record`](#record) | keep the text before an edit as an undo step, joining a run of typing into one |
| [`undo`](#undo) | step back to the text before the last edit |
| [`redo`](#redo) | step forward again after undo |
| [`buffer`](#buffer-1) | a buffer over cap bytes at data, holding the NUL-terminated text already there |
| [`as_str`](#as_str) | a buffer's text as a string |
| [`prev_cp`](#prev_cp) | the boundary before byte i |
| [`next_cp`](#next_cp) | the boundary after byte i |
| [`word_left`](#word_left) | the start of the word before byte i |
| [`word_right`](#word_right) | the end of the word after byte i |
| [`insert`](#insert) | insert the first n bytes of s at byte at, as many whole codepoints as fit |
| [`remove`](#remove) | remove the bytes from lo up to hi |
| [`sel_lo`](#sel_lo) | the start of the selection |
| [`sel_hi`](#sel_hi) | the end of the selection |
| [`cut_selection`](#cut_selection) | delete the selection |
| [`type_in`](#type_in) | replace the selection with the first n bytes of s |
| [`keys`](#keys) | apply this frame's typing and editing keys to a focused buffer |
| [`field`](#field) | a field labelled key on the right |
| [`field_with`](#field_with) | a field with options: masked, read only or held to a length |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MULTILINE` | `u8` | `1` | how keys edits |
| `READ_ONLY` | `u8` | `2` |  |
| `MASKED` | `u8` | `4` |  |
| `HISTORY` | `usize` | `960` | bytes of text the undo history of one widget holds, across all its steps |

## Types

### Buffer

```mach
pub rec Buffer {
    data: *u8;
    cap:  usize;
    len:  usize;
}
```

utf-8 text in caller-owned bytes, kept NUL-terminated within cap

| Field | Type | |
| :--- | :--- | :--- |
| `data` | `*u8` | the bytes |
| `cap` | `usize` | how many bytes there are, the terminator included |
| `len` | `usize` | the text length in bytes |

### Edit

```mach
pub rec Edit {
    caret:  usize;
    anchor: usize;
    scroll: blit.core.geom.Vec2;
    paste:  bool;
}
```

the editing state of a text widget

| Field | Type | |
| :--- | :--- | :--- |
| `caret` | `usize` | byte offset of the caret |
| `anchor` | `usize` | byte offset the selection runs from, equal to caret for none |
| `scroll` | `blit.core.geom.Vec2` | how far the text is scrolled, x for a field and y for an area |
| `paste` | `bool` | a paste was asked of the host and is awaited |

### History

```mach
pub rec History {
    pool:   [HISTORY]u8;
    undo:   usize;
    redo:   usize;
    typing: bool;
}
```

the undo and redo steps of a text widget, whole texts with their carets in
one pool. undo steps fill from the front, oldest first, and redo steps from
the back. an undo step is a u16 length, the bytes, then the length again and
the caret. a redo step is the length, the caret, then the bytes. the oldest
undo steps go when the pool fills, an undo step that needs the redo room
drops the redo steps, and a text longer than the pool clears it.

| Field | Type | |
| :--- | :--- | :--- |
| `pool` | `[HISTORY]u8` | the steps |
| `undo` | `usize` | bytes of undo steps at the front |
| `redo` | `usize` | bytes of redo steps at the back |
| `typing` | `bool` | the last edit was typing, so more typing joins its step |

### Options

```mach
pub rec Options {
    hint:      str;
    masked:    bool;
    read_only: bool;
    max:       usize;
}
```

a field's options

| Field | Type | |
| :--- | :--- | :--- |
| `hint` | `str` | muted text shown while it is empty and unfocused, or nil |
| `masked` | `bool` | shows a bullet for each character and refuses copy and cut, for a password |
| `read_only` | `bool` | selects and copies but never edits |
| `max` | `usize` | the most bytes it holds, 0 for the buffer's room |

## Functions

### record

```mach
pub fun record(h: *History, b: *Buffer, e: *Edit, typing: bool)
```

keep the text before an edit as an undo step, joining a run of typing into one

| Parameter | |
| :--- | :--- |
| `h` | the history, or nil for none |
| `b` | the text before the edit |
| `e` | the editing state before the edit |
| `typing` | the edit is typing |

### undo

```mach
pub fun undo(h: *History, b: *Buffer, e: *Edit) bool
```

step back to the text before the last edit

| Parameter | |
| :--- | :--- |
| `h` | the history, or nil for none |
| `b` | the text to step back |
| `e` | the editing state |
| **returns** | there was a step |

### redo

```mach
pub fun redo(h: *History, b: *Buffer, e: *Edit) bool
```

step forward again after undo

| Parameter | |
| :--- | :--- |
| `h` | the history, or nil for none |
| `b` | the text to step forward |
| `e` | the editing state |
| **returns** | there was a step |

### buffer

```mach
pub fun buffer(data: *u8, cap: usize) Buffer
```

a buffer over cap bytes at data, holding the NUL-terminated text already there

| Parameter | |
| :--- | :--- |
| `data` | the bytes |
| `cap` | how many bytes there are |
| **returns** | the buffer, its text cut to fit |

### as_str

```mach
pub fun as_str(b: *Buffer) str
```

a buffer's text as a string

| Parameter | |
| :--- | :--- |
| `b` | the buffer |
| **returns** | its NUL-terminated text |

### prev_cp

```mach
pub fun prev_cp(b: *Buffer, i: usize) usize
```

the boundary before byte i

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `i` | the byte offset |
| **returns** | the start of the codepoint before i |

### next_cp

```mach
pub fun next_cp(b: *Buffer, i: usize) usize
```

the boundary after byte i

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `i` | the byte offset |
| **returns** | the start of the codepoint after i |

### word_left

```mach
pub fun word_left(b: *Buffer, i: usize) usize
```

the start of the word before byte i

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `i` | the byte offset |
| **returns** | the word's start, past any whitespace before i |

### word_right

```mach
pub fun word_right(b: *Buffer, i: usize) usize
```

the end of the word after byte i

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `i` | the byte offset |
| **returns** | the word's end, past any whitespace after i |

### insert

```mach
pub fun insert(b: *Buffer, at: usize, s: str, n: usize) usize
```

insert the first n bytes of s at byte at, as many whole codepoints as fit

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `at` | the byte offset to insert at |
| `s` | the bytes to insert |
| `n` | how many bytes of s |
| **returns** | the bytes taken |

### remove

```mach
pub fun remove(b: *Buffer, lo: usize, hi: usize)
```

remove the bytes from lo up to hi

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `lo` | the first byte to remove |
| `hi` | the byte after the last to remove |

### sel_lo

```mach
pub fun sel_lo(e: *Edit) usize
```

the start of the selection

| Parameter | |
| :--- | :--- |
| `e` | the editing state |
| **returns** | the lower of caret and anchor |

### sel_hi

```mach
pub fun sel_hi(e: *Edit) usize
```

the end of the selection

| Parameter | |
| :--- | :--- |
| `e` | the editing state |
| **returns** | the higher of caret and anchor |

### cut_selection

```mach
pub fun cut_selection(b: *Buffer, e: *Edit) bool
```

delete the selection

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `e` | the editing state, its caret left where the selection was |
| **returns** | there was a selection |

### type_in

```mach
pub fun type_in(b: *Buffer, e: *Edit, s: str, n: usize) bool
```

replace the selection with the first n bytes of s

| Parameter | |
| :--- | :--- |
| `b` | the text |
| `e` | the editing state, its caret left after the inserted bytes |
| `s` | the bytes to insert |
| `n` | how many bytes of s |
| **returns** | the text changed |

### keys

```mach
pub fun keys(u: *blit.core.ui.Ui, b: *Buffer, e: *Edit, h: *History, flags: u8) bool
```

apply this frame's typing and editing keys to a focused buffer

| Parameter | |
| :--- | :--- |
| `u` | the ui to read input from |
| `b` | the text |
| `e` | the editing state |
| `h` | the history to keep undo steps in, or nil for none |
| `flags` | MULTILINE, READ_ONLY and MASKED bits |
| **returns** | the text changed |

### field

```mach
pub fun field(u: *blit.core.ui.Ui, key: str, b: *Buffer, hint: str) blit.core.ui.Response
```

a field labelled key on the right

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the label, also its id key |
| `b` | the text, edited in place |
| `hint` | muted text shown while it is empty and unfocused, or nil |
| **returns** | its response, changed when the text changed and clicked when enter submits it |

### field_with

```mach
pub fun field_with(u: *blit.core.ui.Ui, key: str, b: *Buffer, o: Options) blit.core.ui.Response
```

a field with options: masked, read only or held to a length

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the label, also its id key |
| `b` | the text, edited in place |
| `o` | the options |
| **returns** | its response, changed when the text changed and clicked when enter submits it |


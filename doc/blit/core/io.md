[blit](../README.md) / [core](README.md) / **io**

# blit.core.io

the host contract: what a frame reads in and what it hands back

the host fills an Input before each frame and acts on the Output after it.
pointer coordinates are device pixels, as the window reports them. button
presses and releases are accumulated between frames as well as the held
state, so a click shorter than a frame is never lost.

Source: [`src/core/io.mach`](../../../src/core/io.mach)

Uses types from [`blit.core.geom`](geom.md).

| Type | | |
| :--- | :--- | :--- |
| [`Key`](#key) | `rec` | one key press or repeat this frame |
| [`Input`](#input) | `rec` | what the host gathered since the last frame |
| [`Cursor`](#cursor) | `tag` | the pointer shape the host should show |
| [`Output`](#output) | `rec` | what the frame asks of the host |

| Functions | |
| :--- | :--- |
| [`held`](#held) | whether any of the buttons b is held now |
| [`pressed`](#pressed) | whether any of the buttons b went down since the last frame |
| [`released`](#released) | whether any of the buttons b came up since the last frame |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `BUTTON_LEFT` | `u8` | `1` | mouse button bits, for Input.down, pressed and released |
| `BUTTON_RIGHT` | `u8` | `2` |  |
| `BUTTON_MIDDLE` | `u8` | `4` |  |
| `MOD_SHIFT` | `u8` | `1` | modifier bits, for Input.mods and Key.mods |
| `MOD_CTRL` | `u8` | `2` |  |
| `MOD_ALT` | `u8` | `4` |  |
| `MOD_SUPER` | `u8` | `8` |  |
| `KEY_SPACE` | `u32` | `' '` | key codes |
| `KEY_TAB` | `u32` | `0x100` |  |
| `KEY_ENTER` | `u32` | `0x101` |  |
| `KEY_ESCAPE` | `u32` | `0x102` |  |
| `KEY_BACKSPACE` | `u32` | `0x103` |  |
| `KEY_DELETE` | `u32` | `0x104` |  |
| `KEY_LEFT` | `u32` | `0x105` |  |
| `KEY_RIGHT` | `u32` | `0x106` |  |
| `KEY_UP` | `u32` | `0x107` |  |
| `KEY_DOWN` | `u32` | `0x108` |  |
| `KEY_HOME` | `u32` | `0x109` |  |
| `KEY_END` | `u32` | `0x10A` |  |
| `KEY_PAGE_UP` | `u32` | `0x10B` |  |
| `KEY_PAGE_DOWN` | `u32` | `0x10C` |  |
| `OPEN_FRAME` | `u8` | `1` | Output.open bits, one per stack a frame can leave unbalanced: a layout frame, an id scope, a floating layer, a theme, a disabled run or a clip |
| `OPEN_ID` | `u8` | `2` |  |
| `OPEN_LAYER` | `u8` | `4` |  |
| `OPEN_THEME` | `u8` | `8` |  |
| `OPEN_DISABLED` | `u8` | `16` |  |
| `OPEN_CLIP` | `u8` | `32` |  |

## Types

### Key

```mach
pub rec Key {
    code: u32;
    mods: u8;
}
```

one key press or repeat this frame

| Field | Type | |
| :--- | :--- | :--- |
| `code` | `u32` | the key, a KEY_ code or an ascii letter or digit |
| `mods` | `u8` | modifiers held, MOD_ bits |

### Input

```mach
pub rec Input {
    time:     f64;
    mouse:    blit.core.geom.Vec2;
    present:  bool;
    down:     u8;
    pressed:  u8;
    released: u8;
    wheel:    blit.core.geom.Vec2;
    mods:     u8;
    keys:     *Key;
    nkeys:    usize;
    text:     str;
    preedit:  str;
    caret:    usize;
    paste:    str;
}
```

what the host gathered since the last frame

| Field | Type | |
| :--- | :--- | :--- |
| `time` | `f64` | seconds on a monotonic clock |
| `mouse` | `blit.core.geom.Vec2` | pointer position in device pixels |
| `present` | `bool` | whether the pointer is over the window |
| `down` | `u8` | buttons held now |
| `pressed` | `u8` | buttons pressed since the last frame |
| `released` | `u8` | buttons released since the last frame |
| `wheel` | `blit.core.geom.Vec2` | scroll since the last frame, in lines, positive down and right |
| `mods` | `u8` | modifiers held now |
| `keys` | `*Key` | key presses and repeats since the last frame, nkeys of them |
| `nkeys` | `usize` | how many keys |
| `text` | `str` | utf-8 text typed since the last frame, or nil |
| `preedit` | `str` | the input method's uncommitted text, or nil |
| `caret` | `usize` | byte offset of the caret in preedit |
| `paste` | `str` | clipboard text, given the frame after Output.paste asked for it |

### Cursor

```mach
pub tag Cursor: u8 {
    arrow;
    text;
    hand;
    move;
    resize_h;
    resize_v;
    resize_nwse;
    resize_nesw;
}
```

the pointer shape the host should show

| Case | Payload | |
| :--- | :--- | :--- |
| `arrow` |  | the default pointer |
| `text` |  | an i-beam over editable text |
| `hand` |  | a link or other pointing target |
| `move` |  | a drag that moves |
| `resize_h` |  | a horizontal resize |
| `resize_v` |  | a vertical resize |
| `resize_nwse` |  | a resize along the top left to bottom right diagonal |
| `resize_nesw` |  | a resize along the top right to bottom left diagonal |

### Output

```mach
pub rec Output {
    cursor: Cursor;
    copy:   str;
    paste:  bool;
    ime:    bool;
    caret:  blit.core.geom.Rect;
    wake:   f64;
    redraw: bool;
    open:   u8;
}
```

what the frame asks of the host

| Field | Type | |
| :--- | :--- | :--- |
| `cursor` | `Cursor` | pointer shape to show |
| `copy` | `str` | text to put on the clipboard, or nil |
| `paste` | `bool` | wants the clipboard in the next Input.paste |
| `ime` | `bool` | text input is active, so the input method should run |
| `caret` | `blit.core.geom.Rect` | where the input method's window belongs, in device pixels |
| `wake` | `f64` | time at which to run a frame even with no input, or 0 |
| `redraw` | `bool` | something is moving, so run the next frame without waiting |
| `open` | `u8` | stacks the frame left open, OPEN_ bits, 0 when every begin met its end |

## Functions

### held

```mach
pub fun held(in: *Input, b: u8) bool
```

whether any of the buttons b is held now

| Parameter | |
| :--- | :--- |
| `in` | the frame's input |
| `b` | BUTTON_ bits to test |
| **returns** | one of them is held |

### pressed

```mach
pub fun pressed(in: *Input, b: u8) bool
```

whether any of the buttons b went down since the last frame

| Parameter | |
| :--- | :--- |
| `in` | the frame's input |
| `b` | BUTTON_ bits to test |
| **returns** | one of them was pressed |

### released

```mach
pub fun released(in: *Input, b: u8) bool
```

whether any of the buttons b came up since the last frame

| Parameter | |
| :--- | :--- |
| `in` | the frame's input |
| `b` | BUTTON_ bits to test |
| **returns** | one of them was released |


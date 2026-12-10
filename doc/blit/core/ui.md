[blit](../README.md) / [core](README.md) / **ui**

# blit.core.ui

the ui: one frame of input in, one draw list and output back

a frame runs begin, the widgets, then end. widgets place themselves through
the layout frame stack (blit.core.layout), claim their rects through
interact, draw into dl and keep what must outlive a frame in the state
store under their id. input routes through the claims of the frame before:
the topmost claim under the pointer is hovered, whatever drew it, so paint
order and input order never disagree. everything here is in logical pixels.

Source: [`src/core/ui.mach`](../../../src/core/ui.mach)

Uses types from [`blit.core.color`](color.md), [`blit.core.draw`](draw.md), [`blit.core.expand`](expand.md), [`blit.core.geom`](geom.md), [`blit.core.io`](io.md), [`blit.core.state`](state.md), [`blit.core.text`](text.md), [`blit.core.theme`](theme.md).

| Type | | |
| :--- | :--- | :--- |
| [`Sense`](#sense) | `rec` | what a claimed rect answers to: hover alone when all are false |
| [`Response`](#response) | `rec` | what one claimed rect did this frame, the value every control returns |
| [`Size`](#size) | `tag` | a size a widget asks the layout for along one axis |
| [`Extent`](#extent) | `rec` | what a closed frame's items took |
| [`Axis`](#axis) | `tag` | the direction a layout frame places items in |
| [`Frame`](#frame) | `rec` | one level of layout: a content box and a pen moving through it |
| [`Open`](#open) | `rec` | an open floating layer, restored by its end |
| [`Claim`](#claim) | `rec` | a rect claimed for input this frame, ordered by layer key then claim order |
| [`Cut`](#cut) | `rec` | the label cut with an ellipsis under the pointer, whose whole text a tip shows once the pointer rests on it |
| [`Ui`](#ui) | `rec` | one ui: its input, output, drawing, state and the stacks a frame opens |

| Functions | |
| :--- | :--- |
| [`init`](#init) | open a ui with the default theme over the built-in bitmap face |
| [`free`](#free) | release everything the ui keeps |
| [`set_scale`](#set_scale) | set the interface scale |
| [`begin`](#begin) | start a frame |
| [`end`](#end) | finish the frame |
| [`triangles`](#triangles) | the frame's triangles, expanded from the finished draw list on the first ask |
| [`frame_of`](#frame_of) | a fresh layout frame over a box |
| [`layer_key`](#layer_key) | the layer key claims and draws carry now |
| [`interact`](#interact) | claim a rect for an id and report what the pointer and keyboard did to it |
| [`focus`](#focus) | take the keyboard focus for an id, as a field does when opened by code |
| [`hold_focus`](#hold_focus) | keep the keyboard focus on an id this frame without a claim of its own |
| [`unfocus`](#unfocus) | drop the keyboard focus |
| [`release`](#release) | end the left button's grab on an id, so it reads as not held until its next press |
| [`focused`](#focused) | whether an id holds the keyboard focus |
| [`hovering`](#hovering) | whether the pointer is over r within the clip with nothing above the current layer |
| [`take_wheel`](#take_wheel) | take the wheel motion if the pointer is over r, so the innermost scroller gets it |
| [`key`](#key) | whether a key was pressed or repeated this frame, with any modifiers |
| [`chord`](#chord) | whether a key was pressed this frame with exactly these modifiers |
| [`id`](#id) | the id of a key under the current scope |
| [`shown`](#shown) | the bytes of a label that show, those before any ## |
| [`id_int`](#id_int) | the id of an integer key under the current scope |
| [`push_id`](#push_id) | scope the ids made until pop_id under a key, so repeated labels stay distinct |
| [`push_id_int`](#push_id_int) | scope the ids made until pop_id under an integer key |
| [`push_scope`](#push_scope) | scope ids under an id already made |
| [`pop_id`](#pop_id) | close the scope a push_id, push_id_int or push_scope opened |
| [`push_theme`](#push_theme) | draw with t until pop_theme |
| [`pop_theme`](#pop_theme) | restore the theme push_theme replaced |
| [`push_disabled`](#push_disabled) | disable the widgets drawn until pop_disabled when on is true |
| [`pop_disabled`](#pop_disabled) | close the run push_disabled opened |
| [`disabled`](#disabled) | whether the widgets drawn now are disabled |
| [`get`](#get) | the T an id keeps across frames (see blit.core.state) |
| [`set_cursor`](#set_cursor) | set the pointer shape the host shows |
| [`redraw`](#redraw) | ask for another frame right away, as an animation does |
| [`wake_at`](#wake_at) | ask for a frame at time t even with no input |
| [`set_copy`](#set_copy) | hand the host n bytes of text for the clipboard |
| [`points`](#points) | room for n points a widget fills and draws from before it returns |
| [`request_paste`](#request_paste) | ask the host for the clipboard, delivered in the next frame's input |
| [`set_caret`](#set_caret) | mark text input active with the caret at r, for the host's input method |
| [`line_height`](#line_height) | the height of a line of body text |
| [`text_width`](#text_width) | the width of the shown part of a label in body text |
| [`label`](#label) | draw body text with its top-left at p |
| [`label_in`](#label_in) | draw the shown part of a label left in r, centred vertically, cut to fit with an ellipsis |
| [`overlay`](#overlay) | an overlay surface over r, as a popup, menu or tooltip draws one: shadowed, filled and bordered |
| [`tip_size`](#tip_size) | the size of a text tip, its text wrapped at TIP_WIDTH and padded |
| [`tip_rect`](#tip_rect) | where a w x h tooltip goes beside the pointer |
| [`draw_tip`](#draw_tip) | draw a text tip in r, as tip_size measured it |
| [`label_center`](#label_center) | draw the shown part of a label centred in r |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `DOUBLE_TIME` | `f64` | `0.3` | seconds and logical pixels within which a second press makes a double click |
| `DOUBLE_DIST` | `f32` | `6.0` |  |
| `TIP_DELAY` | `f64` | `0.5` | seconds the pointer rests on a widget before its tooltip shows |
| `TIP_WIDTH` | `f32` | `280.0` | widest a text tooltip grows before it wraps |
| `TIP_LAYER` | `u64` | `0xFFFF_FFFF_FFFF_FFFF` | the layer key above every layer, where a cut label's tip draws |

## Types

### Sense

```mach
pub rec Sense {
    click: bool;
    drag:  bool;
    key:   bool;
}
```

what a claimed rect answers to: hover alone when all are false

| Field | Type | |
| :--- | :--- | :--- |
| `click` | `bool` | presses and clicks of the left button |
| `drag` | `bool` | holding the left button and moving after a press on it |
| `key` | `bool` | keyboard focus, as a tab stop, with enter and space as a click |

### Response

```mach
pub rec Response {
    id:        u64;
    rect:      blit.core.geom.Rect;
    hovered:   bool;
    pressed:   bool;
    held:      bool;
    clicked:   bool;
    double:    bool;
    secondary: bool;
    changed:   bool;
    focused:   bool;
    drag:      blit.core.geom.Vec2;
}
```

what one claimed rect did this frame, the value every control returns

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the claim's id |
| `rect` | `blit.core.geom.Rect` | the claimed rect |
| `hovered` | `bool` | the pointer is over it and nothing above it |
| `pressed` | `bool` | the left button went down on it this frame |
| `held` | `bool` | the left button is held since a press on it |
| `clicked` | `bool` | released over it after a press on it, or activated by key |
| `double` | `bool` | the press this frame is the second of a double click |
| `secondary` | `bool` | the right button went down on it this frame |
| `changed` | `bool` | the control changed its value, set by the control |
| `focused` | `bool` | it holds the keyboard focus |
| `drag` | `blit.core.geom.Vec2` | pointer motion this frame while held |

### Size

```mach
pub tag Size: u8 {
    px:   f32;
    fill: f32;
    frac: f32;
}
```

a size a widget asks the layout for along one axis

| Case | Payload | |
| :--- | :--- | :--- |
| `px` | `f32` | exactly this many logical pixels |
| `fill` | `f32` | the rest of the frame, needing at least this many to show its content |
| `frac` | `f32` | this share of the frame, gaps counted so shares summing to 1 fill it exactly |

### Extent

```mach
pub rec Extent {
    used: blit.core.geom.Vec2;
    fit:  blit.core.geom.Vec2;
}
```

what a closed frame's items took

| Field | Type | |
| :--- | :--- | :--- |
| `used` | `blit.core.geom.Vec2` | the extent they covered, fill items counting the room they were given |
| `fit` | `blit.core.geom.Vec2` | the extent they need, fill items counting only their least size |

### Axis

```mach
pub tag Axis: u8 {
    column;
    row;
}
```

the direction a layout frame places items in

| Case | Payload | |
| :--- | :--- | :--- |
| `column` |  | one under another |
| `row` |  | side by side |

### Frame

```mach
pub rec Frame {
    area:   blit.core.geom.Rect;
    axis:   Axis;
    gap:    f32;
    cols:   u32;
    col:    u32;
    pen:    blit.core.geom.Vec2;
    line:   f32;
    used:   blit.core.geom.Vec2;
    fit:    blit.core.geom.Vec2;
    put:    blit.core.geom.Rect;
    pinned: bool;
    want_w: Size;
    want_h: Size;
    has_w:  bool;
    has_h:  bool;
    across: f32;
    key:    u64;
    along:  f32;
    off:    f32;
}
```

one level of layout: a content box and a pen moving through it

| Field | Type | |
| :--- | :--- | :--- |
| `area` | `blit.core.geom.Rect` | the content box |
| `axis` | `Axis` | the direction items advance in |
| `gap` | `f32` | space between items |
| `cols` | `u32` | columns of a grid, 0 for a line of items |
| `col` | `u32` | the grid column the next item takes |
| `pen` | `blit.core.geom.Vec2` | offset of the next item from the box's top-left |
| `line` | `f32` | the extent across the axis of the grid row being filled |
| `used` | `blit.core.geom.Vec2` | the extent the items took |
| `fit` | `blit.core.geom.Vec2` | the extent the items need, for a container that fits its content |
| `put` | `blit.core.geom.Rect` | a rect pinned for the next item |
| `pinned` | `bool` | whether put holds |
| `want_w` | `Size` | a width overriding the next item's own |
| `want_h` | `Size` | a height overriding the next item's own |
| `has_w` | `bool` | whether want_w holds |
| `has_h` | `bool` | whether want_h holds |
| `across` | `f32` | where an item shorter than the frame sits across it, 0 start to 1 end |
| `key` | `u64` | the id an aligned frame keeps its last length under, 0 when unaligned |
| `along` | `f32` | where the items sit along an aligned frame, 0 start to 1 end |
| `off` | `f32` | the slack the alignment put before the first item |

### Open

```mach
pub rec Open {
    id:    u64;
    key:   u64;
    tier:  u64;
    z:     u64;
    clip:  blit.core.geom.Rect;
    layer: u64;
    frame: usize;
}
```

an open floating layer, restored by its end

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the layer's id |
| `key` | `u64` | the layer key its draws and claims carry |
| `tier` | `u64` | the rank of its order |
| `z` | `u64` | its window z, inherited by layers opened inside it |
| `clip` | `blit.core.geom.Rect` | the clip it opened over |
| `layer` | `u64` | the layer key it opened over |
| `frame` | `usize` | the layout frame count it opened over |

### Claim

```mach
pub rec Claim {
    id:   u64;
    rect: blit.core.geom.Rect;
    key:  u64;
    ord:  u32;
}
```

a rect claimed for input this frame, ordered by layer key then claim order

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the claiming id |
| `rect` | `blit.core.geom.Rect` | the claimed rect, cut to the clip |
| `key` | `u64` | the layer key it was claimed in |
| `ord` | `u32` | its place in the frame's claims |

### Cut

```mach
pub rec Cut {
    text:  std.collections.vector.Vector[u8];
    rect:  blit.core.geom.Rect;
    on:    bool;
    was:   bool;
    rest:  blit.core.geom.Rect;
    since: f64;
    at:    blit.core.geom.Vec2;
    shown: bool;
}
```

the label cut with an ellipsis under the pointer, whose whole text a tip
shows once the pointer rests on it

| Field | Type | |
| :--- | :--- | :--- |
| `text` | `std.collections.vector.Vector[u8]` | its whole shown text, NUL-terminated, copied since a label need not outlive its draw |
| `rect` | `blit.core.geom.Rect` | where it drew this frame |
| `on` | `bool` | one drew under the pointer this frame |
| `was` | `bool` | one drew under the pointer the frame before |
| `rest` | `blit.core.geom.Rect` | the rect of the label the rest began on |
| `since` | `f64` | when the rest began |
| `at` | `blit.core.geom.Vec2` | where the pointer was when it began |
| `shown` | `bool` | its tip drew this frame |

### Ui

```mach
pub rec Ui {
    a:        *std.allocator.Allocator;
    in:       blit.core.io.Input;
    out:      blit.core.io.Output;
    dl:       blit.core.draw.List;
    ex:       blit.core.expand.Expander;
    text:     blit.core.text.Text;
    theme:    blit.core.theme.Theme;
    store:    blit.core.state.Store;
    themes:   std.collections.vector.Vector[blit.core.theme.Theme];
    runs:     std.collections.vector.Vector[bool];
    ids:      std.collections.vector.Vector[u64];
    frames:   std.collections.vector.Vector[Frame];
    layers:   std.collections.vector.Vector[Open];
    claims:   std.collections.vector.Vector[Claim];
    prior:    std.collections.vector.Vector[Claim];
    stops:    std.collections.vector.Vector[u64];
    before:   std.collections.vector.Vector[u64];
    copy:     std.collections.vector.Vector[u8];
    points:   std.collections.vector.Vector[blit.core.geom.Vec2];
    screen:   blit.core.geom.Rect;
    scale:    f32;
    frame:    u64;
    time:     f64;
    dt:       f32;
    mouse:    blit.core.geom.Vec2;
    last:     blit.core.geom.Vec2;
    wheel:    blit.core.geom.Vec2;
    hover:    u64;
    over:     u64;
    active:   u64;
    focus:    u64;
    seen:     bool;
    ring:     bool;
    pressed:  blit.core.geom.Vec2;
    clicked:  u64;
    click_at: f64;
    ordinal:  u32;
    seq:      u32;
    z_top:    u64;
    disabled: u64;
    faded:    f32;
    open:     u8;
    aligned:  u64;
    typing:   bool;
    built:    bool;
    cut:      Cut;
    tipped:   bool;
}
```

one ui: its input, output, drawing, state and the stacks a frame opens

| Field | Type | |
| :--- | :--- | :--- |
| `a` | `*std.allocator.Allocator` | the allocator |
| `in` | `blit.core.io.Input` | this frame's input |
| `out` | `blit.core.io.Output` | what this frame asks of the host |
| `dl` | `blit.core.draw.List` | the draw list |
| `ex` | `blit.core.expand.Expander` | the triangles dl expands into, built on demand |
| `text` | `blit.core.text.Text` | fonts and the glyph cache |
| `theme` | `blit.core.theme.Theme` | the theme drawn with now |
| `store` | `blit.core.state.Store` | state kept by id |
| `themes` | `std.collections.vector.Vector[blit.core.theme.Theme]` | the themes push_theme replaced |
| `runs` | `std.collections.vector.Vector[bool]` | one per open push_disabled, whether it disabled |
| `ids` | `std.collections.vector.Vector[u64]` | the id scope stack |
| `frames` | `std.collections.vector.Vector[Frame]` | the layout frame stack |
| `layers` | `std.collections.vector.Vector[Open]` | the open floating layers |
| `claims` | `std.collections.vector.Vector[Claim]` | rects claimed this frame |
| `prior` | `std.collections.vector.Vector[Claim]` | rects claimed the frame before, which input routes through |
| `stops` | `std.collections.vector.Vector[u64]` | tab stops this frame |
| `before` | `std.collections.vector.Vector[u64]` | tab stops the frame before, which tab moves through |
| `copy` | `std.collections.vector.Vector[u8]` | the clipboard text handed to the host |
| `screen` | `blit.core.geom.Rect` | the window in logical pixels |
| `scale` | `f32` | device pixels per logical pixel |
| `frame` | `u64` | frames run so far |
| `time` | `f64` | seconds on the host's clock |
| `dt` | `f32` | seconds since the last frame |
| `mouse` | `blit.core.geom.Vec2` | the pointer in logical pixels |
| `last` | `blit.core.geom.Vec2` | the pointer the frame before |
| `wheel` | `blit.core.geom.Vec2` | wheel motion not yet taken |
| `hover` | `u64` | the id of the topmost claim under the pointer |
| `over` | `u64` | the layer key of that claim |
| `active` | `u64` | the id the left button was pressed on, while held |
| `focus` | `u64` | the id holding the keyboard focus |
| `seen` | `bool` | the focused id was reached this frame |
| `ring` | `bool` | the focus ring shows, as after tab |
| `pressed` | `blit.core.geom.Vec2` | where the last left press went down |
| `clicked` | `u64` | the id last pressed, for double clicks |
| `click_at` | `f64` | when it was pressed |
| `ordinal` | `u32` | claims made this frame |
| `seq` | `u32` | layers opened this frame |
| `z_top` | `u64` | the highest window z given out |
| `disabled` | `u64` | open push_disabled runs that disabled |
| `faded` | `f32` | the alpha before disabling, restored by the last pop |
| `open` | `u8` | the OPEN_ bits the last frame left |
| `aligned` | `u64` | aligned frames opened this frame |
| `typing` | `bool` | text input was active the frame before |
| `built` | `bool` | ex holds this frame's finished list |
| `cut` | `Cut` | the cut label under the pointer and the rest on it |
| `tipped` | `bool` | a tooltip layer opened this frame, so a cut label shows no tip of its own |

## Functions

### init

```mach
pub fun init(ui: *Ui, a: *std.allocator.Allocator) err[std.allocator.Error]
```

open a ui with the default theme over the built-in bitmap face

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `a` | the allocator for everything it keeps |
| **returns** | the allocator's error, if any |

### free

```mach
pub fun free(ui: *Ui) err[std.allocator.Error]
```

release everything the ui keeps

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | the first error the allocator gave, if any |

### set_scale

```mach
pub fun set_scale(ui: *Ui, s: f32)
```

set the interface scale

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | device pixels per logical pixel, ignored unless positive |

### begin

```mach
pub fun begin(ui: *Ui, in: blit.core.io.Input, w: f32, h: f32)
```

start a frame

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `in` | what the host gathered since the last frame |
| `w` | the window width in device pixels |
| `h` | the window height in device pixels |

### end

```mach
pub fun end(ui: *Ui) blit.core.io.Output
```

finish the frame

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | what the frame asks of the host |

### triangles

```mach
pub fun triangles(ui: *Ui) *blit.core.expand.Expander
```

the frame's triangles, expanded from the finished draw list on the first ask

for a host that draws the stock triangles, after end. a host drawing the
list's primitives itself never calls it and never pays for the expansion.

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | the expander holding this frame's vertices, indices and commands |

### frame_of

```mach
pub fun frame_of(area: blit.core.geom.Rect, axis: Axis, gap: f32, cols: u32) Frame
```

a fresh layout frame over a box

| Parameter | |
| :--- | :--- |
| `area` | the content box |
| `axis` | the direction items advance in |
| `gap` | space between items |
| `cols` | columns of a grid, 0 for a line of items |
| **returns** | the frame |

### layer_key

```mach
pub fun layer_key(ui: *Ui) u64
```

the layer key claims and draws carry now

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | the current layer key |

### interact

```mach
pub fun interact(ui: *Ui, id: u64, r: blit.core.geom.Rect, s: Sense) Response
```

claim a rect for an id and report what the pointer and keyboard did to it

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the claiming id |
| `r` | the rect |
| `s` | what it answers to |
| **returns** | what happened to it this frame |

### focus

```mach
pub fun focus(ui: *Ui, id: u64)
```

take the keyboard focus for an id, as a field does when opened by code

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id to focus |

### hold_focus

```mach
pub fun hold_focus(ui: *Ui, id: u64)
```

keep the keyboard focus on an id this frame without a claim of its own

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id that may hold the focus |

### unfocus

```mach
pub fun unfocus(ui: *Ui)
```

drop the keyboard focus

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### release

```mach
pub fun release(ui: *Ui, id: u64)
```

end the left button's grab on an id, so it reads as not held until its next press

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id that may hold the grab |

### focused

```mach
pub fun focused(ui: *Ui, id: u64) bool
```

whether an id holds the keyboard focus

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `id` | the id |
| **returns** | it holds the focus, never for id 0 |

### hovering

```mach
pub fun hovering(ui: *Ui, r: blit.core.geom.Rect) bool
```

whether the pointer is over r within the clip with nothing above the current layer

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the rect |
| **returns** | the pointer is over it |

### take_wheel

```mach
pub fun take_wheel(ui: *Ui, r: blit.core.geom.Rect) blit.core.geom.Vec2
```

take the wheel motion if the pointer is over r, so the innermost scroller gets it

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the scroller's rect |
| **returns** | the wheel motion, or zero when not over r or already taken |

### key

```mach
pub fun key(ui: *Ui, code: u32) bool
```

whether a key was pressed or repeated this frame, with any modifiers

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `code` | the key code |
| **returns** | it was pressed |

### chord

```mach
pub fun chord(ui: *Ui, code: u32, mods: u8) bool
```

whether a key was pressed this frame with exactly these modifiers

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `code` | the key code |
| `mods` | the MOD_ bits that must be held, and no others |
| **returns** | it was pressed so |

### id

```mach
pub fun id(ui: *Ui, key: str) u64
```

the id of a key under the current scope

text after ## in a label keeps its id apart without showing, and ### makes
only the text after it the id, so a label can change while its id holds.

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `key` | the key, often a label |
| **returns** | the id |

### shown

```mach
pub fun shown(s: str) usize
```

the bytes of a label that show, those before any ##

| Parameter | |
| :--- | :--- |
| `s` | the label |
| **returns** | how many bytes show |

### id_int

```mach
pub fun id_int(ui: *Ui, n: u64) u64
```

the id of an integer key under the current scope

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `n` | the key |
| **returns** | the id |

### push_id

```mach
pub fun push_id(ui: *Ui, key: str)
```

scope the ids made until pop_id under a key, so repeated labels stay distinct

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `key` | the scope's key |

### push_id_int

```mach
pub fun push_id_int(ui: *Ui, n: u64)
```

scope the ids made until pop_id under an integer key

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `n` | the scope's key |

### push_scope

```mach
pub fun push_scope(ui: *Ui, sid: u64)
```

scope ids under an id already made

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `sid` | the scope's id |

### pop_id

```mach
pub fun pop_id(ui: *Ui)
```

close the scope a push_id, push_id_int or push_scope opened

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### push_theme

```mach
pub fun push_theme(ui: *Ui, t: blit.core.theme.Theme)
```

draw with t until pop_theme

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `t` | the theme |

### pop_theme

```mach
pub fun pop_theme(ui: *Ui)
```

restore the theme push_theme replaced

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### push_disabled

```mach
pub fun push_disabled(ui: *Ui, on: bool)
```

disable the widgets drawn until pop_disabled when on is true

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `on` | disable, or leave as is |

### pop_disabled

```mach
pub fun pop_disabled(ui: *Ui)
```

close the run push_disabled opened

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### disabled

```mach
pub fun disabled(ui: *Ui) bool
```

whether the widgets drawn now are disabled

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | they are disabled |

### get

```mach
pub fun get[T](ui: *Ui, id: u64) *T
```

the T an id keeps across frames (see blit.core.state)

| Parameter | |
| :--- | :--- |
| `[T]` | the type kept |
| `ui` | the ui |
| `id` | the id |
| **returns** | the kept T |

### set_cursor

```mach
pub fun set_cursor(ui: *Ui, c: blit.core.io.Cursor)
```

set the pointer shape the host shows

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `c` | the shape |

### redraw

```mach
pub fun redraw(ui: *Ui)
```

ask for another frame right away, as an animation does

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### wake_at

```mach
pub fun wake_at(ui: *Ui, t: f64)
```

ask for a frame at time t even with no input

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `t` | the time, on the input's clock |

### set_copy

```mach
pub fun set_copy(ui: *Ui, s: str, n: usize)
```

hand the host n bytes of text for the clipboard

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the text |
| `n` | how many bytes of it |

### points

```mach
pub fun points(ui: *Ui, n: usize) *blit.core.geom.Vec2
```

room for n points a widget fills and draws from before it returns

the room is the ui's own and grows to the most asked for, so a widget drawing
a series every frame allocates nothing once it has. the next call reuses it.

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `n` | how many points |
| **returns** | the room, or nil when the allocator refused it |

### request_paste

```mach
pub fun request_paste(ui: *Ui)
```

ask the host for the clipboard, delivered in the next frame's input

| Parameter | |
| :--- | :--- |
| `ui` | the ui |

### set_caret

```mach
pub fun set_caret(ui: *Ui, r: blit.core.geom.Rect)
```

mark text input active with the caret at r, for the host's input method

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the caret in logical pixels |

### line_height

```mach
pub fun line_height(ui: *Ui) f32
```

the height of a line of body text

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| **returns** | the line height |

### text_width

```mach
pub fun text_width(ui: *Ui, s: str) f32
```

the width of the shown part of a label in body text

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the label |
| **returns** | its shown width |

### label

```mach
pub fun label(ui: *Ui, s: str, p: blit.core.geom.Vec2, c: blit.core.color.Color)
```

draw body text with its top-left at p

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the text |
| `p` | its top-left |
| `c` | its color |

### label_in

```mach
pub fun label_in(ui: *Ui, s: str, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

draw the shown part of a label left in r, centred vertically, cut to fit with an ellipsis

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the label |
| `r` | the rect |
| `c` | its color |

### overlay

```mach
pub fun overlay(ui: *Ui, r: blit.core.geom.Rect)
```

an overlay surface over r, as a popup, menu or tooltip draws one: shadowed, filled and bordered

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `r` | the surface |

### tip_size

```mach
pub fun tip_size(ui: *Ui, s: str, n: usize) blit.core.geom.Vec2
```

the size of a text tip, its text wrapped at TIP_WIDTH and padded

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the text |
| `n` | how many bytes of it |
| **returns** | the tip's size |

### tip_rect

```mach
pub fun tip_rect(ui: *Ui, w: f32, h: f32) blit.core.geom.Rect
```

where a w x h tooltip goes beside the pointer

| Parameter | |
| :--- | :--- |
| `ui` | the ui whose pointer and screen place it |
| `w` | the tooltip's width |
| `h` | the tooltip's height |
| **returns** | the tooltip's rect, on screen and clear of the pointer |

### draw_tip

```mach
pub fun draw_tip(ui: *Ui, s: str, n: usize, r: blit.core.geom.Rect)
```

draw a text tip in r, as tip_size measured it

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the text |
| `n` | how many bytes of it |
| `r` | the tip |

### label_center

```mach
pub fun label_center(ui: *Ui, s: str, r: blit.core.geom.Rect, c: blit.core.color.Color)
```

draw the shown part of a label centred in r

| Parameter | |
| :--- | :--- |
| `ui` | the ui |
| `s` | the label |
| `r` | the rect |
| `c` | its color |


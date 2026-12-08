# blit

A minimal, composable immediate-mode UI toolkit in Mach.

blit is two layers. `blit.core` holds the base definitions: geometry, color,
a draw list, text, input and output, ids and per-widget state, the theme,
layout, floating layers and a little animation. `blit.widgets` is one module
per widget, each built on `blit.core` alone, so any widget you write sits
beside them as an equal.

blit never touches a window or a GPU. The host feeds input in, runs a frame,
and draws the triangles that come out. The `demo/gallery` project is a
complete host on GLFW and OpenGL, and shows every widget.

```mach
use blit.core;
use w: blit.widgets;

# once
var u: core.Ui;
val e: err[allocator.Error] = core.init(?u, ?a);

# per frame
core.begin(?u, input, width, height);
core.layout.put(?u, core.Rect{x: 16.0, y: 16.0, w: 320.0, h: 0.0});
val p: w.Panel = w.begin_panel(?u, "controls");
val b: core.Response = w.button(?u, "step");
if (b.clicked) { step(); }
w.check(?u, "running", ?running);
w.slider(?u, "rate", ?rate, w.Range{lo: 0.0, hi: 1.0, places: 2});
w.end_panel(?u, p);
val out: core.Output = core.end(?u);
# act on out, then draw u.dl with the atlas pages in u.text.atlas
```

## The shape of a widget

Every widget follows the same few rules, and a custom widget that follows
them looks and behaves native.

- A control is a function taking `*core.Ui` and returning `core.Response`
  (hovered, pressed, held, clicked, double, secondary, changed, focused,
  drag). Call it as a statement when the response is not needed.
- A container is a `begin` that returns a token record and an `end` that
  takes it. Content goes between them, usually only while the token says
  it is open, and `end` is called either way.
- Values live with the caller and are passed by pointer. Anything a widget
  must remember between frames lives in the per-id state store through
  `ui.get[T](u, id)`, and is swept when its widget stops appearing.
- Ids come from the label hashed under the current id scope. Text after
  `##` keeps an id apart without showing (`"x##close"`), and `###` makes only
  the text after it the id, so a label can change while its id holds
  (`"Saved 3 files###status"`). `ui.push_id`/`ui.pop_id` scope a run of
  widgets, as in a loop.
- Colors come only from theme roles, and sizes only from theme metrics,
  through the `paint` helpers.

## Core

| Module | What it holds |
|---|---|
| `geom` | `Vec2`, `Rect` (x, y, w, h), `Edges`, `Radii` and their arithmetic |
| `color` | `Color` (straight alpha), `rgb`, `rgba`, `hex(0xRRGGBBAA)`, `mix`, `fade` |
| `draw` | the draw list: rects, rounded rects, gradients, strokes, lines, circles, paths, clips and layers |
| `text` | fonts as glyph sources, shaping, measuring, wrapping and drawing text |
| `glyph`, `bitmap`, `atlas` | the glyph source contract, the built-in pixel face, the coverage atlas |
| `io` | `Input`, `Output`, key and button codes, cursors |
| `id`, `state` | id hashing and the per-id state store |
| `theme` | the `Theme` record and its defaults |
| `ui` | the `Ui` context, `begin`, `end`, `interact`, focus, ids and host requests |
| `layout` | where the next widget goes |
| `layer` | floating layers: windows, popups, modals and tooltips |
| `anim` | eased values over `theme.motion` |

### Layout

The ui keeps a stack of frames. A widget asks `layout.next` for a rect with a
size per axis and the frame places it. A size is one of

- `layout.px(v)`: exactly v logical pixels
- `layout.fill()`: the rest of the frame. Fill is greedy, so in a row it goes last
- `layout.frac(f)`: a share of the frame, gaps counted, so shares summing to 1 fill it exactly
- `layout.fill_min(least)`: fill while declaring the least size its content
  needs, which is how popups, menus and tooltips size to their content

Buttons size to their label and labelled controls fill the row. `width(w)`
overrides the next widget's width and `size(w, h)` both its sizes, and
`put(r)` pins its rect outside the flow.

```mach
core.layout.row(?u);
w.button(?u, "run");
core.layout.width(?u, core.layout.frac(0.5));
w.slider(?u, "rate", ?rate, range);
w.field(?u, "name", ?name, nil);
core.layout.end(?u);

# ok and cancel at the right of the row
core.layout.row_at(?u, core.layout.END, core.layout.CENTER);
w.button(?u, "ok");
w.button(?u, "cancel");
core.layout.end(?u);
```

`row`, `column` and `grid(cols)` open nested frames. `row_at` and
`column_at` also align: the items sit at the start, centre or end along the
frame, from the length they took the frame before, and each item shorter
than the frame sits at the start, centre or end across it.

Every begin needs its end. `core.end` reports any layout frame, id scope,
layer, theme, disabled run or clip a frame left open in `Output.open`, and a debug
build prints it once.

### Theme

A theme is a plain record. Assign fields to restyle, or copy one and push it
to restyle part of a frame.

```mach
u.theme.primary = core.hex(0x00C8FFFF);
u.theme.radius  = 3.0;

var quiet: core.Theme = u.theme;
quiet.text = quiet.muted;
core.ui.push_theme(?u, quiet);
# ...
core.ui.pop_theme(?u);
```

The roles are `background`, `surface`, `raised`, `overlay`, `primary`,
`secondary`, `tertiary`, `text`, `muted`, `on_primary`, `border`, `shadow`,
`success`, `warning` and `danger`. The metrics are `font`, `mono`, `radius`,
`border_w`, `pad`, `gap`, `unit`, `bar`, `motion` and `item`, the share of a
labelled row its frame takes. `theme.dark()` is the
default and `theme.light()` its pale counterpart.

The default look is flat and pixel exact. Frames are neutral gray, and
`primary` marks only values and choices: check and radio marks, grabs, fills
and the selected segment, tab or row. Every control is one `unit` tall (19px
on the 13px face), marks and grabs sit a sixth of the unit inside their
frame, and labelled frames take `item` of the row (0.65) with the label on
the right, or the whole row with no label. Change `unit`, `radius` or the colors and the proportions follow.

### Text

Face 0 is the built-in 7x13 pixel monospace face (the public-domain X11
misc-fixed font), drawn at whole multiples of its size so it stays crisp.
Any other face is a `glyph.Source`: a record of function pointers giving
line metrics, glyph boxes, kerning and coverage at a pixel size. Register it
with `text.set_face` to replace face 0 or `text.add_face` to add one, and
missing glyphs fall back through the faces in order.

## Host contract

Each frame the host fills a `core.Input`:

- time, pointer position and presence
- buttons held, pressed and released since the last frame (so a click within
  one frame still counts)
- wheel, modifiers, key presses, typed text, IME preedit and pasted text

Then it calls `core.begin(?u, in, width, height)` in device pixels, runs the
widgets, and calls `core.end(?u)`, which returns a `core.Output`:

- the cursor to show
- text to copy, and whether a paste was asked for
- whether IME is wanted, and the caret rect
- a time to wake at, and whether to redraw right away
- the stacks the frame left open, 0 when every begin met its end

`core.ui.set_scale(?u, s)` sets the device scale. Everything is laid out in
logical pixels and scaled at emission.

To draw, upload the atlas pages that changed (`atlas.page_count`,
`page_pixels`, `page_dirty`, `page_clean` on `u.text.atlas`), then the
vertices (`draw.verts`, `vert_count`) and indices (`draw.indices`,
`index_count`). Draw each `draw.Cmd` with its texture (an atlas page or a
host image) and scissor. Vertex colors are premultiplied.

## Widgets

Basic controls and containers are forwarded by name from `blit.widgets`.

| Widget | Call |
|---|---|
| label, paragraph | `label(u, s)`, `paragraph(u, s)` |
| button | `button(u, s)` |
| check box, toggle | `check(u, s, *bool)`, `toggle(u, s, *bool)` |
| radio | `radio(u, s, *usize, value)` |
| segmented | `segmented(u, labels, n, *usize)` |
| slider, number | `slider(u, s, *f32, Range)`, `number(u, s, *f32, Range)` |
| progress | `progress(u, frac, s)` |
| select | `select(u, label, *usize, options, n)` |
| field, text area | `field(u, label, *Buffer, hint)`, `field_with(u, label, *Buffer, Options)` for masked, read only or a max length, `textarea(u, key, *Buffer, h)`. Both undo and redo with ctrl+z and ctrl+y |
| list | `list(u, key, items, n, *usize, h)` |
| image, separator | `image(u, key, tex, w, h)` with layout sizes, `separator(u)` |
| canvas | `begin_canvas(u, key, w, h)` / `end_canvas`, a rect and its input for a widget of your own |
| panel | `begin_panel(u, key)` / `end_panel` |
| scroll | `begin_scroll(u, key, h)` / `end_scroll` |
| section | `begin_section(u, title)` / `end_section` |

The larger components are modules of their own. Several are kinds of one
thing: `list`, `tree` and `table` are all built on `rows`, the virtual
scrolling kind, and `select`, `menu` and `tooltip` are all built on `popup`.

| Module | Calls |
|---|---|
| `rows` | `begin`, `next`, `select`, `reveal`, `end`, visiting only the visible rows of any count |
| `tree` | `view(u, key, *Source, *u64, h)` over a `Source` of nodes by parent key |
| `table` | `begin(u, key, cols, n, count, h)`, `next`, `cell`, `end`, with resizable and sortable columns |
| `plot` | `begin`, `line`, `area`, `bars`, `scatter`, `end`, and `sparkline` |
| `color` | `swatch`, `picker`, hsv and hex helpers |
| `tabs` | `begin`, `tab`, `end`, with closing and reordering |
| `dock` | `space(u, key, rect)` docks windows dragged onto it by their title bar or a tab, `root`, `split`, `add` build a layout from code |
| `dnd` | `source`, `target`, `dragging`, `peek` |
| `popup` | `begin(u, key, anchor, *bool)`, `end` |
| `menu` | `begin_bar`, `begin`, `item(u, label, Shortcut)`, `separator`, `end`, `end_bar`, `begin_context`. Bodies run every frame so shortcuts fire while closed, and open menus take the arrow keys |
| `tooltip` | `show(u, rs, s)`, or `begin`/`end` for custom content |
| `modal` | `begin(u, title, *bool)`, `end`, and `confirm` |
| `toast` | `post(*Toasts, s, seconds, now)`, `show(u, *Toasts)` |
| `window` | `begin(u, title, Window)`, `end`, moved, resized from any edge (unless `fixed`) and collapsed by the user, `state_of` to pin, lock, collapse or place one from code |
| `persist` | `save(u, *bytes)` and `load(u, bytes, n)` for window and dock layout, `save_kinds`/`load_kinds` to add kinds of your own |

```mach
use blit.widgets.menu;

val bar:  menu.Bar  = menu.begin_bar(?u);
val file: menu.Menu = menu.begin(?u, "File");
# items run whether the menu is open or not, so ctrl+o fires while it is closed
if (menu.item(?u, "Open", menu.keys('O', core.io.MOD_CTRL)).clicked) { open(); }
menu.item(?u, "Close", menu.NONE);
menu.end(?u, file);
menu.end_bar(?u, bar);
```

A canvas is the way to make a widget of your own, such as a minimap or a model
viewer. `begin_canvas` takes a rect of the flow, claims it for clicks, drags and
the keyboard, clips drawing to it and scopes ids under it, so claims made
inside sit above it. The `Canvas` it returns holds the rect, the usual
response, the pointer relative to the rect, the buttons pressed on it (kept
while held, even off the rect), the drag motion and the wheel. The wheel is
not taken, so take it when the canvas zooms and an enclosing scroll area
stays put. A model viewer renders into a host texture of
`rect.w * u.scale` by `rect.h * u.scale` device pixels and draws it with
`draw.image`.

```mach
val c: w.Canvas = w.begin_canvas(?u, "viewer", core.layout.fill(), core.layout.fill());
if ((c.down & core.io.BUTTON_LEFT) != 0)   { orbit(?cam, c.delta); }
if ((c.down & core.io.BUTTON_MIDDLE) != 0) { pan(?cam, c.delta); }
if (c.wheel.y != 0.0) { zoom(?cam, core.ui.take_wheel(?u, c.rect).y); }
if (c.rs.focused && core.ui.key(?u, 'F')) { frame_all(?cam); }
core.draw.image(?u.dl, scene_tex, c.rect, core.Rect{w: 1.0, h: 1.0}, core.rgb(1.0, 1.0, 1.0));
w.end_canvas(?u, c);
```

`paint` holds the looks the widgets share: frames, tracks, grabs, marks,
arrows, title bars and close marks, plus the size helpers. `probe` drives a
`Ui` through scripted frames in tests.

## Building

```sh
mach check .
mach test .
cd demo/gallery && mach dep pull . && mach build . && ./out/linux-x86_64/debug/bin/gallery
```

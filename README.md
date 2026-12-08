# blit

A small, composable immediate-mode UI toolkit for [Mach](https://github.com/briar-systems/mach).

blit takes input and hands back triangles. It owns no window and no GPU, so it
drops into any host that can draw an indexed mesh. The look is crisp and
pixel-exact: a built-in pixel font, whole-pixel edges and one accent color,
all of it driven by a plain theme record.

```mach
core.begin(?u, input, width, height);

val p: w.Panel = w.begin_panel(?u, "settings");
if (w.button(?u, "apply").clicked) { apply(); }
w.check(?u, "enabled", ?enabled);
w.slider(?u, "volume", ?volume, w.Range{lo: 0.0, hi: 1.0, places: 2});
w.end_panel(?u, p);

val out: core.Output = core.end(?u);
```

## Features

- **Controls:** buttons, check boxes, toggles, radios, segmented choices,
  sliders, number drags, progress bars, selects and color pickers.
- **Text entry:** fields and text areas with selection, clipboard, IME, undo and
  redo, plus masked, read-only and length-limited fields.
- **Data:** lists, trees and sortable, resizable tables, all virtualised, plus
  plots and sparklines.
- **Windows:** floating windows that move, resize from any edge, collapse, pin
  and lock, and dock into split and tabbed layouts.
- **Overlays:** menu bars with keyboard shortcuts, context menus, popups,
  tooltips, modals and toasts.
- **Saved layouts:** window and dock layouts serialise to bytes for an app to
  keep between runs.
- **Custom widgets:** a canvas hands out a rect and its input for minimaps,
  viewers and anything else.

## Design

blit has two layers. `blit.core` is the base: geometry, color, the draw list,
text, input and output, ids, per-widget state, the theme, layout and layers.
`blit.widgets` is one module per widget, each built on `blit.core` alone.
A widget you write sits beside the built-in ones as an equal.

Every widget follows the same rules. Controls return a `Response`. Containers
are `begin`/`end` pairs. Values stay with the caller, and anything a widget
remembers between frames lives in a state store keyed by its id. Unbalanced
begin and end pairs are reported at the end of every frame.

## Using it

Add it to a project:

```sh
mach dep add . blit --git https://github.com/briar-systems/blit
```

A host fills a `core.Input` each frame, runs the frame and draws what comes
out: the draw list's vertices and indices, one command per texture and
scissor. `demo/gallery` is a complete host on GLFW and OpenGL that shows every
widget:

```sh
cd demo/gallery && mach dep pull . && mach build . && ./out/linux-x86_64/debug/bin/gallery
```

The API reference lives in [`doc/`](doc/blit/README.md).

## Building

```sh
mach check .
mach test .
```

## License

MIT. See [LICENSE](LICENSE).

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.18.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.17.1] - 2026-12-11

### Changed
- Requires mach 8 and builds against std 10.9.0 (briar-systems/mach#5311). `[project].mach` moves from `^7` to `^8` in the library and `demo/gallery`, and every pin lives in its `mach.toml` as `pin`, where the root had a `dep/std` gitlink. `.gitmodules` is gone and `dep/` is ignored, so `mach dep pull .` realizes it. The API is unchanged.
- `demo/gallery` builds against glfw 0.13.0 and gl 0.9.0, whose callback and loaded-pointer types are called by the platform's C convention.

## [0.17.0] - 2026-12-10

### Added
- A double click on a floating window's edge puts that axis back to the size `Window.rect` seeds, and one on a corner puts both back (#253). The opposite edge stays put. `Win.seed` carries the size, and `ui.release` ends a grab so holding on afterwards drags nothing.
- Resting the pointer on a label `ui.label_in` cut with an ellipsis shows its full text in a tip (#254). Every widget that draws its label through `label_in` gets it. A widget's own tooltip takes its place.
- `ui.overlay`, `ui.tip_size`, `ui.tip_rect` and `ui.draw_tip` give the tooltip surface, size and placement in core, with `TIP_DELAY`, `TIP_WIDTH` and `TIP_LAYER`. `tooltip` and `paint.overlay` draw through them.

### Changed
- Formatted with mach 7.14.

## [0.16.2] - 2026-12-08

### Fixed
- The library archive no longer carries the std runtime's process entry (#250). The runtime is imported for the tests only, with `#[testing] use std.runtime;`.

## [0.16.1] - 2026-12-08

### Changed
- Single constants carry their doc comment on the declaration's line, which mach 7.12 reads as its docstring, and runs of them read as aligned tables. The generated docs are unchanged apart from the version.

## [0.16.0] - 2026-12-08

### Added
- A primitive draw list with triangles as one backend (#230). `blit.core.prim` defines the primitives, one `Prim` case per kind (`rect`, `round`, `border`, `gradient`, `shadow`, `image`, `quads`, `triangle`, `polyline`, `trace`, `area`, `polygon`, `circle`, `ring`, `arc`, `fill`, `stroke`), in device pixels with premultiplied `color.Rgba8` colors. A host walks `draw.spans`, each `prim.Span` a layer, a clip and a range of `draw.prims`, and reads the side buffers `draw.points`, `draw.quads` and `draw.contours` by range, with `span_count`, `prim_count`, `point_count`, `quad_count` and `contour_count` beside them.
- `blit.core.expand`, the stock backend: `expand.build` turns a finished list into the 16-byte triangles and commands blit drew before, and `ui.triangles` (forwarded as `core.triangles`) builds them once a frame on the first ask after `end`.
- `tess.Cursor` writes a run of vertices and indices into reserved room with the mesh's lengths written once, and `geom.fit`, `geom.sharp`, `geom.scale_radii` and `color.unpack` join the helpers.
- `draw.area` fills between a polyline whose x never falls and a horizontal line, and `draw.trace` draws a thin line as one feathered quad a segment. Both cost one pass over their points whatever the shape (#228).
- `draw.run` and `draw.run_quad` draw a run of atlas quads in one color, the glyphs of a line, with the room reserved, the color premultiplied and the clip tested once (#228).
- `ui.points` lends a grow-only buffer of points the ui owns, for a widget that fills points and draws them before it returns (#228).
- A window's header response (#232): `Win.header` is the title bar's `Response` after the window took its own drag and collapse, so an app sees a right click, a double click or a hover on the title bar, for a context menu or a tooltip of its own. A press that moves past `dnd.THRESHOLD` is a drag and reports no click on its release.
- Window opacity (#233): `Window.fade` fades a window's chrome and content for a frame and `State.fade` keeps a fade the app may change at run time. Each runs from 0 for opaque to 1 for unseen, so the zeroed `Window` draws opaque, and the two multiply each other and any outer `draw.set_alpha`.
- Title bar items on windows (#231): `Window.items` and `Window.count` add the app's own `Item`s to a window's title bar, laid out right to left beside the built-in controls. An item shows an `Icon` (a short label, a cross, a pin, a chevron or the app's own `Painter`), has a tooltip, and is a button or, with `on` set, a toggle of that flag. `begin` writes each item's response back into it, so the app reads its click, and `menu.begin_under` hangs a menu under it, opened and closed by its press. Items that do not fit beside one unit of title hide. The collapse chevron, the close button and the new pin toggle, shown by `Window.pin` and bound to `State.pinned`, are items too.

### Changed
- Breaking: the draw list records primitives instead of triangles (#230). Every drawing call keeps its signature, culling, scaling, fading and pixel snapping, and appends one primitive, a glyph run one `quads` primitive per atlas page. Spans break on layer and clip but not texture, and `finish` orders them by layer as it ordered commands. `ui.end` no longer tessellates.
- Breaking: the triangles move to the expander (#230). `draw.Cmd`, `draw.Tex`, `draw.verts`, `draw.vert_count`, `draw.indices`, `draw.index_count`, `draw.cmds` and `draw.cmd_count` are now `expand.Cmd`, `expand.Tex` and the same accessors on an `expand.Expander`, which a host gets from `core.triangles(u)` after `core.end(u)`. The triangles match what the direct path drew, but a gradient's vertex colors may differ by one in a channel, since its ends are packed before it is shaded, and a shadow stacks its layers by its spread in device pixels, so a scaled one may stack one more. `draw.List` loses its `mesh`, `cmds`, `cur` and `page` fields.
- Breaking: a vertex is 16 bytes, a float position, a unorm16 uv pair and a premultiplied rgba8 color, written as one aligned store. A backend reads it as two f32, two normalized u16 and four normalized u8. `color.Rgba8` and `tess.Uv` name the packed forms, `color.pack` and `tess.uv` make them, `tess.quad_uv` draws between packed corners, and `draw.run_quad` takes packed corners (#229).
- `plot.area`, `plot.line` and `sparkline` draw with `draw.area` and `draw.trace` and allocate nothing per frame. A filled area of 300 points cost about a millisecond a frame through the path filler and now costs a few microseconds. A series whose x never falls is thinned to the lowest and highest point of each device pixel column it crowds (#228).
- Text and solid quads are cheaper to draw. Glyph and rect quads are written in one color without a gradient brush, a line's glyphs draw as one run, and a line measured and then drawn in the same frame is shaped once. A 30-widget panel builds in about half the time (#228).

## [0.15.0] - 2026-12-08

### Changed
- blit is rebuilt as a minimal core with widgets on top, and the whole public API changes. `blit.core` holds geometry, color, a layered draw list, the glyph cache and atlas, the host input and output contract, ids, the per-id state store, a plain theme record, and the ui with its layout and layer stacks. `blit.widgets` builds every control from it.
- The default look is pixel exact: a built-in 7x13 monospace face, edges on whole device pixels, one frame height for every control, and the accent color kept for values and choices.
- Floating windows resize from every edge and corner, and collapse, pin and lock. Window and dock layouts save to bytes and load back, and keeping them between runs is left to the app.

### Added
- Widgets: buttons, check boxes, toggles, radios, segmented choices, sliders, number drags, progress bars, selects, swatches and an inline color picker, text fields and text areas with undo, masking, read only and a length limit, lists, trees and tables on virtual scrolling rows, plots and sparklines, tabs, menu bars and context menus with shortcuts that fire while closed, popups, tooltips, modals, toasts, docking and drag and drop.
- A canvas widget hands out a rect with its pointer, buttons and wheel for drawing a widget of your own, and `image` draws a host texture.
- A gallery demo on glfw and OpenGL in `demo/gallery`, and generated API docs in `doc/blit`.

### Removed
- Per-widget style sheets, theme reflection and TOML themes, along with the mach-toml dependency.
- Rich text, the headless driver, the HUD and inspector, table freeze and reorder, wrapping flows and the chart extras.

## [0.14.1] - 2026-12-03

### Changed
- std and mach-toml are selected by release, `^10.5.0` and `^0.1.0`, and pinned at std 10.5.0 and mach-toml 0.1.0, so the release reproduces from its tag and can be selected by `version`. 0.14.0 followed both dev branches.

## [0.14.0] - 2026-12-01

### Added
- Fixed decimals and units for value editors (#214): a `Spec` carries a `value.Show`, built with `value.rounded(places, unit)`, `value.with_unit(unit)` or `value.exact()`, and `drag_as`, `drag_n_as` and `drag_scalars_as` take one. A rounded float is padded with zeros to its places and never shows a negative zero, a unit follows the value after a space, and the text field a double click opens still holds the exact value. `value.shown` formats a value the same way. The existing editors keep the exact text.

### Changed
- blit builds with mach 7. Its manifests use mach 7 keys, std and the new mach-toml dependency are pinned at their dev branches, and themes and saved state are read through mach-toml instead of `std.data.toml`.
- The library is imported by its source path, `use blit.lib.blit;`, since mach no longer resolves a bare `use blit;` (#211).

### Fixed
- A popup that would run off the bottom of the screen moves up until it fits, by the height it had the frame before, and a dropdown's list opens above the dropdown when there is no room below, never drawn off the screen for a frame (#215).

## [0.13.0] - 2026-10-02

### Changed
- An overlay's padding reads all four sides from its style's `pad`, as a window's does (#207), for overlays, tooltips and toasts. `overlay.Chrome.pad` is now a `theme.Edges` instead of one `f32`. The built-in themes pad every side equally, so their look is unchanged.

## [0.12.0] - 2026-10-01

### Added
- A wrapping flow layout (#203): `layout.rows` and the `Flow` options place items left to right and start a new row when the next would pass the right edge. A row is as tall as its tallest item, items align against their row (`start`, `center`, `end`, `stretch`), and an item wider than a row gets the row to itself and is cut by its own truncation (`fit_box`, `fit_pair`). `widget.flow` takes its item and row gaps from the `layout` style, and `begin_flow` / `end_flow` size a flow in its parent as `begin_stack` does. A flow sized `limit(fit(), 0, max)` wraps at `max`, which is how one wraps inside an overlay.

## [0.11.0] - 2026-10-01

### Added
- A passthrough central node in a dock space (#168): `dock.central` keeps one leaf open for what the app draws beneath the space, such as a 3D scene. It holds its share of the space while empty, never collapses, paints no background and takes no input there, so the app's own pixels and claims show through. `dock.central_area` says where it lies this frame, and a saved layout keeps it.
- A main menu bar (#196) that takes its row from the top of the free area, so a dock space placed from `free_area` begins below it.
- Keyed, replaceable toasts anchored to any rect (#165): `toast.post_keyed` replaces a toast in place by key, `toast.withdraw` takes one down before its time, and `toast.show_in` draws the stack inside any rect.
- Placing a window at a position in a leaf's tab stack and choosing the front tab (#175): `dock.insert` and `dock.select`, so a default layout never writes dock tree fields.
- A slider value fill (#167): the new `slider_fill` style kind fills the track up to the value per state, and a zero handle width gives a fill-only slider. It is transparent in the built-in themes.
- An `overflow` style field (#177): a label too wide for its box is cut with an ellipsis (the default) or clipped, for buttons, button groups, segmented controls, toggles, sliders, dropdowns and combos, tabs, window and modal titles, section headings, table headers, progress text and list rows.
- Factor fields state their own range in the theme field table (#192), and the theme editor's sliders use it.
- `Context.hwheel_taken` (#178), the horizontal counterpart of `wheel_taken`, so taking one wheel axis never blocks the other.

### Changed
- A scroll region (#164) and a table (#178) take the wheel only when they can move the way it turns, per axis, passing it to the enclosing region at their limits or with nothing to scroll.
- A docked window's body is padded from the `window` style exactly as a floating one's is (#174), so its content code is the same docked or floating.
- Section (#166) and tree row (#179) carets are sized by their style's `min_w`, defaulting to the caption's ascent, instead of the line height.
- Setting or pushing a paint's `fill` alone now gives a solid face: `fill_to` follows `fill` unless it is set too (#180), through pushes and pops, classes, `set`, `set_path`, TOML loading and saving.
- `dock.add` appends a window as the last tab in the order it was added, before and after the first draw, and moves a window already in the leaf to the end (#190).

### Fixed
- A tab's label is no longer cut with an ellipsis when the bar has room: tabs are laid out with their separator and take exactly their natural width, and a label within a sixty-fourth of a pixel of its box counts as fitting (#194, #198).
- Stale kind-range docs, and the deprecated `default = true` target key in every manifest (#181).
- The gallery's golden snapshot, after the slider fill and with its title tab whole.

## [0.10.1] - 2026-10-01

### Fixed
- The demo gallery's Style and themes section no longer asks for a frame every frame, and the gallery test fails if a section that should settle keeps asking (#160).

## [0.10.0] - 2026-10-01

The #92 epic: a first-class immediate-mode toolkit.

### Added
- Hashed widget ids scoped by an id stack (#94): `push_id_str`, `push_id_int`, `pop_id`, `id_of`, `##` and `###` labels, and same-frame collision counts.
- A per-id state store on the context (#95): typed `state.get[T]`, frame-age eviction and pinning, and save and load through TOML.
- The full host input contract (#96): host time and `dt`, five buttons as a mask, both wheel axes, held modifiers, key releases, a growable event queue, IME preedit with an IME rect, cursor shape requests, and `wake_at`/`next_frame` so an idle interface can sleep.
- Vector primitives (#79): triangles, outlines, lines and polylines with joins, rounded rects with per-corner radii, circles, arcs, paths with quadratic and cubic curves, linear gradients and feathered antialiasing, with path fills by sorted-edge sweep (#123).
- Public interaction primitives (#78): `blit.interact.hit` with hover, press, click, double click, drag and the local cursor, the one path every widget uses.
- Text styles (#80): several glyph sources and sizes, a style stack, a `text_faint` tier, truncation helpers, rich spans, atlas eviction, and an optional shaping hook in the glyph source.
- A data-driven style system (#81): a style record per registered widget kind with per-state paints, a push/pop override stack, named classes, TOML themes, built-in dark, light and high-contrast themes, a live theme editor, and one field table as the source of truth.
- A stack layout (#87): nesting horizontal and vertical stacks, alignment, fixed, fit, fill and fractional sizing with limits, same-line placement, and a hidden measuring first frame.
- Full windows and layer bands (#82): resize from every edge, close, auto-size, scrolling bodies, z order kept by the context, persistence, flags, and bands for docked, windows, overlays, popups, modals, tooltips and drag.
- Docking (#83): dock spaces with splits and tab stacks, drop targets and previews, splitters, tear-off, code-built layouts and persistence.
- Overlays, toasts and tooltips (#84), modal dialogs with a confirm helper (#100), drag and drop payloads (#99), and a disabled scope (#149).
- Widgets (#85): menus, menu bars and context menus (#104), tab bars (#105), a tree view (#106), tables (#107), value editors and a colour picker (#108), radio buttons, progress bars, separators and a filtering combo (#109), and richer lists (#110).
- Text editing parity and a text area (#98): word movement and deletion, click, double and triple click and drag selection, undo and redo, masked and read-only fields, a character count and caret blink.
- Charts (#86): uneven x, step series, exact u64 and f64 axes, no-gap bars, a caller-driven cursor and log scales.
- Animation and keyboard navigation (#88): animated values keyed by id with a reduce-motion switch, tab order, arrow groups and a focus ring.
- A built-in vector icon set (#89), usable inline in any text.
- Consumer draw spans (#101) for app-rendered content in paint order.
- A public headless test driver (#102) with label paths and golden snapshots.
- An interface inspector and a demo gallery (#90).
- A local benchmark in `demo/bench` (#103), timed in interleaved median batches (#119).

### Changed
- Breaking: widget ids are hashed from labels and keys instead of call order, and unlabelled widgets take a key argument (#94).
- Breaking: `Input` carries time, a button mask, `present`, `mods` and `wheel_x`, its event queue is host-owned storage set up with `input.init`, and button presses and releases are queue events (#96, #121). A host must set `present = 1` while the pointer is over the surface.
- Breaking: the draw list is indexed, colours are premultiplied, and every run carries a scissor rect and a kind; clipping is left to the renderer (#79). Channels replace `reserve_fill`/`grow_fill`.
- Breaking: the glyph source takes an optional `shape`, glyphs are keyed by glyph id, and font functions take a style (#80).
- Breaking: the context's layout fields are replaced by a layout stack (#87), `begin_window` takes a declaration (#82), the dock moves to `blit.dock` (#83), the list moves to `blit.list` (#110), and the chart API takes columns, series and axes (#86).
- Per-frame cost is below 0.9.0 on every bench scene and a steady frame allocates nothing (#152).

### Fixed
- `VERSION` matches `mach.toml`, checked at release (#91).
- Clip, origin, layer and run stacks grow instead of failing silently past a fixed depth (#97).
- A press and release between two frames is no longer lost (#121).
- Without a host clock, repeat clicks are single clicks (#137).
- The wheel over a popup no longer scrolls the region beneath it (#147).
- A change made by input or from code shows on the next frame without waiting for more input: one settle frame follows any frame with input, and setters that change what is shown ask for a frame (`context.redraw`) (#154).
- Window, popup and other container faces are opaque in the built-in themes, so content behind them no longer reads through under linear blending (#156).

## [0.9.0] - 2026-09-30

### Added
- A pluggable glyph source (#63): the caller supplies text metrics and rasterisation (e.g. TrueType), with the built-in 8x8 bitmap font as the zero-configuration default. blit never depends on TrueType.
- Docked containers (#63): side panels, collapsible sections and scrolling, alongside the floating windows.
- A data-driven theme and one interface scale (#64): a `Theme` record on the context with a default, and `context.px`/`set_scale` so every metric and text size scales together with no widget changes.
- A full widget set for a docked application panel (#65): row layout helpers, segmented choice, toggle, slider with a live reading, wrapping note text, button rows and grids, and a scrolling list with selection and search.
- Keyboard focus, text input and a text field (#66): typed codepoints, key events with modifiers and a clipboard hand-off through `blit.input`, a text field with caret, selection, filter and Enter/Escape, and a `typing` query.
- Charts (#68): line, bar and sparkline widgets with axes, ticks, labels and a hover read-out, `blit.chart`.
- An image widget and external textures in the draw list (#69): a per-run opaque texture handle (0 = the atlas) and a filter, an image widget over a consumer texture, and a colour-mapped grid, so any renderer can bind its own textures.

### Breaking
- sRGB output, atlas on the context, and integer texture handles (#63, #69): the global atlas functions and `GLYPH_*`/`ATLAS_*` constants are gone, the atlas lives on the context, `Run.tex` and the texture API move from `ptr` to `u64` handles. Pre-1.0, so a minor bump.

## [0.8.0] - 2026-09-26

### Breaking
- chore: blit and `demo/harness` require Mach 6 (`mach = "^6"`) and std 9.0 (`^9.0`, pinned to v9.0.0), and CI seeds Mach v6.0.0 (#59). A consumer on Mach 5 or std 8 stays on 0.7.x. The public surface is unchanged.

### Changed
- test: every test is named `test subject__case` as Mach 6 requires and pruned to the test policy, so `mach test .` runs 35 tests in place of 53 (#59). Tests of one-line functions and tests another test covers are gone, and test-only helpers are `#[testing]`.

## [0.7.1] - 2026-09-25

### Changed
- chore: the library entry moves from `src/blit.mach` to `src/lib/blit.mach` (#55), as across the family (briar-systems/.github#107). Its full module path is now `blit.lib.blit` where it was `blit.blit`. A bare `use blit;` binds it as before, and every other module path (`blit.widget`, `blit.context`, `blit.draw`, ...) is unchanged.
- chore: the harness leaves the library for `demo/harness/`, its own project with a path dependency on this checkout (#55). `[artifact.harness]` is gone, so blit ships no binary artifact, and the demo imports the library through a bare `use blit;` as a consumer would. It never hosted tests: the library entry reaches `std.runtime`, so `mach test .` collects the same 53 tests as before. CI builds the demo as a subproject and `.github/ci/verify.sh` runs it in each profile.

## [0.7.0] - 2026-09-25

### Changed
- **Breaking: builds against std 8.0.0 and requires mach 5.12** (#51). `[dep.std]` moves from `^6.0` to `^8.0`, realized to v8.0.0 by the committed `dep/std` gitlink, and `[project].mach` rises from `^5.9` to `^5.12`, which std 8 requires. Resolution is flat, so a consumer of blit must move to std 8 and mach 5.12 with it, and must rebuild anything that links std rather than only recompiling against the new sources. No API or behaviour changes: nothing here calls `io.runtime.make`, reads `data.toml.Value` or uses `buffers.SecretSource`, the surfaces std 7 and 8 changed, and the page allocator now honouring `align` is built only by tests and the harness, which pass unchanged. The library itself allocates through the caller's allocator.
- lib: `blit.mach` now uses `std.runtime`, as the other libraries in the family do (#51). mach 5.12 tests only the selected artifact's closure (briar-systems/mach#3813), and until now only the harness reached `std.runtime`, so `mach test .` failed to link with no `_start`. Every module that holds a test is reached from `blit.mach`, so all 53 tests are still collected on every target.
- ci: the lib job seeds mach v5.12.0 until the family pin moves (briar-systems/.github#103) (#51).

## [0.6.0] - 2026-09-19

### Changed
- dep: std moves from tag/v4.0.0 to `^6.0` pinned at v6.0.0, and the compiler range is `mach = "^5.9"` (#48). blit uses only `std.types`, `std.allocator`, `std.print` and `std.runtime`, none of which changed shape between 4.0.0 and 6.0.0, so no blit API or behaviour changes.
- ci: the tag-triggered workflow is `cd.yml` (was `release.yml`), and it sets a `concurrency` group on the tag with `cancel-in-progress: false`, so a tag push GitHub delivers twice publishes once.

## [0.5.0] - 2026-09-17

### Changed
- context: **`begin_surface` and `push_clip` take local coordinates, and surface origins accumulate** (#38). Every rect a caller passes is now in the current local space, so a surface opened inside another is placed and scrolled relative to the outer surface's content. **Root-level calls are unaffected**, because the origin is zero there. Only `begin_surface` or `push_clip` calls made inside a surface change: pass the rect in that surface's local space instead of converting it to screen space. Clips are still kept in screen space and always intersect with the active clip, so a nested region or clip can never draw outside its parent. A layer (and so a popup) remains a root at the screen origin. `Surface.x`/`y` now echo the rect as passed, in the parent's local space. The cursor, `input_visible` and `Window.x`/`y` are unchanged, and their docs now say which space they use.
- widget: migrating from 0.3.x: `region_clicked` and every widget hit-test inside a surface use local coordinates since 0.4.0. See the note under 0.4.0.

## [0.4.0] - 2026-09-17

### Added
- context: layers. `push_layer`/`pop_layer` open a screen-space overlay, `end()` composes the draw list by layer, and `Run` carries its `layer`.
- context: claim-based input routing. `claim`, `reserve_claim` and `fill_claim` record interactive rects, and `hover` holds the topmost claimant under the cursor. Frame N's input is routed by frame N-1's claims at frame N's cursor, so a widget is interactive from the frame after it first appears. `blit.hit` holds the claim list and resolver.
- widget: `begin_popup`/`end_popup` open an overlay column. A press outside an open popup dismisses it and is consumed.
- draw: `reserve` grows a draw list to a known vertex count.

### Changed
- context: **a press in the first frame a widget exists does nothing.** Input in frame N is routed by the rects widgets claimed in frame N-1, so a widget becomes clickable one frame after it first appears. A widget that appears in response to a click (a popup, a newly revealed button) cannot be pressed in the frame it appears. This is a deliberate property of topmost-at-point routing, not a bug.
- widget: **the dropdown's option list is now an overlay popup.** It no longer pushes the widgets after it down, so the layout continues directly under the header whether the dropdown is open or not. A layout that relied on the open dropdown's extra height needs its own spacing. A press outside the open list closes it without reaching what lies beneath.
- widget: `begin_panel` and `begin_window` return a `Block`, and `end_panel`/`end_window` take it, instead of a `usize` vertex handle.
- widget: panels, windows and popups claim their whole rect, so a click on their empty area no longer reaches the widget they cover.
- widget: each dropdown takes one more id (its popup), so ids after a dropdown shift by one.
- widget: **`region_clicked` takes local coordinates inside a surface** (added to these notes after release; it shipped in 0.4.0 unlisted). Through 0.3.x it compared its rect with the cursor in screen space, as its docs said. In 0.4.0 it hit-tests like every other widget, shifted by the surface origin. At the root nothing changes. Inside a surface, pass the same local rect you draw the affordance with, not a screen-space rect.
- manifest: `[project]` declares the compiler range `mach = "^5.3"`, so mach 5.3 and later no longer warn about a missing range.
- license: copyright is attributed to Briar Systems LLC.
- ci: releases are published by the family release workflow (`briar-systems/.github` `mach-release.yml`). Pushing a `v*` tag runs verify, the full CI tier and publish, and `workflow_dispatch` rehearses the same path. `ci.yml` accepts `heavy` as a `workflow_call` input, and pull requests run as before.

### Fixed
- widget: an open dropdown no longer loses its click to a window called after it (#1). Input goes to whatever is painted on top.
- widget: widgets inside a surface are clickable where they paint (added to these notes after release; fixed in 0.4.0 unlisted). Through 0.3.x a button, checkbox, slider or dropdown in a surface painted at its local position plus the surface origin but hit-tested its unshifted rect, so it did not respond where it appeared. That was measured with a button in a surface at (100, 100). Any workaround that passed shifted coordinates to widgets inside a surface should be removed.
- context: a frame that closes more than `RUN_DEPTH` spans no longer leaves the extra vertices outside every span. The last span absorbs them, as documented.
- widget: a panel or window background that could not be emitted no longer lets its end call rewrite some other quad.

## [0.3.1] - 2026-09-16

### Changed
- deps: std moves to `tag/v4.0.0` (90b2f11), which requires mach 5.2.0 or later. blit uses none of the names that 4.0.0 removed or moved, and the std types in its API (`allocator.Error`, `err`, `res`) are unchanged, so no source changes were needed.

## [0.3.0] - 2026-09-16

### Added
- manifest: `linux-arm64` and `darwin-aarch64` targets, so the native aarch64 hosts build and test for themselves instead of falling back to linux-x86_64.
### Changed
- ci: CI runs the family pipeline (`briar-systems/.github` `mach-lib.yml`) on the pinned, checksum-verified mach seed: debug and release build and test, `mach fmt --check` and an all-targets release build on x86_64-linux for pull requests into dev, plus native aarch64-linux, windows and darwin legs for pull requests into main. A `gate` job is the one required check.
- deps: std moves to `tag/v3.2.0` (62bd03f). blit uses none of the io surfaces that changed in 3.x, so no source changes were needed.
- toolchain: Moved to Mach 5.0 and std 2.1. The manifest follows the mach 5 schema, `mach.lock` is replaced by the `dep/std` gitlink pinned to `tag/v2.1.0`, and `blit` is the default static artifact so a consumer's bare `use blit;` binds `blit.blit`.
- draw: `init`, `push_vert` and `push_quad` return `err[allocator.Error]` instead of `Option[str]`, and `free` returns `err[allocator.Error]` instead of nothing, leaving the buffer owned when the release is refused.
- font: `build_atlas` returns `err[allocator.Error]` instead of `Option[str]`.
- context: `init` returns `err[allocator.Error]` instead of `Option[str]`, and `free` returns `err[allocator.Error]` instead of nothing.

### Fixed
- version: `VERSION` matches `mach.toml` again. v0.2.1 shipped reporting 0.2.0.

## [0.2.1] - 2026-08-09

### Changed
- manifest: Re-touched to RFC-exact totality per mach#1964/mach#1979.

## [0.2.0] - 2026-07-07

Overhauls the build manifest to comply with the v2 build system schema.

### Changed
- manifest: Migrated manifest to v2 schema (`[artifact.blit]`, `[artifact.harness]`).
- deps: Updated `mach-std` dependency to the git URL.

## [0.1.2] - 2026-06-19

### Fixed
- version: Aligned VERSION constant with mach.toml.

## [0.1.1] - 2026-06-19

### Added
- Initial releases of blit.

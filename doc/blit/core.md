[blit](README.md) / **core**

# blit.core

the core: geometry, color, drawing, text, input, ids, state, theme and the ui

every widget is built from these and nothing else, so a widget written
outside blit is a peer of the built-in ones.

Source: [`src/core.mach`](../../src/core.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `geom` | `module` | [`blit.core.geom`](core/geom.md) | points, rects, edges and corner radii in logical pixels, y down |
| `color` | `module` | [`blit.core.color`](core/color.md) | straight-alpha colors with components in [0, 1] |
| `path` | `module` | [`blit.core.path`](core/path.md) | a vector path of lines and quadratic and cubic curves, flattened when drawn |
| `tess` | `module` | [`blit.core.tess`](core/tess.md) | tessellation: vertex buffers and antialiased filled and stroked shapes |
| `prim` | `module` | [`blit.core.prim`](core/prim.md) | primitives: what a draw list records, one tagged record per kind of shape |
| `draw` | `module` | [`blit.core.draw`](core/draw.md) | the draw list: shapes, glyphs and images recorded as primitives in spans |
| `expand` | `module` | [`blit.core.expand`](core/expand.md) | the stock backend: a finished draw list expanded into indexed triangles |
| `glyph` | `module` | [`blit.core.glyph`](core/glyph.md) | the glyph source contract: where text gets its metrics and coverage |
| `bitmap` | `module` | [`blit.core.bitmap`](core/bitmap.md) | the built-in 7x13 pixel face, face 0 of every context |
| `atlas` | `module` | [`blit.core.atlas`](core/atlas.md) | the glyph atlas: fixed RGBA8 pages glyphs are packed into on demand |
| `text` | `module` | [`blit.core.text`](core/text.md) | text: glyph sources, the glyph cache and atlas, and lines of utf-8 text |
| `io` | `module` | [`blit.core.io`](core/io.md) | the host contract: what a frame reads in and what it hands back |
| `id` | `module` | [`blit.core.id`](core/id.md) | widget ids: 64-bit hashes of keys under a parent scope, never zero |
| `state` | `module` | [`blit.core.state`](core/state.md) | state that outlives a frame, kept by widget id and type |
| `theme` | `module` | [`blit.core.theme`](core/theme.md) | the theme: a palette of color roles, the fonts and a few metrics |
| `ui` | `module` | [`blit.core.ui`](core/ui.md) | the ui: one frame of input in, one draw list and output back |
| `layout` | `module` | [`blit.core.layout`](core/layout.md) | layout: where the next widget goes |
| `layer` | `module` | [`blit.core.layer`](core/layer.md) | floating layers: surfaces that paint and take input above what came before |
| `anim` | `module` | [`blit.core.anim`](core/anim.md) | animated values: numbers easing toward a target over the theme's motion time |
| `Vec2` | `rec` | [`blit.core.geom.Vec2`](core/geom.md#vec2) | a point or a 2d extent |
| `Rect` | `rec` | [`blit.core.geom.Rect`](core/geom.md#rect) | an axis-aligned rect from its top-left corner and size |
| `Edges` | `rec` | [`blit.core.geom.Edges`](core/geom.md#edges) | distances in from each side of a rect |
| `Radii` | `rec` | [`blit.core.geom.Radii`](core/geom.md#radii) | a radius per corner, clockwise from top-left |
| `Color` | `rec` | [`blit.core.color.Color`](core/color.md#color) | a straight-alpha color |
| `rgb` | `fun` | [`blit.core.color.rgb`](core/color.md#rgb) | an opaque color from its three color channels |
| `rgba` | `fun` | [`blit.core.color.rgba`](core/color.md#rgba) | a color from its four channels |
| `hex` | `fun` | [`blit.core.color.hex`](core/color.md#hex) | a color from 0xRRGGBBAA |
| `Font` | `rec` | [`blit.core.text.Font`](core/text.md#font) | a face and a size in logical pixels |
| `Input` | `rec` | [`blit.core.io.Input`](core/io.md#input) | what the host gathered since the last frame |
| `Output` | `rec` | [`blit.core.io.Output`](core/io.md#output) | what the frame asks of the host |
| `Theme` | `rec` | [`blit.core.theme.Theme`](core/theme.md#theme) | a look: color roles, fonts and metrics |
| `Ui` | `rec` | [`blit.core.ui.Ui`](core/ui.md#ui) | one ui: its input, output, drawing, state and the stacks a frame opens |
| `Sense` | `rec` | [`blit.core.ui.Sense`](core/ui.md#sense) | what a claimed rect answers to: hover alone when all are false |
| `Response` | `rec` | [`blit.core.ui.Response`](core/ui.md#response) | what one claimed rect did this frame, the value every control returns |
| `Size` | `tag` | [`blit.core.ui.Size`](core/ui.md#size) | a size a widget asks the layout for along one axis |
| `init` | `fun` | [`blit.core.ui.init`](core/ui.md#init) | open a ui with the default theme over the built-in bitmap face |
| `free` | `fun` | [`blit.core.ui.free`](core/ui.md#free) | release everything the ui keeps |
| `begin` | `fun` | [`blit.core.ui.begin`](core/ui.md#begin) | start a frame |
| `end` | `fun` | [`blit.core.ui.end`](core/ui.md#end) | finish the frame |
| `triangles` | `fun` | [`blit.core.ui.triangles`](core/ui.md#triangles) | the frame's triangles, expanded from the finished draw list on the first ask |
| `interact` | `fun` | [`blit.core.ui.interact`](core/ui.md#interact) | claim a rect for an id and report what the pointer and keyboard did to it |


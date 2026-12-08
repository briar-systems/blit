[blit](../README.md) / **core**

# blit.core

the core: geometry, color, drawing, text, input, ids, state, theme and the ui

every widget is built from these and nothing else, so a widget written
outside blit is a peer of the built-in ones.

The directory's root module is [`blit.core`](../core.md).

| Module | |
| :--- | :--- |
| [`anim`](anim.md) | animated values: numbers easing toward a target over the theme's motion time |
| [`atlas`](atlas.md) | the glyph atlas: fixed RGBA8 pages glyphs are packed into on demand |
| [`bitmap`](bitmap.md) | the built-in 7x13 pixel face, face 0 of every context |
| [`color`](color.md) | straight-alpha colors with components in [0, 1] |
| [`draw`](draw.md) | the draw list: shapes, glyphs and images recorded as primitives in spans |
| [`expand`](expand.md) | the stock backend: a finished draw list expanded into indexed triangles |
| [`geom`](geom.md) | points, rects, edges and corner radii in logical pixels, y down |
| [`glyph`](glyph.md) | the glyph source contract: where text gets its metrics and coverage |
| [`id`](id.md) | widget ids: 64-bit hashes of keys under a parent scope, never zero |
| [`io`](io.md) | the host contract: what a frame reads in and what it hands back |
| [`layer`](layer.md) | floating layers: surfaces that paint and take input above what came before |
| [`layout`](layout.md) | layout: where the next widget goes |
| [`path`](path.md) | a vector path of lines and quadratic and cubic curves, flattened when drawn |
| [`prim`](prim.md) | primitives: what a draw list records, one tagged record per kind of shape |
| [`state`](state.md) | state that outlives a frame, kept by widget id and type |
| [`tess`](tess.md) | tessellation: vertex buffers and antialiased filled and stroked shapes |
| [`text`](text.md) | text: glyph sources, the glyph cache and atlas, and lines of utf-8 text |
| [`theme`](theme.md) | the theme: a palette of color roles, the fonts and a few metrics |
| [`ui`](ui.md) | the ui: one frame of input in, one draw list and output back |


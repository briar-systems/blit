[blit](../README.md) / [core](README.md) / **bitmap**

# blit.core.bitmap

the built-in 7x13 pixel face, face 0 of every context

printable ascii, latin-1 and U+FFFD in a fixed 7 by 13 cell with an 11
pixel ascent, drawn at a whole multiple of its 13 pixel size so every texel
stays a crisp block. the bitmaps are the public-domain misc-fixed 7x13 font
from X11, 13 row bytes per glyph with bit 0 leftmost.

Source: [`src/core/bitmap.mach`](../../../src/core/bitmap.mach)

Uses types from [`blit.core.glyph`](glyph.md).

| Functions | |
| :--- | :--- |
| [`source`](#source) | the face as a glyph source |

---

## Functions

### source

```mach
pub fun source() blit.core.glyph.Source
```

the face as a glyph source

| Parameter | |
| :--- | :--- |
| **returns** | a stateless source with no kerning or shaping |


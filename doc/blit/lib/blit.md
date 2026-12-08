[blit](../README.md) / [lib](README.md) / **blit**

# blit.lib.blit

blit: a minimal, composable immediate-mode ui toolkit

blit.core holds the base definitions every widget is built from, and
blit.widgets the widgets, one module each.

Source: [`src/lib/blit.mach`](../../../src/lib/blit.mach)

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `VERSION` | `str` | `$mach.project.version` | the library version |

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `core` | `module` | [`blit.core`](../core.md) | the core: geometry, color, drawing, text, input, ids, state, theme and the ui |
| `widgets` | `module` | [`blit.widgets`](../widgets.md) | the widgets, one module each, built on blit.core alone |


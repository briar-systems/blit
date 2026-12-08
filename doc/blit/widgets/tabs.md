[blit](../README.md) / [widgets](README.md) / **tabs**

# blit.widgets.tabs

a tab bar choosing one of the tabs declared between begin and end

the caller keeps the selected index and the tabs' data, and the bar
reports what to change through its token: closed is the index whose close
mark was clicked and moved_from and moved_to a reorder by dragging a tab
onto another, each NONE when nothing happened. a tab of another bar dropped
on this one reports arrived_at, the index it was dropped before, with the
bar and index it came from. a tab is selected when
pressed. tabs wider together than the bar shrink to fit and cut their
labels with an ellipsis. a dragged tab carries a TabDrag of kind KIND, so a
dock can take tabs from its leaves' bars.

Source: [`src/widgets/tabs.mach`](../../../src/widgets/tabs.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`TabDrag`](#tabdrag) | `rec` | the payload of a dragged tab |
| [`Tabs`](#tabs) | `rec` | an open tab bar |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a bar across the frame over the caller's selected index |
| [`tab`](#tab) | one tab, selected when pressed, with a close mark when closable |
| [`end`](#end) | close the bar, taking drops on the space after its tabs |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `NONE` | `usize` | `0xFFFFFFFFFFFFFFFF` | no index, as closed and moved_from report when nothing happened |
| `KIND` | `str` | `"blit.tab"` | the drag kind tabs carry |

## Types

### TabDrag

```mach
pub rec TabDrag {
    bar:   u64;
    index: usize;
}
```

the payload of a dragged tab

| Field | Type | |
| :--- | :--- | :--- |
| `bar` | `u64` | the id of the bar it came from |
| `index` | `usize` | its index in that bar |

### Tabs

```mach
pub rec Tabs {
    id:         u64;
    rect:       blit.core.geom.Rect;
    selected:   *usize;
    count:      usize;
    closed:     usize;
    moved_from: usize;
    moved_to:   usize;
    arrived_at: usize;
    from_bar:   u64;
    from_index: usize;
    pen:        f32;
    fit:        f32;
    natural:    f32;
}
```

an open tab bar

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the bar's id |
| `rect` | `blit.core.geom.Rect` | the bar |
| `selected` | `*usize` | the caller's selected index |
| `count` | `usize` | tabs declared so far |
| `closed` | `usize` | the index closed this frame, or NONE |
| `moved_from` | `usize` | the index dragged onto another this frame, or NONE |
| `moved_to` | `usize` | the index it was dropped on, or NONE |
| `arrived_at` | `usize` | the index a tab of another bar was dropped before, or NONE |
| `from_bar` | `u64` | the bar that tab came from |
| `from_index` | `usize` | its index there |
| `pen` | `f32` | where the next tab starts |
| `fit` | `f32` | how much tabs shrink to fit |
| `natural` | `f32` | the tabs' natural widths so far |

## Functions

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, key: str, selected: *usize) Tabs
```

open a bar across the frame over the caller's selected index

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the bar's id |
| `selected` | the caller's selected index |
| **returns** | the open bar |

### tab

```mach
pub fun tab(u: *blit.core.ui.Ui, t: *Tabs, label: str, closable: bool) blit.core.ui.Response
```

one tab, selected when pressed, with a close mark when closable

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `t` | the open bar |
| `label` | the tab's label, also its id |
| `closable` | show a close mark |
| **returns** | the tab's response, changed when it became selected |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, t: *Tabs)
```

close the bar, taking drops on the space after its tabs

| Parameter | |
| :--- | :--- |
| `u` | the ui the bar is in |
| `t` | the bar |


[blit](../README.md) / [widgets](README.md) / **table**

# blit.widgets.table

a table: a header of resizable, sortable columns over rows of cells

the caller owns the data and its order. the header reports which column
sorts and in which direction, and the caller sorts. column widths live in
the state store, seeded from the columns and dragged at their edges. rows
are visited through blit.widgets.rows, so only visible rows cost anything,
and cell pins the layout to one cell, clipped, for any widget to fill.

Source: [`src/widgets/table.mach`](../../../src/widgets/table.mach)

Uses types from [`blit.core.geom`](../core/geom.md), [`blit.core.ui`](../core/ui.md), [`blit.widgets.rows`](rows.md).

| Type | | |
| :--- | :--- | :--- |
| [`Column`](#column) | `rec` | one column of a table |
| [`Table`](#table) | `rec` | an open table |

| Functions | |
| :--- | :--- |
| [`begin`](#begin) | open a table of n columns over a count of rows in a viewport h tall, header included |
| [`next`](#next) | move to the next visible row, false when none remain |
| [`cell`](#cell) | pin the layout to column c of the current row, clipped to it |
| [`end`](#end) | close the table and its rows view |

---

## Constants

| Name | Type | Value | |
| :--- | :--- | :--- | :--- |
| `MAX_COLUMNS` | `usize` | `64` | most columns a table holds, more are not drawn |

## Types

### Column

```mach
pub rec Column {
    title:    str;
    width:    f32;
    min:      f32;
    sortable: bool;
}
```

one column of a table

| Field | Type | |
| :--- | :--- | :--- |
| `title` | `str` | the header's label |
| `width` | `f32` | the starting width, 0 for a default |
| `min` | `f32` | the least width |
| `sortable` | `bool` | clicking the title sorts by it |

### Table

```mach
pub rec Table {
    id:         u64;
    rows:       blit.widgets.rows.Rows;
    cols:       *Column;
    n:          usize;
    widths:     *f32;
    header:     blit.core.geom.Rect;
    sort:       usize;
    descending: bool;
    clipped:    bool;
}
```

an open table

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the table's id |
| `rows` | `blit.widgets.rows.Rows` | the rows view under the header |
| `cols` | `*Column` | the columns, n of them |
| `n` | `usize` | columns drawn |
| `widths` | `*f32` | the current width of each column |
| `header` | `blit.core.geom.Rect` | the header row |
| `sort` | `usize` | the column the caller should sort by, n for none |
| `descending` | `bool` | whether that sort runs high to low |
| `clipped` | `bool` | a cell's clip is open |

## Functions

### begin

```mach
pub fun begin(u: *blit.core.ui.Ui, key: str, cols: *Column, n: usize, count: usize, h: blit.core.ui.Size) Table
```

open a table of n columns over a count of rows in a viewport h tall, header included

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `key` | the table's id |
| `cols` | the columns |
| `n` | how many columns, at most MAX_COLUMNS drawn |
| `count` | rows in all |
| `h` | the viewport's height, header included |
| **returns** | the open table, before its first row |

### next

```mach
pub fun next(u: *blit.core.ui.Ui, t: *Table) bool
```

move to the next visible row, false when none remain

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table |
| **returns** | whether there is a row to draw |

### cell

```mach
pub fun cell(u: *blit.core.ui.Ui, t: *Table, c: usize) blit.core.geom.Rect
```

pin the layout to column c of the current row, clipped to it

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table, on a row |
| `c` | the column |
| **returns** | the cell's content rect, inside its margins |

### end

```mach
pub fun end(u: *blit.core.ui.Ui, t: *Table)
```

close the table and its rows view

| Parameter | |
| :--- | :--- |
| `u` | the ui the table is in |
| `t` | the table |


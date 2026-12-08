[blit](../README.md) / [widgets](README.md) / **section**

# blit.widgets.section

a collapsible section: a header row that opens and closes the content under it

Source: [`src/widgets/section.mach`](../../../src/widgets/section.mach)

Uses types from [`blit.core.ui`](../core/ui.md).

| Type | | |
| :--- | :--- | :--- |
| [`Section`](#section) | `rec` | a section as begin_section left it, handed to end_section |

| Functions | |
| :--- | :--- |
| [`begin_section`](#begin_section) | a header that toggles open |
| [`end_section`](#end_section) | close a section, taking the height its content used |

---

## Types

### Section

```mach
pub rec Section {
    id:   u64;
    open: bool;
}
```

a section as begin_section left it, handed to end_section

| Field | Type | |
| :--- | :--- | :--- |
| `id` | `u64` | the section's id |
| `open` | `bool` | its content is shown this frame |

## Functions

### begin_section

```mach
pub fun begin_section(u: *blit.core.ui.Ui, title: str) Section
```

a header that toggles open. draw the content only when the result is open, then end_section either way

| Parameter | |
| :--- | :--- |
| `u` | the ui to draw into |
| `title` | the header's label, also the section's id |
| **returns** | the section, open when its content should be drawn |

### end_section

```mach
pub fun end_section(u: *blit.core.ui.Ui, s: Section)
```

close a section, taking the height its content used

| Parameter | |
| :--- | :--- |
| `u` | the ui the section is in |
| `s` | the section begin_section returned |


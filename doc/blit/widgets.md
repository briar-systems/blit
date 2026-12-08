[blit](README.md) / **widgets**

# blit.widgets

the widgets, one module each, built on blit.core alone

the basic controls and containers are forwarded here by name, so
`use w: blit.widgets;` reaches w.button, w.check, w.begin_panel and the
rest. the larger components are modules of their own, imported as
`use table: blit.widgets.table;`.

Source: [`src/widgets.mach`](../../src/widgets.mach)

## Forwards

| Name | Kind | From | |
| :--- | :--- | :--- | :--- |
| `paint` | `module` | [`blit.widgets.paint`](widgets/paint.md) | the looks widgets share: control faces, surfaces and small marks |
| `probe` | `module` | [`blit.widgets.probe`](widgets/probe.md) | test helpers: a ui over a fixed window driven frame by frame |
| `label` | `fun` | [`blit.widgets.label.label`](widgets/label.md#label) | one line of text, a control row tall so it lines up with controls beside it |
| `paragraph` | `fun` | [`blit.widgets.label.paragraph`](widgets/label.md#paragraph) | text wrapped to the width of the frame, as tall as its lines |
| `button` | `fun` | [`blit.widgets.button.button`](widgets/button.md#button) | a button as wide as its label, clicked on release over it or by enter or space |
| `check` | `fun` | [`blit.widgets.check.check`](widgets/check.md#check) | a unit square box with its label on the right, flipping v when clicked |
| `toggle` | `fun` | [`blit.widgets.toggle.toggle`](widgets/toggle.md#toggle) | a two unit track whose grab slides to the on side, flipping v when clicked |
| `radio` | `fun` | [`blit.widgets.radio.radio`](widgets/radio.md#radio) | a round button with its label on the right, filled while choice holds value |
| `segmented` | `fun` | [`blit.widgets.segmented.segmented`](widgets/segmented.md#segmented) | n labels across the row, the chosen one in primary, changed when the choice moves |
| `slider` | `fun` | [`blit.widgets.slider.slider`](widgets/slider.md#slider) | a row-wide track whose grab follows v, dragged or stepped with the arrow keys |
| `Range` | `rec` | [`blit.widgets.slider.Range`](widgets/slider.md#range) | the values a slider or number moves through |
| `progress` | `fun` | [`blit.widgets.progress.progress`](widgets/progress.md#progress) | a row-wide bar filled to frac, s centred over it when given |
| `separator` | `fun` | [`blit.widgets.separator.separator`](widgets/separator.md#separator) | a gap thick rule across the flow, upright in a row |
| `image` | `fun` | [`blit.widgets.image.image`](widgets/image.md#image) | texture tex stretched whole and untinted over a w x h rect, clickable under key |
| `Canvas` | `rec` | [`blit.widgets.canvas.Canvas`](widgets/canvas.md#canvas) | what a canvas got this frame |
| `begin_canvas` | `fun` | [`blit.widgets.canvas.begin_canvas`](widgets/canvas.md#begin_canvas) | take a w x h rect of the flow and its input, drawing clipped to it until end_canvas |
| `end_canvas` | `fun` | [`blit.widgets.canvas.end_canvas`](widgets/canvas.md#end_canvas) | close a canvas, ending its clip and id scope |
| `field` | `fun` | [`blit.widgets.field.field`](widgets/field.md#field) | a field labelled key on the right |
| `field_with` | `fun` | [`blit.widgets.field.field_with`](widgets/field.md#field_with) | a field with options: masked, read only or held to a length |
| `Options` | `rec` | [`blit.widgets.field.Options`](widgets/field.md#options) | a field's options |
| `Buffer` | `rec` | [`blit.widgets.field.Buffer`](widgets/field.md#buffer) | utf-8 text in caller-owned bytes, kept NUL-terminated within cap |
| `buffer` | `fun` | [`blit.widgets.field.buffer`](widgets/field.md#buffer-1) | a buffer over cap bytes at data, holding the NUL-terminated text already there |
| `Panel` | `rec` | [`blit.widgets.panel.Panel`](widgets/panel.md#panel) | an open panel, handed back to end_panel |
| `begin_panel` | `fun` | [`blit.widgets.panel.begin_panel`](widgets/panel.md#begin_panel) | open a panel and a padded column inside it, closed with end_panel |
| `end_panel` | `fun` | [`blit.widgets.panel.end_panel`](widgets/panel.md#end_panel) | close a panel, keeping its content height for next frame |
| `Scroll` | `rec` | [`blit.widgets.scroll.Scroll`](widgets/scroll.md#scroll) | an open scroll area, handed back to end_scroll |
| `begin_scroll` | `fun` | [`blit.widgets.scroll.begin_scroll`](widgets/scroll.md#begin_scroll) | scroll the content until end_scroll inside a viewport h logical pixels tall, or the rest of the frame for fill |
| `end_scroll` | `fun` | [`blit.widgets.scroll.end_scroll`](widgets/scroll.md#end_scroll) | close a scroll area, taking the wheel and drawing its bar when the content overflows |
| `Section` | `rec` | [`blit.widgets.section.Section`](widgets/section.md#section) | a section as begin_section left it, handed to end_section |
| `begin_section` | `fun` | [`blit.widgets.section.begin_section`](widgets/section.md#begin_section) | a header that toggles open |
| `end_section` | `fun` | [`blit.widgets.section.end_section`](widgets/section.md#end_section) | close a section, taking the height its content used |
| `list` | `fun` | [`blit.widgets.list.list`](widgets/list.md#list) | n labels in a viewport h tall with one selected, changed when the selection moves |
| `rows` | `module` | [`blit.widgets.rows`](widgets/rows.md) | rows: the kind lists, trees and tables are built on |
| `tree` | `module` | [`blit.widgets.tree`](widgets/tree.md) | a tree over a caller's data, read lazily through a source, on rows |
| `table` | `module` | [`blit.widgets.table`](widgets/table.md) | a table: a header of resizable, sortable columns over rows of cells |
| `dnd` | `module` | [`blit.widgets.dnd`](widgets/dnd.md) | drag and drop: one typed payload in flight per ui |
| `tabs` | `module` | [`blit.widgets.tabs`](widgets/tabs.md) | a tab bar choosing one of the tabs declared between begin and end |
| `dock` | `module` | [`blit.widgets.dock`](widgets/dock.md) | docking: windows dock into a dock space, split it, stack as tabs and float out again, with the layout kept in the state store |
| `number` | `fun` | [`blit.widgets.number.number`](widgets/number.md#number) | a number dragged across or typed, changed when the value moves |
| `textarea` | `fun` | [`blit.widgets.textarea.textarea`](widgets/textarea.md#textarea) | a text area h tall across the frame, changed when its text changes |
| `plot` | `module` | [`blit.widgets.plot`](widgets/plot.md) | plots: axes with marks drawn from series over the caller's own data |
| `color` | `module` | [`blit.widgets.color`](widgets/color.md) | color helpers and widgets: hsv, hex text, a clickable swatch and an inline picker |
| `popup` | `module` | [`blit.widgets.popup`](widgets/popup.md) | a popup: a floating column of widgets anchored under a rect |
| `select` | `fun` | [`blit.widgets.select.select`](widgets/select.md#select) | a dropdown over options, changed when the choice moves |
| `tooltip` | `module` | [`blit.widgets.tooltip`](widgets/tooltip.md) | tooltips: text or custom content near the pointer once it rests on a widget |
| `menu` | `module` | [`blit.widgets.menu`](widgets/menu.md) | menus: a menu bar, the menus it opens, submenus and context menus |
| `modal` | `module` | [`blit.widgets.modal`](widgets/modal.md) | modal dialogs: a centred dialog over a scrim that blocks everything beneath |
| `toast` | `module` | [`blit.widgets.toast`](widgets/toast.md) | toasts: short notices stacked at the bottom right that fade out on their own |
| `window` | `module` | [`blit.widgets.window`](widgets/window.md) | windows: floating, moved by the title bar, resized from any edge, raised by a press, collapsed to the title bar, or docked into a dock space |
| `persist` | `module` | [`blit.widgets.persist`](widgets/persist.md) | saving and loading kept state as bytes: window places and dock layouts |


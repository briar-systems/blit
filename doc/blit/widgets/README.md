[blit](../README.md) / **widgets**

# blit.widgets

the widgets, one module each, built on blit.core alone

the basic controls and containers are forwarded here by name, so
`use w: blit.widgets;` reaches w.button, w.check, w.begin_panel and the
rest. the larger components are modules of their own, imported as
`use table: blit.widgets.table;`.

The directory's root module is [`blit.widgets`](../widgets.md).

| Module | |
| :--- | :--- |
| [`button`](button.md) | a push button with a centred label |
| [`canvas`](canvas.md) | a rect of the flow with its input, for drawing a widget of your own |
| [`check`](check.md) | a check box that flips a bool |
| [`color`](color.md) | color helpers and widgets: hsv, hex text, a clickable swatch and an inline picker |
| [`dnd`](dnd.md) | drag and drop: one typed payload in flight per ui |
| [`dock`](dock.md) | docking: windows dock into a dock space, split it, stack as tabs and float out again, with the layout kept in the state store |
| [`field`](field.md) | a single-line text field editing a caller-owned buffer |
| [`image`](image.md) | a host texture shown in a rect of the flow |
| [`label`](label.md) | text in the flow: one line, or a paragraph wrapped to the width |
| [`list`](list.md) | a list of labels choosing one, on rows |
| [`menu`](menu.md) | menus: a menu bar, the menus it opens, submenus and context menus |
| [`modal`](modal.md) | modal dialogs: a centred dialog over a scrim that blocks everything beneath |
| [`number`](number.md) | a number dragged across or typed, its label on the right |
| [`paint`](paint.md) | the looks widgets share: control faces, surfaces and small marks |
| [`panel`](panel.md) | a padded surface holding a column of widgets |
| [`persist`](persist.md) | saving and loading kept state as bytes: window places and dock layouts |
| [`plot`](plot.md) | plots: axes with marks drawn from series over the caller's own data |
| [`popup`](popup.md) | a popup: a floating column of widgets anchored under a rect |
| [`probe`](probe.md) | test helpers: a ui over a fixed window driven frame by frame |
| [`progress`](progress.md) | a bar filled to a fraction, with an optional label over it |
| [`radio`](radio.md) | a radio button that sets a shared choice to its own value |
| [`rows`](rows.md) | rows: the kind lists, trees and tables are built on |
| [`scroll`](scroll.md) | a viewport scrolling a column of content taller than it |
| [`section`](section.md) | a collapsible section: a header row that opens and closes the content under it |
| [`segmented`](segmented.md) | a row of joined buttons choosing one of n options |
| [`select`](select.md) | a dropdown choosing one of n options, its label on the right |
| [`separator`](separator.md) | a thin rule between items, across a column or up a row |
| [`slider`](slider.md) | a horizontal slider over a range, its value inside the track and its label on the right |
| [`table`](table.md) | a table: a header of resizable, sortable columns over rows of cells |
| [`tabs`](tabs.md) | a tab bar choosing one of the tabs declared between begin and end |
| [`textarea`](textarea.md) | a multi-line text area editing a caller-owned buffer, wrapped to its width |
| [`toast`](toast.md) | toasts: short notices stacked at the bottom right that fade out on their own |
| [`toggle`](toggle.md) | an on/off switch sized to its label, the label on the right |
| [`tooltip`](tooltip.md) | tooltips: text or custom content near the pointer once it rests on a widget |
| [`tree`](tree.md) | a tree over a caller's data, read lazily through a source, on rows |
| [`window`](window.md) | windows: floating, moved by the title bar, resized from any edge, raised by a press, collapsed to the title bar, or docked into a dock space |


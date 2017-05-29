* [rowSubtotalDisplay](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#rowsubtotaldisplay)
* [colSubtotalDisplay](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#colsubtotaldisplay)
* [collapseRowsAt](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#collapserowsat)
* [collapseColsAt](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#collapsecolsat)
* [arrowCollapsed](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#arrowcollapsed)
* [arrowExpanded](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#arrowexpanded)
* [table.eventHandlers](https://github.com/nagarajanchinnasamy/pivottable-subtotal-renderer/wiki/Subtotal.js-Renderer-Options#tableeventhandlers)


### rowSubtotalDisplay

Is a dictionary of options that can be used to control the way row-subtotals are displayed. It supports following options:

    "disableExpandCollapse" - Disables expand collapse operations.
    "disableSubtotal" - Disables displaying of subtotals. This also disables expand collapse operations.
    "hideOnExpand" - Enables hiding of subtotals when expanded.

### colSubtotalDisplay

Is a dictionary of options that can be used to control the way column-subtotals are displayed. It supports following options:

    "disableExpandCollapse" - Disables expand collapse operations.
    "disableSubtotal" - Disables displaying of subtotals. This also disables expand collapse operations.
    "hideOnExpand" - Enables hiding of subtotals when expanded.

### collapseRowsAt

This option can be set to a `numeric` value as index of one of the elements of `rows` array. If this option is set, rows are collapsed at the given row attribute whenever the pivot table is (re)rendered.  The default behavior is to render all rows expanded initially (ie., no collapse).

### collapseColsAt

This option can be set to a `numeric` value as index of one of the elements of `cols` array. If this option is set, columns are collapsed at the given column attribute whenever the pivot table is (re)rendered. The default behavior is to render all columns expanded initially (ie., no collapse).

### arrowCollapsed

This options can be used to customize the default collapsed arrow ("\u25B6") displayed with subtotal row/column labels and pivot axis labels.

### arrowExpanded

This options can be used to customize the default expanded arrow ("\u25B6") displayed with subtotal row/column labels and pivot axis labels.

### table.eventHandlers

This option is set to a dictionary of events and their callback functions. On the occurrence of an event given in this option, the corresponding callback function is invoked by passing the table cell element, value of the element, filtering criteria to fetch matching records from data and `SubtotalPivotData` instance. See [this example](http://nagarajanchinnasamy.com/subtotal/examples/260_event_handlers.html).

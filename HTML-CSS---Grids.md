## Grid Container Properties

### display: grid | inline-grid
Defines the container element enabling grid content for all direct children.


### grid-template-columns: column-size ... | column-name column-size ... | etc
### grid-template-rows: row-size ... | row-name row-size ... | etc
These two properties are how you layout your grid. Each space separated value is a additional column or row. These can be hard values like pixels or reactive values like percentages. You can also give each row/column an arbitrary name of your choosing inside [square brackets]. If you have numerous rows/columns of the same value you can use repeat(# of times, size) notation.


### grid-template-area:
###    "header header header header"
###    "main main . sidebar"
###    "footer footer footer footer"
Using names assigned to items with the property grid-area, you can textually draw out your grid in css. Repeat the same grid-area name to stretch the div into all sections you designate on the grid. A '.' will leave an empty grid cell. Use in conjunction with grid-template-columns/rows.


### grid-template:
Shorthand for grid-template-columns/rows/area.


### column-gap: line-size  
### row-gap: line-size
Defines the width of the invisible lines separating each grid cell.


### gap: row-gap column-gap
Shorthand for row/column-gap.


### justify-items: start | end | center | stretch
Applies an alignment to all grid items within the container, aligning them along the row axis.


### align-items: start | end | center | stretch
Like justify-items but along the column axis.

### place-items: align-items justify-items
Shorthand for align/justify-items.

### justify-content: start | end | center | stretch | space-around | space-between | space-evenly
When the container is larger than the grid content contained inside of it, justify-content aligns the entire grid along the row axis of the grid container.

### align-content: start | end | center | stretch | space-around | space-between | space-evenly
Like justify-content but along the column axis.

### place-content: align-content justify-content
Shorthand for align/justify-content.

### grid-auto-columns: column-size ...
### grid-auto-rows: row-size ...
Specifies the size of any auto-generated grid cells.

### grid-auto-flow: row | column | row dense | column dense
Automatically places grid items that weren't specifically placed.

### grid: 
Shorthand for setting grid-template-rows, grid-template-columns, grid-template-areas, grid-auto-rows, grid-auto-columns, and grid-auto-flow.

## Grid Items

### grid-column-start: number | name | span number | span name | auto
### grid-column-end: number | name | span number | span name | auto
### grid-row-start: number | name | span number | span name | auto
### grid-row-end: number | name | span number | span name | auto

Specifies the placement of the grid item within the grid. Either by row/column number (individual or span across multiple rows/columns) or name spanning across all rows/columns in the template with that name.

### grid-column:
### grid-row: 
Shorthand for grid-column/row-start/end.

### grid-area: name | row-start / column-start / row-end / column-end
Gives a grid item a name to be referenced in grid-template-areas. Also used as even shorter shorthand combining grid-column & grid-row.

### justify-self: start | end | center | stretch
Aligns an individual grid item along the row axis, overriding the justify-items property of the container.

### align-self: start | end | center | stretch
Like justify-self, aligns a grid item along the column axis, overriding the align-items property of the container.

### place-self: align-self / justify-self
Shorthand for align/justify-self.
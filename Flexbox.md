## Flex Container Properties
### display: flex
Defines the container element enabling flex content for all direct children

###  flex-direction: row | row-reverse | column | column-reverse
Defines the direction flex items are placed inside the flex container

### flex-wrap: nowrap | wrap | wrap-reverse
Allow or disallow (default) flex items to wrap to next line

### flex-flow: "flex-direction" "flex-wrap"
Shorthand combining flex-direction & flex-flow

### justify-content: flex-start | flex-end | center | space-between | space-around | space-evenly | start | end | left | right + safe | unsafe
Used to define the alignment along the primary axis. safe prevents items from being rendered off-screen.

### align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;
Same as justify content but on the cross axis.

### align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;
Similar to justify-content this aligns multiple lines of items. As such, will not have an effect when there is only one line of flex items.

## Flex Item Properties
### order: "integer value"
Use this to change the order items appear in outside of how they are laid out in HTML

### flex-grow: "value integer"
This allows a flex item to grow based on the amount of available space. Given all elements having a value of '1', each item will grow evenly. If one item has a flex-grow value of 2, it will grow twice the size of the elements with a value of 1.

### flex-shrink: "value integer"
Inverse to the flex-grow property this will shrink a flex item in the same manner.

### flex-basis: "length" | auto
sets the width of a flex item prior to other flex properties distributing the remaining space in a row. When set to auto, the extra space is distributed based on its flex-grow value.

### flex: none | ("flex-grow" / "flex-shrink")  "flex-basis"
Shorthand for flex-grow, flex-shrink, and flex-basis. Default is 0 1 auto.

### align-self: auto | flex-start | flex-end | center | baseline | stretch
Overrides align-items for the flex item this property is added to.
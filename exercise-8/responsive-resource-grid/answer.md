# CSS Grid and media queries: my answers

## 1. Which element is the grid container on this page?
resource-grid is the grid container on this page.

## 2. Which elements are the grid items?
resource-card highlight-resource and resource-card are the grid items.

## 3. What does `1fr` mean in this grid?
1fr means each card in the grid will share the available space equally

## 4. Why does the highlighted card need a reset in the phone media query?
It needs a reset so that the highlighted card would use one column.

## 5. Why must you test the same page at more than one width of the browser window?
To make sure that the this page works well on different devices.

## 6. Which change did you make? What changed in the browser, and which CSS property or media query caused it?
I changed the wide layout from three columns to two columns. .resource-grid grid-template-columns: repeat(2, 1fr);
caused it.
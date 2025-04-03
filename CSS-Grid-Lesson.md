# CSS Grid Lesson

## Introduction to CSS Grid
CSS Grid is a powerful layout system that allows developers to create complex, responsive web designs with ease. Unlike Flexbox, which is one-dimensional (row or column), Grid is two-dimensional, meaning it handles both rows and columns simultaneously.

## Enabling CSS Grid
To use CSS Grid, apply `display: grid;` to a container:
```css
.container {
  display: grid;
}
```
This makes all direct children of `.container` grid items.

## Defining Columns and Rows
Use `grid-template-columns` and `grid-template-rows` to define the structure.

```css
.container {
  display: grid;
  grid-template-columns: 100px 100px 100px;
  grid-template-rows: 50px 50px;
}
```
This creates a 3-column, 2-row grid.

### Using `fr` Units
The `fr` unit represents a fraction of available space:
```css
.container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
}
```
This creates three columns where the middle column is twice as wide as the others.

## Grid Gaps
Use `gap`, `row-gap`, and `column-gap` to add spacing between grid items:
```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
```

## Placing Items
You can place items within specific grid cells using `grid-column` and `grid-row`:
```css
.item {
  grid-column: 1 / 3; /* Spans from column 1 to 3 */
  grid-row: 2 / 3;   /* Spans row 2 to 3 */
}
```

## `grid-template-areas`
Define named areas for easier layout control:
```css
.container {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
  grid-template-columns: 1fr 3fr;
  grid-template-rows: auto;
}
.item1 { grid-area: header; }
.item2 { grid-area: sidebar; }
.item3 { grid-area: content; }
.item4 { grid-area: footer; }
```

## Aligning Items
Use `justify-items`, `align-items`, `justify-content`, and `align-content` for alignment control:
```css
.container {
  justify-items: center;
  align-items: center;
}
```

## Example Layout
```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
</div>
```
```css
.container {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 100px);
  gap: 10px;
}
.item {
  background: steelblue;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
}
```


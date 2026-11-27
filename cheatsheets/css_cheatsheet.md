
# CSS Cheat Sheet

## 1. Basic Syntax

```css
selector {
    property: value;
}
```

```css
/* Comment */

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
}
```

## 2. Selectors

```css
*                 /* All elements */
p                 /* Element */
.class            /* Class */
#id               /* ID */
div p             /* Descendant */
div > p           /* Direct child */
div, p            /* Multiple selectors */
:hover            /* Hover */
:focus            /* Focus */
:first-child      /* First child */
:nth-child(2)     /* Second child */
```

## 3. Units

```css
px      /* Pixels */
%       /* Relative to containing block */
em      /* Relative font size */
rem     /* Root font size */
vw      /* 1% viewport width */
vh      /* 1% viewport height */
vmin    /* 1% smaller viewport dimension */
vmax    /* 1% larger viewport dimension */
fr      /* Fraction of available grid space */
```

```css
.box {
    width: 50%;       /* Parent */
    height: 50vh;     /* Viewport */
    font-size: 2rem;  /* Root font size */
    padding: 2em;     /* Font size */
}
```

## 4. Display

```css
display: block;
display: inline;
display: inline-block;
display: flex;
display: grid;
display: none;
```

## 5. Flexbox

```css
.container {
    display: flex;

    flex-direction: row;
    justify-content: center;
    align-items: center;

    flex-wrap: wrap;
    gap: 10px;
}
```

### flex-direction

```css
row             /* Horizontal */
row-reverse     /* Horizontal reverse */
column          /* Vertical */
column-reverse  /* Vertical reverse */
```

### justify-content (Main Axis)

```css
flex-start
flex-end
center
space-between
space-around
space-evenly
```

### align-items (Cross Axis)

```css
stretch
flex-start
flex-end
center
baseline
```

### Individual Items

```css
.item {
    flex: 1;
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
    align-self: center;
    order: 1;
}
```

### Common Patterns

```css
/* Center everything */
.container {
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Push items apart */
.container {
    display: flex;
    justify-content: space-between;
}

/* Vertical layout */
.container {
    display: flex;
    flex-direction: column;
    gap: 10px;
}
```

**Remember:** `justify-content` = main axis. `align-items` = cross axis. Changing `flex-direction` changes the axes.

## 6. CSS Grid

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: 100px 200px;
    gap: 10px;
}
```

### Useful Grid Values

```css
/* Three equal columns */
grid-template-columns: repeat(3, 1fr);

/* Two columns */
grid-template-columns: 200px 1fr;

/* Responsive columns */
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));

/* Spacing */
gap: 20px;
row-gap: 10px;
column-gap: 20px;
```

### Positioning Grid Items

```css
.item {
    grid-column: 1 / 3;
    grid-row: 1 / 3;
}
```

```css
grid-column: span 2;  /* Occupy 2 columns */
grid-row: span 2;     /* Occupy 2 rows */
```

### Grid Alignment

```css
justify-items: center;
align-items: center;
place-items: center;

justify-content: center;
align-content: center;
```

**Remember:** Grid lines define the boundaries. `grid-column: 1 / 3` means start at line 1 and end at line 3.

## 7. Positioning

```css
position: static;    /* Default */
position: relative;  /* Relative to normal position */
position: absolute;  /* Relative to positioned ancestor */
position: fixed;     /* Relative to viewport */
position: sticky;    /* Sticks while scrolling */
```

### Positioning Properties

```css
top: 0;
bottom: 0;
left: 0;
right: 0;
z-index: 10;
```

### Common Patterns

```css
/* Absolute child inside parent */
.parent {
    position: relative;
}

.child {
    position: absolute;
    top: 0;
    right: 0;
}

/* Fixed bottom-right button */
.button {
    position: fixed;
    bottom: 20px;
    right: 20px;
}

/* Sticky header */
header {
    position: sticky;
    top: 0;
}
```

## 8. Box Model

```css
.box {
    width: 200px;
    height: 100px;

    margin: 10px;
    padding: 20px;
    border: 2px solid black;

    box-sizing: border-box;
}
```

```css
margin: 10px;           /* All sides */
margin: 10px 20px;      /* Vertical | Horizontal */
margin: 10px 20px 30px; /* Top | Horizontal | Bottom */

padding: 10px 20px;
```

## 9. Width, Height & Overflow

```css
width: 100%;
height: 100vh;

min-width: 200px;
max-width: 1200px;

min-height: 100px;
max-height: 500px;

overflow: hidden;
overflow: auto;
overflow: scroll;
overflow-x: auto;
overflow-y: hidden;
```

## 10. Common Styling

```css
/* Text */
color: white;
font-size: 16px;
font-weight: bold;
font-family: Arial, sans-serif;
text-align: center;
line-height: 1.5;

/* Background */
background-color: black;
background-image: url("image.jpg");
background-size: cover;
background-position: center;

/* Border */
border: 1px solid black;
border-radius: 10px;

/* Other */
opacity: 0.5;
cursor: pointer;
box-shadow: 2px 2px 5px gray;
```

## 11. Pseudo-classes & Transitions

```css
button:hover {
    background: blue;
}

input:focus {
    outline: 2px solid blue;
}

.box::before {
    content: "Hello";
}

.box::after {
    content: "World";
}

.box {
    transition: all 0.3s ease;
    transform: translate(10px, 10px);
}
```

## 12. Media Queries

```css
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
}

@media (min-width: 1024px) {
    .container {
        width: 80%;
    }
}
```

## References
1. [Learn CSS Box Model In 8 Minutes - Web Dev Simplified](https://www.youtube.com/watch?v=rIO5326FgPE)
2. [Learn CSS Flexbox in 20 Minutes (Course) - Coding2Go](https://www.youtube.com/watch?v=wsTv9y931o8)
3. [CSS Grid Course - The Only Grid Tutorial You'll Ever Need! - Coding2Go](https://www.youtube.com/watch?v=JYfiaSKeYhE)

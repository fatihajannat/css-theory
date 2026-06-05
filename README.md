# CSS Theory Assignment

## Q1. What is CSS and how do you add it to an HTML page?

CSS stands for Cascading Style Sheets. It is used to style and design web pages. HTML creates the structure of a webpage, while CSS controls colors, spacing, fonts, layouts, animations, and responsiveness. Without CSS, websites would only display plain text and images without proper design.

CSS makes websites visually attractive and user-friendly. It also helps developers separate design from content, which improves maintenance and readability of code.

There are three main ways to add CSS to an HTML page.

### 1. Inline CSS

Inline CSS is written directly inside an HTML tag using the `style` attribute.

```html
<h1 style="color: crimson;">Welcome</h1>
```

**Advantages**

* Quick for testing
* Useful for styling a single element

**Disadvantages**

* Difficult to maintain
* Not reusable
* Makes HTML cluttered

### 2. Internal CSS

Internal CSS is written inside the `<style>` tag in the `<head>` section.

```html
<head>
  <style>
    h1 {
      color: navy;
    }
  </style>
</head>
```

**Advantages**

* Good for small projects
* Keeps styles inside one file

**Disadvantages**

* Cannot reuse across multiple pages

### 3. External CSS

External CSS is stored in a separate `.css` file and connected using the `<link>` tag.

```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```

```css
body {
  background-color: #f2f2f2;
}
```

**Advantages**

* Reusable across multiple pages
* Cleaner HTML
* Easier maintenance
* Better performance due to browser caching

External CSS is the preferred method in professional web development.

### Complete Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>CSS Example</title>

  <style>
    h2 {
      color: blue;
    }
  </style>

  <link rel="stylesheet" href="style.css">
</head>

<body>
  <h1 style="color:red;">Inline CSS Example</h1>
  <h2>Internal CSS Example</h2>
  <p class="text">External CSS Example</p>
</body>
</html>
```

```css
.text {
  color: green;
  font-size: 20px;
}
```

## Q2. Explain CSS Selectors with examples.

CSS selectors are used to target HTML elements so styles can be applied to them. Selectors help developers apply different styles to different elements efficiently.

### 1. Element Selector

Targets HTML tags directly.

```css
p {
  color: blue;
}
```

This styles all paragraph elements.

### 2. Class Selector

Targets elements with a specific class using a dot (`.`).

```css
.title {
  font-size: 30px;
}
```

```html
<h1 class="title">Heading</h1>
```

**Important Point**

A class can be used on multiple elements.

### 3. ID Selector

Targets a unique element using `#`.

```css
#header {
  background-color: black;
}
```

```html
<div id="header"></div>
```

**Important Point**

An ID should only be used once on a page.

### 4. Universal Selector

Targets all elements.

```css
* {
  margin: 0;
  padding: 0;
}
```

### 5. Group Selector

Applies the same styles to multiple elements.

```css
h1, h2, p {
  font-family: Arial;
}
```

### 6. Descendant Selector

Targets elements inside another element.

```css
div p {
  color: green;
}
```

### 7. Child Selector

Targets direct child elements only.

```css
div > p {
  color: red;
}
```

### CSS Specificity

Specificity determines which style rule is applied when multiple selectors target the same element.

**Priority Order**

1. Inline CSS
2. ID Selectors
3. Class Selectors
4. Element Selectors

```css
p {
  color: blue;
}

.text {
  color: green;
}

#para {
  color: red;
}
```

```html
<p id="para" class="text">Hello</p>
```

The final color becomes red because ID selectors have higher priority.

## Q3. What is the CSS Box Model? Explain each layer.

Every HTML element in CSS is treated like a rectangular box. The CSS Box Model explains how the total size and spacing of elements are calculated.

The box model contains four layers:

### 1. Content

The content area contains text, images, or other data inside the element.

```css
width: 300px;
height: 150px;
```

### 2. Padding

Padding creates space between the content and border.

```css
padding: 20px;
```

Padding increases internal spacing.

### 3. Border

The border surrounds the content and padding.

```css
border: 3px solid black;
```

### 4. Margin

Margin creates space outside the border.

```css
margin: 25px;
```

Margins separate elements from each other.

### content-box vs border-box

#### content-box

Default CSS behavior.

```css
box-sizing: content-box;
```

Width does not include padding or border.

#### border-box

```css
box-sizing: border-box;
```

Width includes content, padding, and border.

Most developers prefer `border-box` because it makes layouts easier to manage.

### Complete Example

```html
<div class="box">
  CSS Box Model Example
</div>
```

```css
.box {
  width: 300px;
  padding: 20px;
  border: 5px solid black;
  margin: 30px;
  box-sizing: border-box;
}
```

## Q4. Explain CSS Colors. What are the different ways to define a color?

CSS colors are used to style text, backgrounds, borders, and other visual parts of a webpage.

There are different methods to define colors in CSS.

### 1. Named Colors

```css
color: red;
```

Simple and easy to use.

### 2. HEX Colors

```css
color: #ff0000;
```

Most commonly used format in web development.

### 3. RGB Colors

```css
color: rgb(255, 0, 0);
```

RGB stands for:

* Red
* Green
* Blue

### 4. RGBA Colors

```css
background: rgba(0, 0, 0, 0.5);
```

The last value controls transparency.

### 5. HSL Colors

```css
color: hsl(0, 100%, 50%);
```

HSL means:

* Hue
* Saturation
* Lightness

### 6. HSLA Colors

```css
background: hsla(240, 100%, 50%, 0.5);
```

Adds transparency to HSL colors.

### Opacity vs RGBA

#### opacity

```css
opacity: 0.5;
```

Affects the entire element and its children.

#### rgba()

Only affects the background color transparency.

### Complete Example

```html
<div class="card">
  CSS Colors Example
</div>
```

```css
.card {
  color: white;
  background-color: #3498db;
  border: 2px solid rgb(255,0,0);
  padding: 20px;
}

.transparent {
  background-color: rgba(0,0,0,0.5);
}
```

## Q5. What are CSS Units? Explain px, %, rem, em, vh, and vw.

CSS units are used to define sizes, spacing, widths, heights, and typography.

Units are divided into:

* Absolute units
* Relative units

### 1. px (Pixels)

A fixed-size unit.

```css
font-size: 16px;
```

Uses:

* Borders
* Precise element sizes

### 2. % (Percentage)

Relative to the parent element.

```css
width: 80%;
```

Useful for responsive layouts.

### 3. em

Relative to the parent font size.

```css
font-size: 2em;
```

If parent size is 16px:

* 2em = 32px

### 4. rem

Relative to the root (`html`) font size.

```css
font-size: 2rem;
```

Preferred for scalable typography.

### 5. vh (Viewport Height)

```css
height: 100vh;
```

Useful for fullscreen sections.

### 6. vw (Viewport Width)

```css
width: 100vw;
```

Useful for responsive layouts.

### Why rem is Preferred

* Better accessibility
* Easier scaling
* Consistent sizing across pages

### Complete Example

```html
<section class="hero">
  <h1>Welcome</h1>
</section>
```

```css
html {
  font-size: 16px;
}

.hero {
  height: 100vh;
  width: 100vw;
  padding: 2rem;
}

h1 {
  font-size: 2rem;
}

.container {
  width: 80%;
}
```

## Q6. What is CSS Specificity and how does the Cascade work?

CSS specificity determines which style is applied when multiple rules target the same element.

The cascade means styles are applied based on:

### 1. Importance

### 2. Specificity

### 3. Source Order

### Specificity Order

1. Inline Styles
2. IDs
3. Classes and Pseudo-classes
4. Elements

### Example

```css
p {
  color: blue;
}

.text {
  color: green;
}

#paragraph {
  color: red;
}
```

```html
<p id="paragraph" class="text">
  Hello CSS
</p>
```

The final color becomes red because ID selectors have higher specificity.

### !important

```css
color: blue !important;
```

Overrides normal specificity rules.

Why avoid it?

* Difficult to maintain
* Makes debugging harder

### Inheritance

Some CSS properties pass from parent to child automatically.

Examples:

* color
* font-family
* line-height

### Source Order

If specificity is equal, the last rule is applied.

```css
p {
  color: blue;
}

p {
  color: green;
}
```

Final color becomes green.

## Q7. Explain CSS Flexbox. How does it differ from block layout?

Flexbox is a one-dimensional CSS layout system used to align items in rows or columns.

Traditional block layout stacks elements vertically, while Flexbox provides better alignment and spacing control.

To enable Flexbox:

```css
.container {
  display: flex;
}
```

### Important Flexbox Properties

### 1. justify-content

Controls horizontal alignment.

```css
justify-content: center;
```

Common values:

* flex-start
* center
* space-between
* space-around

### 2. align-items

Controls vertical alignment.

```css
align-items: center;
```

### 3. flex-direction

Defines row or column layout.

```css
flex-direction: row;
```

### 4. flex-wrap

Allows items to move onto a new line.

```css
flex-wrap: wrap;
```

### 5. gap

Adds spacing between items.

```css
gap: 20px;
```

### Real-World Uses

* Navigation bars
* Card layouts
* Responsive designs
* Centering elements

### Complete Example

```html
<nav class="navbar">

  <div class="logo">Logo</div>

  <div class="links">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
  </div>

</nav>
```

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  background: black;
}

.links {
  display: flex;
  gap: 15px;
}

.links a {
  color: white;
  text-decoration: none;
}
```

## Q8. What are CSS Pseudo-classes and Pseudo-elements?

Pseudo-classes and pseudo-elements allow developers to style elements in special conditions or specific parts of elements.

### Pseudo-classes

Pseudo-classes target an element based on its state.

**Syntax**

```css
selector:pseudo-class
```

**Examples**

* `:hover`
* `:focus`
* `:first-child`
* `:nth-child()`

### Example

```css
button:hover {
  background-color: blue;
  color: white;
}

input:focus {
  border-color: green;
}
```

### Pseudo-elements

Pseudo-elements target specific parts of an element.

**Syntax**

```css
selector::pseudo-element
```

**Examples**

* `::before`
* `::after`
* `::placeholder`
* `::first-letter`

### content Property

`::before` and `::after` require the `content` property.

```css
.card::before {
  content: "★ ";
}
```

### Complete Example

```html
<p class="text">
  Hello World
</p>

<input type="text" placeholder="Enter Name">

<button>Hover Me</button>
```

```css
button:hover {
  background-color: blue;
  color: white;
}

input::placeholder {
  color: gray;
}

.text::first-letter {
  font-size: 40px;
  color: red;
}

.text::before {
  content: "★ ";
  color: orange;
}
```

## Q9. Explain CSS Transitions and Animations.

CSS transitions and animations are used to create smooth visual effects without JavaScript.

### CSS Transitions

Transitions animate changes between property values.

A transition requires:

* Property
* Duration
* Trigger

### Transition Syntax

```css
transition: property duration timing-function delay;
```

### Example

```css
transition: transform 0.3s ease 0s;
```

### Timing Functions

* ease
* linear
* ease-in
* ease-out
* ease-in-out

### Multiple Transitions

Multiple transitions can be applied to one element.

```css
transition: transform 0.3s ease,
            box-shadow 0.3s ease;
```

### CSS Animations

Animations use `@keyframes` to create movement.

### Animation Syntax

```css
animation: name duration timing-function delay iteration-count;
```

### animation-iteration-count

```css
animation-iteration-count: infinite;
```

Repeats animation forever.

### animation-fill-mode: forwards

Keeps the final animation state after completion.

### Why transform and opacity are Faster

Animating `transform` and `opacity` is faster because they use GPU acceleration and do not trigger layout recalculations.

Animating properties like `width` or `margin` causes reflow and reduces performance.

### Complete Example

```html
<div class="card">
  Hover Me
</div>
```

```css
.card {

  width: 200px;
  padding: 20px;
  background: lightblue;

  transition: transform 0.3s ease,
              box-shadow 0.3s ease;

  animation: fadeIn 1s ease forwards;
}

.card:hover {

  transform: translateY(-10px);

  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
}

@keyframes fadeIn {

  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

## Q10. What is Responsive Web Design? Explain Media Queries, CSS Variables, and Mobile-First approach.

Responsive Web Design (RWD) ensures websites look good and function properly on all screen sizes such as mobile phones, tablets, laptops, and desktops.

Responsive design improves user experience and accessibility.

### Media Queries

Media queries apply CSS styles based on screen conditions.

### Syntax

```css
@media (min-width: 768px) {

  body {
    font-size: 18px;
  }
}
```

### Common Breakpoints

| Device  | Width   |
| ------- | ------- |
| Mobile  | 0–767px |
| Tablet  | 768px   |
| Desktop | 1024px+ |

### Mobile-First Approach

In mobile-first design, styles for small screens are written first. Larger screens are enhanced using `min-width`.

### Why Mobile-First?

* Better performance
* Cleaner CSS
* Industry-standard method
* Improved mobile experience

### CSS Variables

CSS variables store reusable values.

Defined inside `:root`.

```css
:root {
  --primary-color: #3498db;
}
```

Used with `var()`.

```css
color: var(--primary-color);
```

### Fallback Values

```css
color: var(--main-color, blue);
```

If the variable does not exist, blue is used.

### Dark Theme Example

```css
[data-theme="dark"] {
  --bg: #111;
  --text: white;
}
```

### JavaScript and CSS Variables

JavaScript can read and change CSS variables dynamically.

```javascript
document.documentElement.style
.setProperty('--primary-color', 'red');
```

### Complete Example

```html
<div class="container">
  Responsive Design Example
</div>
```

```css
:root {

  --bg: white;
  --text: black;
  --spacing: 20px;
}

[data-theme="dark"] {

  --bg: #111;
  --text: white;
}

body {

  background: var(--bg);
  color: var(--text);
  padding: var(--spacing);
}

.container {
  width: 100%;
}

/* Tablet */
@media (min-width: 768px) {

  .container {
    width: 80%;
  }
}

/* Desktop */
@media (min-width: 1024px) {

  .container {
    width: 60%;
  }
}
```

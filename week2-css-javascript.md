# Week 2 — CSS Styling & JavaScript Basics

> Each topic stands alone. Read in any order. The tasks build on your Week 1 HTML page, but you can do them independently too.

---

## Topic 1 — How CSS Works

CSS (Cascading Style Sheets) tells the browser how HTML should *look*.

You link it to your HTML file inside `<head>`:

```html
<link rel="stylesheet" href="style.css" />
```

Then in `style.css`:

```css
p {
  color: navy;
  font-size: 18px;
}
```

Structure of a CSS rule:
```
selector { property: value; }
```

Three ways to select elements:
```css
h1         { }   /* tag name — targets ALL h1s */
.card      { }   /* class — targets anything with class="card" */
#hero      { }   /* id — targets the ONE element with id="hero" */
```

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps/Getting_started  
🎮 Practice: https://www.w3schools.com/css/css_intro.asp

**Task:** Create `style.css` and link it to your page. Change the font, background color, and heading color. Try targeting by tag, class, and id.

---

## Topic 2 — The Box Model

Every HTML element is a rectangular box. Understanding this unlocks all layout work.

```
┌─────────────────────────────┐  ← margin (space outside)
│  ┌───────────────────────┐  │  ← border
│  │  ┌─────────────────┐  │  │  ← padding (space inside)
│  │  │    CONTENT      │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

```css
.card {
  margin: 20px;       /* space outside the border */
  padding: 16px;      /* space inside the border */
  border: 1px solid gray;
  width: 300px;
}
```

One thing to always add to your CSS — it makes sizing predictable:
```css
* {
  box-sizing: border-box;
}
```

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/The_box_model

**Task:** Give your bio section a border, some padding, and a different background color. Open DevTools → click an element → look at the box model diagram in the "Computed" tab.

---

## Topic 3 — Flexbox (The Most Useful Layout Tool)

Flexbox lets you arrange items in a row or column, with control over spacing and alignment.

```css
.container {
  display: flex;
  flex-direction: row;      /* row (default) or column */
  justify-content: center;  /* horizontal alignment */
  align-items: center;      /* vertical alignment */
  gap: 16px;                /* space between items */
}
```

Common `justify-content` values: `flex-start`, `flex-end`, `center`, `space-between`, `space-around`

📖 Read: https://css-tricks.com/snippets/css/a-guide-to-flexbox/  
🎮 Game to learn flexbox visually: https://flexboxfroggy.com/

**Task:** Use flexbox to put your name and a nav menu side-by-side in your `<header>`. Then use `flex-direction: column` to stack items in your `<footer>`.

---

## Topic 4 — CSS Grid

Grid is for two-dimensional layouts (rows AND columns at the same time).

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;  /* 3 equal columns */
  gap: 20px;
}
```

`1fr` means "1 fraction of available space". `repeat(3, 1fr)` is the same as `1fr 1fr 1fr`.

For responsive grids that auto-adjust column count:
```css
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
```

📖 Read: https://css-tricks.com/snippets/css/complete-guide-grid/  
🎮 Game: https://cssgridgarden.com/

**Task:** Create a "projects" or "hobbies" section with 3 cards displayed in a grid layout.

---

## Topic 5 — Typography & Colors

**Colors:**
```css
color: #ff4500;           /* hex */
color: rgb(255, 69, 0);   /* rgb */
color: coral;             /* named color */
```

**Google Fonts** — free, beautiful fonts:
1. Go to https://fonts.google.com, pick a font, click "Get font"
2. Copy the `<link>` tag into your HTML `<head>`
3. Use it: `font-family: 'Your Font', sans-serif;`

**Useful text properties:**
```css
font-size: 18px;
font-weight: 600;        /* 400 = regular, 700 = bold */
line-height: 1.6;        /* spacing between lines — always set this */
letter-spacing: 0.02em;
text-align: center;
```

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/CSS/Styling_text/Fundamentals

**Task:** Pick a Google Font and apply it to your whole page. Set a comfortable `line-height` on your `<body>`. Make headings a different color than body text.

---

## Topic 6 — Responsive Design & Media Queries

Your site must look good on mobile too. Media queries let you apply different CSS at different screen sizes.

```css
/* default styles (mobile first) */
.container {
  flex-direction: column;
}

/* when screen is wider than 768px */
@media (min-width: 768px) {
  .container {
    flex-direction: row;
  }
}
```

Best practice: design for mobile first, then add media queries for larger screens.

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design

**Task:** Open DevTools → click the phone icon (device toolbar) → check how your page looks on iPhone. Add a media query to fix anything that looks broken on small screens.

---

## Topic 7 — JavaScript Basics

JavaScript runs in the browser and makes pages interactive. Link it before `</body>`:

```html
<script src="script.js"></script>
```

**Variables:**
```js
let name = "Arjun";      // can change
const age = 22;          // cannot change
```

**Functions:**
```js
function greet(name) {
  return "Hello, " + name;
}
greet("Arjun");  // "Hello, Arjun"
```

**Conditions:**
```js
if (age > 18) {
  console.log("adult");
} else {
  console.log("minor");
}
```

**Arrays:**
```js
const skills = ["HTML", "CSS", "JS"];
skills.push("Python");
skills[0];  // "HTML"
```

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript  
🎮 Practice: https://javascript.info/first-steps

**Task:** Open the browser console (F12 → Console). Type `2 + 2`. Then write a function in `script.js` that takes your name and logs a greeting. Call `console.log()` to see it.

---

## Topic 8 — DOM Manipulation

The DOM is the browser's live version of your HTML. JavaScript can read and change it.

```js
// Select elements
const heading = document.querySelector("h1");
const btn = document.getElementById("my-button");

// Change content
heading.textContent = "New heading text";

// Change style
heading.style.color = "red";

// Listen for clicks
btn.addEventListener("click", function() {
  alert("You clicked the button!");
});
```

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Manipulating_documents

**Task:** Add a button to your page. When clicked, it should change the page's heading to say "Hello, visitor!" using `querySelector` and `textContent`.

---

## Topic 9 — CSS Transitions & Simple Animations

Make interactions feel smooth:

```css
.button {
  background: navy;
  transition: background 0.3s ease;
}
.button:hover {
  background: royalblue;
}
```

For more complex animations:
```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.card {
  animation: fadeIn 0.5s ease forwards;
}
```

📖 Read: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions

**Task:** Add a `transition` to your nav links so they smoothly change color on hover. Add a fade-in animation to your main heading.

---

## Week 2 Final Project

Take your Week 1 HTML page and make it look like a real personal website:

- [ ] Linked `style.css` and `script.js`
- [ ] Custom Google Font applied
- [ ] Header with flexbox nav
- [ ] Projects/hobbies section in a CSS grid
- [ ] Responsive — works on mobile
- [ ] At least one JS interaction (dark mode toggle, a greeting, anything)
- [ ] Smooth hover transitions on buttons/links

At this point your site should look like something you'd actually show someone.

---

## Glossary

- **CSS** — Cascading Style Sheets. Controls appearance of HTML.
- **Selector** — the part of CSS that targets elements (`h1`, `.class`, `#id`).
- **Box model** — every element is a box with content, padding, border, margin.
- **Flexbox** — 1D layout: arrange items in a row or column.
- **Grid** — 2D layout: rows and columns simultaneously.
- **Media query** — CSS that applies only at certain screen sizes.
- **JavaScript** — programming language that runs in the browser.
- **DOM** — the browser's live tree of HTML elements that JS can manipulate.
- **Event listener** — JS code that waits for something to happen (a click, key press, etc.)

# Week 1 — How the Web Works & HTML Foundations

> Each topic below stands alone. You can read them in any order. Tasks are at the end of each topic.

---

## Topic 1 — How the Internet Works

When you type `google.com` in your browser, here's what happens:

1. Your browser asks a **DNS server** to convert `google.com` → an IP address (like `142.250.x.x`)
2. Your browser sends an **HTTP request** to that IP address
3. Google's **server** receives it and sends back HTML, CSS, JS files
4. Your browser **renders** those files into the page you see

Key terms to know:
- **Client** — your browser (asks for things)
- **Server** — a computer somewhere that responds
- **HTTP** — the language they speak to each other
- **URL** — the address of a resource

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works  
📖 Read: https://www.cloudflare.com/learning/dns/what-is-dns/

**Task:** Open Chrome DevTools (F12) → Network tab → reload any webpage. Watch the requests fly in. Click one and look at the "Headers" section. Can you spot the request method and status code?

---

## Topic 2 — Setting Up Your Tools

You only need two things:

- **VS Code** (code editor) → https://code.visualstudio.com/
- **Google Chrome** (browser + DevTools)

Inside VS Code, install one extension: **Live Server** by Ritwick Dey. It auto-refreshes your browser when you save a file.

📖 VS Code getting started: https://code.visualstudio.com/docs/introvideos/basics

**Task:** Create a folder called `my-website`. Open it in VS Code. Create a file called `index.html`. Type the letter `h` and see what autocomplete suggests.

---

## Topic 3 — HTML Basics

HTML is just text with angle-bracket **tags** that give meaning to content.

```html
<h1>This is a big heading</h1>
<p>This is a paragraph.</p>
<a href="https://google.com">This is a link</a>
<img src="photo.jpg" alt="A photo of me" />
```

Every HTML file has this skeleton:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My Page</title>
  </head>
  <body>
    <!-- your content goes here -->
  </body>
</html>
```

- `<head>` — invisible info about the page (title, settings)
- `<body>` — everything the user actually sees

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started  
🎮 Interactive practice: https://www.w3schools.com/html/html_intro.asp

**Task:** Build a page about yourself. Add: your name as `<h1>`, a short bio as `<p>`, and a link to your favourite website. Open it with Live Server.

---

## Topic 4 — Common HTML Tags

You will use these constantly:

| Tag | What it does |
|---|---|
| `<h1>` to `<h6>` | Headings (h1 = biggest) |
| `<p>` | Paragraph |
| `<a href="...">` | Link |
| `<img src="..." alt="...">` | Image |
| `<ul>` / `<ol>` / `<li>` | Unordered / ordered list |
| `<strong>` | Bold (important) |
| `<em>` | Italic (emphasis) |
| `<br>` | Line break |
| `<hr>` | Horizontal divider line |

📖 Full tag reference: https://developer.mozilla.org/en-US/docs/Web/HTML/Element

**Task:** Add to your page: a list of your hobbies (`<ul>`), your favourite book in `<strong>`, and an image (can be any image URL from the web).

---

## Topic 5 — Semantic HTML (Structure That Means Something)

Bad habit: wrapping everything in `<div>`. Instead, use tags that describe *what* the content is:

```html
<header>   <!-- top of the page, logo, nav -->
<nav>      <!-- navigation links -->
<main>     <!-- the main content -->
<section>  <!-- a chunk of related content -->
<article>  <!-- a self-contained piece (blog post, card) -->
<aside>    <!-- sidebar, related links -->
<footer>   <!-- bottom of the page -->
```

Why it matters: screen readers, search engines, and other developers understand your page better.

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Document_and_website_structure

**Task:** Restructure your page to use `<header>`, `<main>`, and `<footer>`. Put your name/nav in the header, your bio/hobbies in main, and "Made by [your name]" in the footer.

---

## Topic 6 — HTML Forms

Forms are how users send data — login, search, contact forms.

```html
<form>
  <label for="name">Your name</label>
  <input type="text" id="name" placeholder="e.g. Arjun" />

  <label for="email">Email</label>
  <input type="email" id="email" />

  <button type="submit">Send</button>
</form>
```

Common input types: `text`, `email`, `password`, `number`, `checkbox`, `radio`, `file`

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/Forms/Your_first_form

**Task:** Add a simple contact form to your page with fields for name, email, and a message (`<textarea>`). Don't worry about making it actually send anything yet — that comes in Week 3.

---

## Week 1 Final Project

Build a **personal profile page** in pure HTML (no CSS yet — that's Week 2). It should have:

- [ ] Your name, a short bio, a photo (or placeholder)
- [ ] A list of skills or hobbies
- [ ] A link to one thing you like on the internet
- [ ] Proper semantic structure: `<header>`, `<main>`, `<footer>`
- [ ] A contact form at the bottom

It will look plain. That's fine. You're building the skeleton — Week 2 is when it gets a face.

---

## Glossary

- **HTML** — HyperText Markup Language. Describes the structure of a webpage.
- **Tag** — e.g. `<p>`. An instruction to the browser.
- **Element** — a tag + its content: `<p>Hello</p>`
- **Attribute** — extra info on a tag: `<a href="...">` — `href` is the attribute.
- **DOM** — Document Object Model. The browser's internal tree of all your HTML elements. JavaScript uses it to change the page.
- **Semantic HTML** — using tags that describe meaning, not just appearance.

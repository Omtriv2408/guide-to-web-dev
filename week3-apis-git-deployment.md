# Week 3 — Backend, REST APIs, Git & Deployment

> Each topic stands alone. Read in any order. By the end of this week your site will be live on the internet.

---

## Topic 1 — Static vs Dynamic Websites

**Static site** — just HTML, CSS, JS files. The server sends exactly what's stored. No database needed.
- Your personal website = static. ✅

**Dynamic site** — a server generates HTML on the fly, often pulling from a database.
- Twitter, Gmail, Amazon = dynamic.

For your personal site, static is perfect. Tools like **Netlify** and **Vercel** host static sites for free.

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/Pages_sites_servers_and_search_engines

---

## Topic 2 — How Web Hosting Works

When your site is "hosted", your files live on a server with a public IP address. A **domain name** (like `yourname.com`) is just a human-readable label pointing to that IP via DNS.

The journey of a request:
```
You type yourname.com
→ DNS lookup: yourname.com → 104.21.x.x
→ HTTP request sent to that IP
→ Server responds with your index.html
→ Browser renders it
```

**Types of hosting:**
- **Static hosting** (Netlify, Vercel, GitHub Pages) — free, for HTML/CSS/JS sites
- **Shared hosting** (Hostinger, Bluehost) — cheap, for small dynamic sites
- **VPS** (DigitalOcean, Linode) — a virtual server you control — for when you need real backend
- **Cloud** (AWS, GCP, Azure) — enterprise scale

For now: **Netlify** or **Vercel** is all you need. Free, fast, deploys in 30 seconds.

📖 Read: https://www.cloudflare.com/learning/dns/what-is-dns/

---

## Topic 3 — HTTP Methods & REST APIs

**HTTP** is how browsers and servers talk. Every request has a **method** that says what you want to do:

| Method | Meaning | Example |
|---|---|---|
| `GET` | Read/fetch data | Get a list of posts |
| `POST` | Create new data | Submit a form, create a user |
| `PUT` | Replace existing data | Update your entire profile |
| `PATCH` | Update part of data | Change just your username |
| `DELETE` | Remove data | Delete a post |

**REST API** — a convention for structuring these requests around "resources":
```
GET    /users          → get all users
GET    /users/42       → get user with id 42
POST   /users          → create a new user
PUT    /users/42       → replace user 42
DELETE /users/42       → delete user 42
```

**Responses** always include a **status code**:
- `200` OK — success
- `201` Created — something was made
- `400` Bad Request — you sent something wrong
- `401` Unauthorized — you need to log in
- `404` Not Found — that resource doesn't exist
- `500` Internal Server Error — the server broke

📖 Read: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods  
📖 Read: https://www.restapitutorial.com/

---

## Topic 4 — JSON

APIs send data as **JSON** (JavaScript Object Notation). It looks like a JavaScript object:

```json
{
  "name": "Arjun",
  "age": 22,
  "skills": ["HTML", "CSS", "JavaScript"],
  "address": {
    "city": "Bengaluru",
    "country": "India"
  }
}
```

Rules: keys must be in double quotes. Values can be strings, numbers, booleans, arrays, or nested objects.

In JavaScript, you convert between JSON and objects:
```js
JSON.parse('{"name":"Arjun"}')   // JSON string → JS object
JSON.stringify({ name: "Arjun" }) // JS object → JSON string
```

📖 Read: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON

---

## Topic 5 — Calling APIs with `fetch()`

`fetch()` is the browser's built-in way to make HTTP requests from JavaScript.

```js
// GET request — fetch data from a public API
fetch("https://api.github.com/users/octocat")
  .then(response => response.json())
  .then(data => {
    console.log(data.name);        // "The Octocat"
    console.log(data.public_repos); // number of repos
  })
  .catch(error => console.error("Something went wrong:", error));
```

Or with the cleaner `async/await` syntax:
```js
async function getUser() {
  try {
    const response = await fetch("https://api.github.com/users/octocat");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
```

**Free public APIs to practice with:**
- https://api.github.com/users/YOUR_USERNAME — your GitHub profile
- https://api.adviceslip.com/advice — random advice
- https://dog.ceo/api/breeds/image/random — random dog photo
- https://jsonplaceholder.typicode.com/ — fake posts/users for testing

📖 Read: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

**Task:** Fetch your own GitHub profile from the API. Display your avatar, name, and bio on your webpage using DOM manipulation.

---

## Topic 6 — Git Basics

Git tracks changes to your code so you can go back in time and collaborate with others.

**Setup (one time):**
```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
```

**Daily workflow:**
```bash
git init                    # start tracking a folder (once per project)
git add .                   # stage all changes
git commit -m "Add contact form"  # save a snapshot with a message
```

**Key concepts:**
- **Repository (repo)** — a project folder tracked by git
- **Commit** — a saved snapshot of your code
- **Branch** — a parallel version of your code (advanced — skip for now)

**Push to GitHub:**
1. Create a new repo on https://github.com
2. Copy the remote URL it gives you
```bash
git remote add origin https://github.com/yourusername/my-website.git
git push -u origin main
```

📖 Read: https://www.atlassian.com/git/tutorials/what-is-git  
🎮 Interactive tutorial: https://learngitbranching.js.org/ (just the first 3 levels)

**Task:** Initialise a git repo in your project, make a commit, push it to GitHub. Confirm you can see your files on github.com.

---

## Topic 7 — Deploying on Netlify (Free)

Once your code is on GitHub, deploying is 4 clicks.

1. Go to https://netlify.com → sign up with GitHub
2. Click "Add new site" → "Import an existing project"
3. Choose your GitHub repo
4. Click "Deploy site"

That's it. Netlify gives you a live URL like `https://your-name-abc123.netlify.app`.

**Auto-deploy:** Every time you `git push` to GitHub, Netlify automatically rebuilds and redeploys your site.

**Custom domain:** If you buy a domain (e.g. on Namecheap or GoDaddy), you can point it to Netlify in their settings. Free SSL (HTTPS) included.

📖 Netlify docs: https://docs.netlify.com/get-started/

**Task:** Deploy your site. Share the link with someone.

---

## Topic 8 — What Comes After (Where to Go Next)

You now know enough to build and ship real things. Here's what to learn depending on where you want to go:

**If you want to keep building websites:**
- **CSS frameworks** — Tailwind CSS (https://tailwindcss.com) — write CSS faster
- **JavaScript framework** — React (https://react.dev) — build complex UIs
- Roadmap: https://roadmap.sh/frontend

**If you want to build the backend (servers, databases, APIs):**
- **Node.js** — JavaScript on the server (https://nodejs.org)
- **Express.js** — minimal web framework for Node
- **Databases** — start with PostgreSQL or MongoDB
- Roadmap: https://roadmap.sh/backend

**If you want to do both:**
- Learn a full-stack framework: **Next.js** (React + server, https://nextjs.org) is the most popular right now

**For hosting backends:**
- **Railway** (https://railway.app) — easiest free backend hosting
- **Render** (https://render.com) — also free tier available

---

## Week 3 Final Project — Your Live Personal Website

Check these off before calling Week 3 done:

- [ ] Site has a real structure: header, about, projects/work, contact
- [ ] Fetches something from a public API (your GitHub profile is a good pick)
- [ ] Works on mobile
- [ ] Code is on GitHub with at least 3 meaningful commits
- [ ] Deployed on Netlify or Vercel with a live URL
- [ ] You can explain what happens between typing your URL and seeing the page

---

## Glossary

- **HTTP** — the protocol browsers and servers use to communicate
- **REST API** — a standard way to structure server endpoints around resources
- **GET/POST/PUT/DELETE** — HTTP methods describing the action being taken
- **Status code** — a 3-digit number the server returns (200 = OK, 404 = not found, etc.)
- **JSON** — a text format for sending structured data between systems
- **fetch()** — browser API for making HTTP requests from JavaScript
- **Git** — version control software that tracks changes to your code
- **GitHub** — a website that hosts git repositories online
- **Deploy** — publishing your code so it's accessible on the internet
- **Static hosting** — hosting that serves pre-built HTML/CSS/JS files (no server-side code)
- **DNS** — the system that converts domain names to IP addresses
- **HTTPS** — encrypted HTTP; the padlock in your browser. Always use this.

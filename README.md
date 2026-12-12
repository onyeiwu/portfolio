# Gabriel Onyeiwu Chibuzor: Portfolio

Personal portfolio website for **Gabriel Onyeiwu Chibuzor**, a mathematician, Python developer and data scientist based in Nigeria. It presents his projects in data science, machine learning, AI and web development, his maths tutoring work, and his contact details.

**Live site:** https://onyeiwu.github.io/portfolio/
**GitHub:** https://github.com/onyeiwu
**Email:** gabrieltechacademy@gmail.com

---

## What is in this repository

| File | Purpose |
|---|---|
| `index.html` | The whole website: layout, styles, scripts and images. Open it in a browser to view the site. |
| `resume.pdf` | The CV, opened by the **View resume** button on the site. |
| `og.png` | The preview image shown when the link is shared on social media or messaging apps. |
| `README.md` | This file. |

The site is static. It has no server or database, so it runs entirely in the visitor's browser.

---

## What the website contains

1. **Hero:** the name, a rotating list of roles (Data Scientist, AI and ML Engineer, Data Analyst, AI Engineer, Website Developer, Mathematician and Maths Tutor), a photo slideshow, and buttons to view projects, contact, or open the CV.
2. **What I do:** six role cards describing the work.
3. **Languages and tools:** a moving strip of the main languages and tools.
4. **Projects:** cards for each public GitHub repository, loaded automatically (see below).
5. **About:** a short biography, a list of disciplines and three cards on teaching, building and problem solving.
6. **Stack:** the main tools, grouped by area.
7. **AI tools:** the AI assistants used while building projects.
8. **Certificates:** online certificates in web development, machine learning and AI.
9. **YouTube:** the Gabriel Academy channel.
10. **Contact:** a message form that opens the visitor's email app, plus links to GitHub, LinkedIn, Instagram, TikTok, Facebook and YouTube.
11. **Booking:** a call-booking section, which currently opens an email request until a booking page is linked.

---

## How the projects update automatically

When the page loads, it asks GitHub for the public repositories of `onyeiwu` and builds one card per repository. Each card shows:

- the repository's **description** (set under **About** on the repository page)
- its **topics** as tags (these also decide the filter category)
- a **live** label and "live demo" link when a website is set on the repository
- a **cover picture** if the repository has a `cover.png` file in its root folder

Featured projects (the RAG assistant and the AI resume tailor) keep longer write-ups that are stored in `index.html` under `OVERRIDES`. Forked repositories and any repositories listed in `HIDDEN` are not shown.

If GitHub cannot be reached, the project cards already in the page remain visible.

---

## How to update the site

**Changing the text, photos or links:** edit `index.html` in this repository (open the file on GitHub and click the pencil icon), then commit. GitHub Pages republishes the site in about a minute.

**Replacing the CV:** upload a new PDF named `resume.pdf` to the repository root, replacing the old one.

**Adding a project:** finish the project, create a public repository for it, then set:
1. a one-line **description** (gear icon beside "About"),
2. **topics** such as `python`, `machine-learning`, `ai`, `data`, `web`,
3. the **website** URL, if there is a live demo,
4. optionally a `cover.png` file in the repository root (about 1600 × 900 px).

The project appears on the site on the next visit, with no edits to this file.

---

## Technical notes

- Built with plain HTML, CSS and JavaScript. No framework or build step.
- Hosted free on **GitHub Pages**, served from the `main` branch.
- Visitor analytics come from **Cloudflare Web Analytics** (script at the end of `index.html`).
- Supports light and dark themes, a responsive layout for phones and tablets, and reduced-motion settings.
- Images and the share preview are embedded or stored in this repository. No external image hosting is needed.

---

## Contact

Email: gabrieltechacademy@gmail.com
LinkedIn: linkedin.com/in/gabriel-onyeiwu-2b3956171
YouTube: youtube.com/@gabrieltechacademy
GitHub: github.com/onyeiwu

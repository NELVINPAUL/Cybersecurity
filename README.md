# Cybersecurity Portfolio — README

A single-file, static HTML portfolio for a cybersecurity engineer / penetration tester, styled with a black/white/red "hacker terminal" theme (matrix rain, typed terminal intro, glowing skill bars, illustrated hoodie avatar).

## Files

```
cybersecurity-portfolio.html   # the entire site (HTML + CSS + JS in one file)
README.md                      # this file
```

No build step, no dependencies to install. It's plain HTML/CSS/JS plus two Google Fonts loaded via CDN (`JetBrains Mono`, `Space Grotesk`).

## How to view it

Just open `cybersecurity-portfolio.html` in any browser — double-click it, or drag it into a browser window.

## How to host it (GitHub Pages)

1. Create a new GitHub repo (e.g. `portfolio`).
2. Add `cybersecurity-portfolio.html` to the repo and rename it to `index.html`.
3. Push to GitHub.
4. In the repo, go to **Settings → Pages**, set the source branch to `main` (or `master`) and root folder.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Sections (in order)

| Section | Purpose |
|---|---|
| Nav | Sticky top nav with links + "AVAILABLE" status indicator |
| Hero | Name, tagline, animated terminal intro, hoodie avatar, CTA buttons |
| About | Bio, quick stats, contact-at-a-glance |
| Skills | Animated progress bars for tools (Nmap, Burp Suite, Python, SIEM, etc.) |
| Projects | Cybersecurity project cards (Keylogger, Password Audit Tool, Password Manager, SIEM Dashboard, Portfolio site) |
| Dev Work | Software development project cards (Resume Maker, Bed Palace, Sneaker site) |
| Experience | Timeline of roles |
| Services | What you offer, in a 6-item grid |
| Contact | Phone/GitHub/location cards + a contact form |
| Footer | Copyright line |

## Things you'll likely want to customize

Open the file in any text editor and search (`Ctrl/Cmd+F`) for these:

- **`YOUR NAME`** — appears in the `<title>` tag and the footer. Replace with your real name.
- **Email** — the contact form doesn't send anywhere yet (see below). Add your email if you want a "mailto" link like the phone/GitHub cards.
- **Project cards** — edit the `<h3>` title, `<p>` description, and the `href` in `.proj-links` for any card under `#projects` or `#dev-projects`.
- **Skills list** — near the bottom of the file, in the `<script>` block, there's a `skills` array:
  ```js
  const skills = [
    {name:"Nmap", level:92},
    {name:"Burp Suite", level:88},
    ...
  ];
  ```
  Add, remove, or adjust `name`/`level` (0–100) entries to change the skill bars.
- **Experience timeline** — edit the `.titem` blocks under `<section id="experience">` (dates, titles, descriptions).
- **Colors** — all colors are CSS variables at the top of the `<style>` block:
  ```css
  :root{
    --black:#070707;
    --white:#eaeaea;
    --red:#ff1f3d;
    ...
  }
  ```
  Change `--red` to shift the whole accent color site-wide.

## Making the contact form actually send email

Right now the form just shows an alert on submit (see the `<form onsubmit="...">` line). To make it functional without a backend, two common no-code options:

1. **Formspree** (https://formspree.io) — free tier, just point the form's `action` to your Formspree endpoint and remove the `onsubmit` alert.
2. **mailto:** — quick and dirty, but opens the user's email client: `<form action="mailto:you@email.com" method="post" enctype="text/plain">`.

## Browser support

Modern evergreen browsers (Chrome, Firefox, Safari, Edge). Uses CSS Grid, `backdrop-filter`, and Canvas — all widely supported since ~2020. No IE11 support.

## Credits / attribution

- Fonts: JetBrains Mono & Space Grotesk (Google Fonts, open license).
- Hoodie-hacker avatar: original SVG illustration, not a photo — free to keep/edit/remove.
- Structure inspired by `nelvinpaul.github.io/portfolio`; visual direction inspired by `raifkaya.nl`.

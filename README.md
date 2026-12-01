# 📖 Skilly — Webtoons, stories & narration

A reading app for **webtoons**, serialised fiction and **narrated stories**.
Guest reading, optional accounts, and ads that never interrupt what you're reading.

**[▶ Visit the site](https://pgboyahpgr-commits.github.io/skilly/)**

---

## The idea

Most reading apps monetise by interrupting you mid-chapter. Skilly takes the
opposite position: you can read as a guest with no account at all, and the ad
experience is designed to stay out of the story's way.

## What's here

This repository is the **public site** — the landing page, the policies, and the
advertising disclosure. It's intentionally a static build: fast, cheap to host,
and auditable by anyone who wants to know what the app does with their data.

| Page | Purpose |
|---|---|
| [`index.html`](index.html) | Overview of the app and its features |
| [`privacy.html`](privacy.html) | What data is collected, and what isn't |
| [`terms.html`](terms.html) | Terms of use |
| [`ads.html`](ads.html) | Full advertising disclosure |

## Features (from the overview)

- **Webtoons & serialised fiction** — vertical-scroll reading built for mobile
- **Narration** — stories read aloud, not just displayed
- **Guest reading** — no sign-up required to start
- **Optional accounts** — sign in only if you want sync and history
- **Non-blocking ads** — monetisation that doesn't hijack the page

## Tech

Plain HTML, CSS and a `.nojekyll` file — no build step, no framework, no dependencies.

```
skilly/
├── index.html        # landing page
├── privacy.html
├── terms.html
├── ads.html
├── style.css
├── screenshots/      # app screenshots
├── logo-128.png
├── logo-256.png
├── robots.txt
└── sitemap.xml
```

## Run it

It's static — open `index.html`, or serve the folder:

```bash
python -m http.server 8080
```

Deployed via GitHub Pages. See [`DEPLOY.md`](DEPLOY.md) for the Vercel migration notes.

---

<sub>Privacy policy, terms and advertising disclosure are included in this repo — transparency shouldn't be a separate document nobody reads.</sub>

# temp-pages

A one-page test site for learning how GitHub Pages works. It's live at https://andyholtdash.github.io/temp-pages/.

The page is a heading, a line of text and three links, built with plain HTML and CSS. There's no framework or build step, so what's in the repo is exactly what Pages serves.

## What's here

| File | What it is |
|---|---|
| `index.html` | The page itself |
| `style.css` | Its styles, laid out to work on a phone first |
| `CLAUDE.md` | Rules for Claude Code when working in this repo |

## Publishing

GitHub Pages serves the root folder of `main` and rebuilds the site after each change to it, so a merged pull request goes live without any other step.

## Previewing locally

Opening `index.html` straight from disk works for this page. To see it the way Pages serves it, run a local web server from the repo root and open http://localhost:8000:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

## Public repo

Anyone can read this repo, so it holds no client information, personal data or secrets. Removing something in a later commit doesn't take it out of the history.

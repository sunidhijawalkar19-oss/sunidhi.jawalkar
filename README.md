# Sunidhi Jawalkar — Design Portfolio

A single-page design portfolio ("designs and decisions"). The whole site is
self-contained in `index.html` (styles, scripts and images are inlined), so it
deploys as a static site with no build step.

## Deploy on Vercel

1. Push this repo to GitHub (see below).
2. On vercel.com: **Add New → Project → Import** this repo.
3. Framework preset: **Other**. Build command: leave empty. Output directory: leave empty (root).
4. Deploy.

`vercel.json` rewrites every path to `index.html` so client-side routes
(e.g. `/project/albatross`) still work on refresh and direct links.

## Run locally

Any static server works, for example:

    npx serve .

Then open the printed URL.

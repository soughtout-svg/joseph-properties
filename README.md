# Joseph Properties

Marketing website for **Joseph Properties** — spacious, secure 2-bedroom / 2-bathroom
apartments in a family-built, gated residential complex in Gwagwalada, Abuja, Nigeria.

No. 1 John Musa Avenue, Gwagwalada, Abuja · Opposite Old Living Faith Church

## About this site

A single-page, fully static website. No build step, no dependencies — just open
`index.html` in a browser or serve the folder over HTTP.

- `index.html` — the entire site (HTML + inline CSS + vanilla JS)
- `uploads/` — property photographs

### Features

- Responsive layout (desktop / tablet / mobile) with a mobile nav menu
- Photo gallery with click-to-enlarge lightbox
- Contact section with WhatsApp, call, and email links, plus an inquiry form
- Google Maps embed for the location

### Fonts

Loaded from Google Fonts: **Fraunces** (headings) and **Work Sans** (body).

## Editing contact details

Contact info lives in one place near the bottom of `index.html`, in the
`<script>` block:

```js
var JP_PHONE   = "+234 803 646 8630";
var JP_DIGITS  = "2348036468630";   // WhatsApp / tel, digits only
var JP_EMAIL   = "uumolo100@gmail.com";
```

## Local preview

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deployment (GitHub Pages)

Push this repo to GitHub and enable Pages on the `main` branch (root folder).
The included `.nojekyll` file tells Pages to serve everything as-is.

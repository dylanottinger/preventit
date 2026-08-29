# PreVentIt

Marketing site for the PreVentIt patented soffit vent — a bathroom-exhaust
termination that moves moist air fully out of the house instead of into the attic,
preventing black mold and moisture damage.

Live at **https://preventit.net**.

## Stack

Plain static HTML, CSS, and a few lines of vanilla JS. No build step, no
dependencies, no framework.

```
index.html          Home
product.html        How it works
proof.html          Test data + testimonials
about.html          Owner / mission
field-notes.html    Resources (articles)
contact.html        Contact
404.html            Not-found page (served by GitHub Pages)
style.css           All styles
nav.js              Mobile nav toggle
CNAME               Custom domain for GitHub Pages
robots.txt          Crawler rules
sitemap.xml         Sitemap
```

## Local preview

```
python3 -m http.server 8000
# then open http://localhost:8000
```

Or use any static file server (`npx serve`, VS Code Live Server, etc.).

## Deploy

Hosted on GitHub Pages from the `main` branch, root folder. Pushing to `main`
publishes. The `CNAME` file points the site at `preventit.net`; DNS is configured
at the domain registrar with GitHub Pages' apex `A` records plus a `www` `CNAME`
to `dylanottinger.github.io`.

## Editing notes

- Every page carries its own `<title>`, `<meta name="description">`, canonical URL,
  and Open Graph / Twitter tags in `<head>`. Keep them in sync when copy changes.
- The navbar and footer are duplicated in each HTML file (no templating). A change
  to one usually needs to be made in all of them.
- `field-notes.html` is a single long page of articles with in-page anchor links.

© PreVentIt, LLC. All rights reserved.

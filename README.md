# Personal Portfolio

A single-page personal portfolio website — a dark-themed hero section introducing Harsha Vardhan Alamanda, with scroll animations and social links.

**Live site:** deployed on Vercel.

## Overview

A static site (`index.html` + `style.css`) with a sticky navigation bar and a hero section: a profile image, an animated typewriter intro, a short bio, and links to GitHub, LinkedIn, Instagram, and X. Scroll-in animations use the AOS library; icons use Font Awesome.

## Tech stack

- HTML, CSS (Poppins font, dark theme)
- [AOS](https://michalsnik.github.io/aos/) for scroll animations
- [Font Awesome](https://fontawesome.com/) for icons
- Hosted on Vercel

## Run locally

No build step — open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Status

This is an early, single-page version. The navigation links (About, Skills, Projects, Contact) are placeholders that currently point to `#` — the corresponding sections are not built yet. `index.html` also references a `script.js` (for the typewriter effect and mobile menu toggle) that is not yet part of the repository; add it to enable those interactions.

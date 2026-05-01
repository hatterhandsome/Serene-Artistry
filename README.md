# Artful Layers by Atira

> *Creating Calm on Canvas* ✨

A handcrafted portfolio website for **Atira**, a dot mandala and modern textured art artist based in Belgaum, Karnataka, India. Built as a pure HTML/CSS/JS site — no frameworks, no build tools, just clean and expressive code.

---

## Live Demo

Deploy instantly with [GitHub Pages](#deployment).

---

## Features

- **Floating particle canvas** — animated ambient background using the Canvas API
- **Cursor glow effect** — interactive radial glow that follows the mouse (desktop only)
- **Scroll-reveal animations** — elements animate into view via `IntersectionObserver`
- **Animated stat counters** — numbers count up with eased animation on scroll
- **Gallery filter** — smooth show/hide transitions between Dot Mandala and Textured Art
- **Lightbox** — click any gallery card to view the artwork in full with title and description
- **Parallax hero** — subtle depth effect on the hero background image while scrolling
- **3D tilt on collection cards** — perspective tilt on hover (desktop only)
- **Responsive navigation** — hamburger menu for mobile with smooth open/close
- **Smooth scroll** — all anchor links scroll smoothly to their target section
- **Lazy-loaded images** — gallery images fade in as they load

---

## Project Structure

```
serene_artistry_v1/
├── index.html        # Main HTML — all sections and semantic markup
├── style.css         # All styles — custom properties, layout, animations
├── script.js         # All interactivity — particles, lightbox, filter, etc.
└── images/
    ├── hero-bg.png   # Hero section background
    ├── mandala-1.png # Celestial Bloom — pink & gold dot mandala
    ├── mandala-2.png # Ocean Serenity — turquoise & silver dot mandala
    ├── mandala-3.png # Ember Radiance — gold & copper dot mandala
    ├── texture-1.png # Golden Whispers — cream & gold impasto
    └── texture-2.png # Earth Contours — warm sand textured art
```

---

## Deployment

### GitHub Pages (recommended)

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under *Source*, select **Deploy from a branch** → `main` → `/ (root)`.
4. Save. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Netlify / Vercel

Drag and drop the project folder into [Netlify Drop](https://app.netlify.com/drop) or connect the repo in the Vercel dashboard. No configuration needed.

---

## Customization

All design tokens (colors, fonts, spacing) live as CSS custom properties at the top of `style.css` — easy to retheme without touching component styles.

The contact form currently shows a success message on submit. To make it functional, replace the submit handler in `script.js` with a call to [Formspree](https://formspree.io), [Web3Forms](https://web3forms.com), or any other form backend.

---

## Tech Stack

- **HTML5** — semantic sectioning, accessible markup, Open Graph meta tags
- **CSS3** — custom properties, CSS Grid, Flexbox, keyframe animations, backdrop-filter
- **Vanilla JavaScript** — Canvas API, IntersectionObserver, no dependencies

---

## License

© 2026 Artful Layers by Atira. All rights reserved.

The artwork images (`images/`) are the intellectual property of Atira and may not be reproduced or reused without explicit permission. The source code (`index.html`, `style.css`, `script.js`) is released under the [MIT License](LICENSE).

---

## Connect

Instagram: [@the.serene.artistry](https://www.instagram.com/the.serene.artistry/)

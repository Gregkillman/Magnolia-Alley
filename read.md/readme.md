# Magnolia Alley — Beauty Salon Website

A multi-page static website for **Magnolia Alley**, a boutique beauty salon. Built with plain HTML and styled entirely with Tailwind CSS (CDN) and Font Awesome icons — no build tools or JavaScript frameworks required.

---

## Pages

| File | Route | Description |
|---|---|---|
| `index.html` | `/` | Home page — hero banner, featured services, and call-to-action |
| `catalog.html` | `/catalog.html` | Product catalog — haircare product grid with ratings and pricing |
| `about.html` | `/about.html` | Brand story and salon philosophy |
| `contact.html` | `/contact.html` | Appointment request form and salon contact details |
| `product.html` | `/product.html` | Individual product detail page (placeholder) |

---

## Project Structure

```
beauty salon/
├── index.html          # Home / landing page
├── catalog.html        # Haircare product catalog
├── about.html          # About the salon
├── contact.html        # Contact & reservations
├── product.html        # Product detail (placeholder)
├── assets/             # Local image assets
│   ├── hair oil.avif
│   ├── hydrate shampoo.avif
│   ├── mask.avif
│   ├── repair mask.avif
│   ├── shampoo.avif
│   ├── shine oil.avif
│   └── images/
└── read.md/
    └── readme.md       # This file
```

---

## Tech Stack

- **HTML5** — semantic markup throughout
- **[Tailwind CSS](https://tailwindcss.com/)** (v3, CDN) — utility-first styling, no build step needed
- **[Font Awesome](https://fontawesome.com/)** (v6.5, CDN) — icons (star ratings, social links, etc.)
- **No JavaScript framework** — vanilla HTML only

---

## Getting Started

No installation or build process is needed. Simply open any `.html` file directly in a browser:

```
# Option 1 — open directly
Double-click index.html in File Explorer

# Option 2 — use a local dev server (recommended for live reload)
npx serve .
# or with VS Code: install the "Live Server" extension and click "Go Live"
```

---

## Features

- Responsive layout (mobile → desktop) via Tailwind breakpoints
- Hero section with full-bleed background image and overlay
- Product catalog grid with star ratings and pricing
- Appointment / contact form with labeled inputs
- Newsletter sign-up in the footer
- Consistent header navigation and footer across all pages
- "Book Now" CTA button in the nav bar

---

## Assets

Product images are stored locally in the `assets/` folder in `.avif` format. The hero, about, and other decorative images are loaded from [Unsplash](https://unsplash.com/) via CDN URLs embedded in the HTML.

---

## Known Limitations / Future Work

- `product.html` is a placeholder — product details are not yet populated dynamically
- The mobile navigation "Menu" button has no toggle behavior yet (no JS wired up)
- The contact and newsletter forms post to `#` — a backend or form service (e.g., Formspree) is needed to process submissions
- No CSS is extracted; all styles are Tailwind utility classes applied inline

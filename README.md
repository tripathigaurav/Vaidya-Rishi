# Vaidya Rishi — Premium Black Alkaline Water

A single-page, scroll-driven website for **Vaidya Rishi Black Alkaline Water** — India's premium black water brand enriched with 70+ minerals, 8+ pH, and 100% more oxygen.

## Live Preview

Open `index.html` in any modern browser, or serve locally:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | Single `index.html` (HTML + CSS + JS) |
| Animations | GSAP 3.12.5 + ScrollTrigger |
| Smooth Scroll | Lenis 1.1.13 (desktop only) |
| Fonts | Playfair Display, Inter, Space Grotesk (Google Fonts) |
| Icons | Inline SVG |
| SEO | JSON-LD (Product + FAQPage schemas) |

## Sections

1. **Preloader** — SVG droplet draw animation + letter reveal
2. **Hero** — Full-bleed background, cursor glow, CTA buttons
3. **Marquee** — Infinite scroll ticker
4. **About / Story** — Brand narrative + certification badges
5. **Science** — pH scale animation + info cards
6. **Product Showcase** — Bottle with 3D tilt + floating badges
7. **Benefits** — 2×2 grid with gradient cards
8. **Pricing** — 3-tier pricing cards (250ml / 500ml / 1000ml)
9. **Minerals** — Counter animation + scrolling mineral ticker
10. **Comparison** — Regular water vs Vaidya Rishi table
11. **FAQ** — Accordion (native `<details>`, one-at-a-time)
12. **Testimonials** — 3-column review cards
13. **CTA** — Marketplace links (Amazon, IndiaMART)
14. **Footer** — Contact, links, socials
15. **Floating WhatsApp** — Pulse animation, appears after preloader
16. **Bulk Order Modal** — Form → WhatsApp message

## Features

- **Mobile-first responsive** — breakpoints at 768px, 1024px, 1440px
- **`prefers-reduced-motion` support** — all animations disabled gracefully
- **No build tools** — zero dependencies, just open in browser
- **PWA manifest** — installable on mobile
- **Accessibility** — semantic HTML, ARIA labels, keyboard-navigable modal

## Assets

| File | Purpose |
|------|---------|
| `index.html` | Complete website |
| `logo.png` | Navbar + footer logo |
| `logo-enhanced.png` | About section logo |
| `bottle.png` | Product showcase + pricing |
| `hero-bg.jpg` | Hero background image |

## Customization

Replace placeholder values in `index.html`:
- `91XXXXXXXXXX` → your WhatsApp number
- `info@vaidyarishi.com` → your email
- `FSSAI Lic. No. [XXXXXXXXXX]` → your license number
- Amazon/IndiaMART URLs → your actual store links
- Instagram handle → your profile

## License

All rights reserved © 2026 Vaidya Rishi.

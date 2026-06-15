# Luminary — Shopify Theme

A modern, content-rich Shopify OS 2.0 theme built around section groups, quick-view product browsing, and a polished editorial aesthetic. Luminary uses `header-group.json` and `footer-group.json` for true OS 2.0 header/footer customization, and ships with an Alpine.js-powered quick-view modal system.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Platform | Shopify OS 2.0 (JSON templates + Section Groups) |
| Interactivity | Alpine.js |
| Carousels | Swiper.js v11 |
| Fonts | Cormorant Garamond + DM Sans |
| CSS | Custom properties, no framework |
| Icons | Inline SVG via snippets |

---

## File Structure

```
Store3/
├── assets/
│   ├── application.css    # All styles — design tokens, components, utilities
│   └── application.js     # Alpine components, cart, Swiper, quick-view logic
├── config/
│   ├── settings_schema.json   # Theme editor global settings
│   └── settings_data.json
├── layout/
│   ├── theme.liquid       # Main layout
│   └── password.liquid    # Coming-soon page
├── locales/
│   └── en.default.json
├── sections/              # 38 sections + 2 section group JSON files
├── snippets/              # 8 snippets
└── templates/             # JSON templates + quick-view Liquid template
```

---

## Section Groups (OS 2.0)

Luminary uses Shopify's section groups, allowing merchants to fully customize the header and footer from the theme editor without touching code.

```
sections/
├── header-group.json      # Header section group — controls header across all pages
└── footer-group.json      # Footer section group — controls footer across all pages
```

---

## Sections

### Marketing & Home
| Section | Description |
|---|---|
| `hero-banner` | Full-screen hero with slides, overlay, scroll indicator |
| `logo-list` | Press / partner logo bar (static or scrolling) |
| `featured-collection` | Product grid or slider from a collection |
| `product-slider` | Swiper carousel — manual products or from collection |
| `image-with-text` | 50/50 or 60/40 split layout with text, badge, CTA |
| `multi-column` | 2–4 column icon + text feature blocks |
| `icons-section` | Feature icons row — vertical or horizontal layout |
| `cta-banner` | Full-width call-to-action with optional background image |
| `testimonials` | Review carousel with star ratings |
| `blog-posts` | Latest articles grid from a blog |
| `newsletter` | Email capture with perks list |
| `countdown-timer` | Urgency countdown with heading and CTA |
| `before-after` | Interactive slider comparing two images |
| `comparison-table` | Feature comparison table |
| `instagram-gallery` | Instagram-style image grid |
| `video-section` | Embedded or hosted video with overlay |
| `rich-text` | Simple text content block |
| `faq` | Accordion FAQ |
| `announcement-bar` | Dismissible top announcement bar |
| `collection-banner` | Banner with collection image and title |

### Page-Specific
| Section | Template |
|---|---|
| `main-product` | `product.json` |
| `main-collection` | `collection.json` |
| `collection-grid` | Used inside collection |
| `main-blog` | `blog.json` |
| `main-article` | `article.json` |
| `main-cart` | `cart.json` |
| `cart-drawer` | Slide-in cart (section, not snippet) |
| `main-search` | `search.json` |
| `main-page` | `page.json` |
| `main-404` | `404.json` |
| `main-account` | `customers/account.json` |
| `main-login` | `customers/login.json` |
| `main-register` | `customers/register.json` |
| `footer` | Site footer |
| `header` | Sticky header (inside header-group) |

---

## Snippets

| Snippet | Purpose |
|---|---|
| `price` | Sale/regular/from price display |
| `product-card` | Reusable product card with hover, badges, quick add |
| `pagination` | Numbered page navigation |
| `trust-badges` | 4-icon trust row |
| `breadcrumbs` | Breadcrumb trail |
| `article-card` | Blog article card with image, meta, excerpt |
| `hero-slide` | Individual hero slide used by hero-banner |
| `quick-view` | Quick-view modal content (Alpine.js) |

---

## Quick-View System

Luminary ships with a product quick-view feature:

- `snippets/quick-view.liquid` — modal content rendered inside an Alpine.js overlay
- `templates/product.quick-view.liquid` — Liquid template rendered via AJAX for the quick-view modal
- Triggered by hovering product cards and clicking "Quick View"

---

## Templates

```
templates/
├── index.json                 # Home page
├── product.json               # Product page
├── product.quick-view.liquid  # Quick-view AJAX template
├── collection.json            # Collection page
├── blog.json                  # Blog listing
├── article.json               # Blog post
├── cart.json                  # Cart page
├── search.json                # Search results
├── page.json                  # Generic page
├── 404.json                   # 404 page
└── customers/
    ├── account.json
    ├── login.json
    └── register.json
```

---

## Global Settings (Theme Editor)

Configured in `config/settings_schema.json`:

1. **Logo & Favicon** — logo image, width, favicon
2. **Colours** — primary, secondary, accent, text, background, border, button colours
3. **Typography** — heading font + scale, body font + scale
4. **Layout & Spacing** — page width, section padding, grid gap
5. **Header** — layout, transparent mode, menu, icons
6. **Cart** — drawer vs page, free shipping bar + threshold
7. **Product cards** — image ratio, vendor, hover image, quick add
8. **Collection page** — columns, pagination type, filters
9. **Product page** — gallery ratio, variant picker, quantity, sticky ATC, inventory
10. **Search** — predictive toggle, search scope
11. **Animations** — scroll reveal, hover animations
12. **Social media** — all major platforms
13. **Currency & Pricing** — selector and tax notice

---

## Design Tokens

CSS custom properties defined in `assets/application.css`:

```css
--color-primary      /* near-black */
--color-accent       /* warm gold */
--color-background   /* warm off-white */
--color-border       /* light gray */
--font-display       /* Cormorant Garamond */
--font-body          /* DM Sans */
--z-header           /* 100 */
--transition-fast    /* 150ms */
--transition-base    /* 250ms */
```

---

## Key Differences vs Aether (Store2)

| Feature | Aether (Store2) | Luminary (Store3) |
|---|---|---|
| Section groups | No | Yes (`header-group.json`, `footer-group.json`) |
| Quick-view | No | Yes (snippet + AJAX template) |
| Cart drawer | Snippet | Section |
| Recently viewed | Yes | No |
| Contact page template | Yes | No |
| Collection list template | Yes | No |
| Customer addresses/order templates | Yes | No |

---

## License

Private portfolio project. Not for redistribution.

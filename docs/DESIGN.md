# WebLovePuglia.cloud — Design System

This document describes the complete visual system for WebLovePuglia.cloud, a Puglia-focused web development brand.

## Brand Identity

- **Company:** WebLovePuglia.cloud
- **Tagline:** "modern static sites · no-crm"
- **Owner:** Andrea Maggi — [@andreamaggi27](https://instagram.com/andreamaggi27)
- **Language:** Italian (it-IT), Puglia regional focus
- **Voice:** Professional, warm, local (Pugliese pride), no jargon, trust-building

### Logo

The logo is a **Code + Heart** icon: brackets `<` and `>` flanking a heart shape, with a `/` slash — symbolizing `<heart/>` (code with love).

| Element | Description |
|---------|-------------|
| `<` left bracket | `#555` gray, code syntax |
| Heart | Red gradient (`#FF2D2D` → `#CC0000`) |
| `/` slash | `#555` gray, closing tag |
| `>` right bracket | `#555` gray, code syntax |
| Background | `#0a0a0a` rounded rect (rx=20) |
| Wordmark | "WebLove" + red "Puglia" + gray ".cloud" |

### Color System

Defined in `src/styles/global.css` using Tailwind CSS v4 `@theme` with class-based dark mode.

#### Brand Colors

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--color-primary` | `#FF2D2D` | `#FF2D2D` | Buttons, links, accent elements |
| `--color-primary-strong` | `#FF2D2D` | `#FF2D2D` | Hover states, emphasis |
| `--color-primary-dark` | `#CC0000` | `#CC0000` | Darker red for gradient stops |
| `--color-primary-light` | `#FF6B6B` | `#FF6B6B` | Light accents, hover glows |
| `--color-primary-lighter` | `#FF9999` | `#FF9999` | Subtle highlights |

#### Gradient

```
.primary-gradient: linear-gradient(135deg, #FF2D2D, #CC0000)
```

Used for:
- Section titles (`.gradient-title`)
- Logo heart fill
- Button primary backgrounds
- Scrollbar thumb
- Alert/redirect banners

#### Backgrounds

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--color-bg-primary` | `#fafafa` | `#0a0a0a` | Page canvas |
| `--color-bg-secondary` | `#ffffff` | `#141414` | Cards, panels |
| `--color-bg-primary-light` | `#f5f5f5` | `#0a0a0a` | Section alternates |
| `--color-bg-primary-deep` | `#ffffff` | `#0a0a0a` | Nested surfaces |

#### Text

| Token | Light | Dark | Usage |
|-------|-------|------|-------|
| `--color-text-primary` | `#CC0000` | `#FF2D2D` | Headings (h1-h3) |
| `--color-text-secondary` | `#262626` | `#d4d4d4` | Body text |
| `--color-text-tertiary` | `#737373` | `#737373` | Muted metadata, labels |

#### Neutral Scale

| Token | Value |
|-------|-------|
| `neutral-50` | `#fafafa` |
| `neutral-100` | `#f5f5f5` |
| `neutral-200` | `#e5e5e5` |
| `neutral-300` | `#d4d4d4` |
| `neutral-400` | `#a3a3a3` |
| `neutral-500` | `#737373` |
| `neutral-600` | `#525252` |
| `neutral-700` | `#404040` |
| `neutral-800` | `#262626` |
| `neutral-900` | `#171717` |
| `neutral-950` | `#0a0a0a` |

#### Button Colors

| Token | Value | Usage |
|-------|-------|-------|
| `--color-btn-primary` | `#FF2D2D` | Fill button background (light) |
| `--color-btn-primary-hover` | `#CC0000` | Fill button hover (light) |
| `--color-btn-primary-dark` | `#FF2D2D` | Fill button background (dark) |
| `--color-btn-primary-dark-hover` | `#CC0000` | Fill button hover (dark) |

### Typography

#### Font Stack

| Token | Font | Usage |
|-------|------|-------|
| `--font-sans` | **Inter** | Body text, UI, navigation, buttons |
| `--font-body` | **Inter** | Long-form content |
| `--font-mono` | **JetBrains Mono** | Code blocks, technical content |

No display/heading font — Inter at heavier weights handles headings.

#### Type Scale (Tailwind defaults)

| Level | Size | Weight | Color Token |
|-------|------|--------|-------------|
| h1 | text-4xl / text-5xl | 700+ | `--color-text-primary` |
| h2 | text-3xl / text-4xl | 700 | `--color-text-primary` |
| h3 | text-2xl / text-3xl | 600 | `--color-text-primary` |
| Body | text-base (16px) | 400 | `--color-text-secondary` |
| Small | text-sm | 400 | `--color-text-tertiary` |
| Label | text-xs / text-sm | 500 | `--color-text-tertiary` |
| Button | text-sm / text-base | 500-600 | text-neutral-50 (fill) |

#### Gradient Title

Headings use a CSS class `.gradient-title` for the red gradient effect:
```css
background: linear-gradient(135deg, #FF2D2D, #CC0000);
-webkit-background-clip: text;
background-clip: text;
color: transparent;
```

### Layout

| Token/Class | Value | Usage |
|-------------|-------|-------|
| `--max-screen` | `1200px` | Main site max width |
| `--inner-screen` | `800px` | Articles, narrow content |
| `.site-container` | max-width + horizontal padding | Standard page sections |
| `.inner-container` | inner max-width + padding | Blog articles, narrow layouts |

### Spacing

- Section padding: `py-16 md:py-24`
- Card padding: `p-6` to `p-8`
- Border radius: `rounded-xl` (12px) standard, `rounded-2xl` (16px) for large elements

### Dark Mode

- **Strategy:** Class-based (`html.dark`)
- **Storage:** `localStorage` key `dark_mode`
- **Default:** Light mode
- **Toggle:** Sun/Moon icon in header with rotation animation
- **Flicker prevention:** Inline `<script>` in `Layout.astro` applies class before paint

### Button System

Located in `src/components/ui/Button.astro`.

| Variant | Light | Dark | Use Case |
|---------|-------|------|----------|
| `fill` | `bg-btn-primary #FF2D2D` → hover `#CC0000` | same | Primary CTAs |
| `solid` | White→blue gradient, primary border | Dark gradient | Secondary CTAs |
| `outline` | Transparent, neutral-300 border | Transparent, neutral-600 border | Tertiary, ghost actions |
| `disabled` | Gray gradient, cursor-not-allowed | Dark gray | Disabled states |

**Sizes:** xs, sm, md (default), lg, xl — each with tailored padding, font-size, and border-radius.

### Motion

| Library | Usage |
|---------|-------|
| AOS (Animate on Scroll) | Section reveals, card entries |
| CSS transitions | Button hover, dark mode toggle, header |
| Scrollbar custom | 6px width, red gradient thumb |

- Motion respects `prefers-reduced-motion`
- Common AOS pattern: `data-aos="fade-up-xs" data-aos-once="true"`

### Component Library

| Component | Path | Role |
|-----------|------|------|
| Header | `src/components/sections/Header.astro` | Navigation, dark toggle, mobile menu |
| Footer | `src/components/sections/Footer.astro` | Links, "Andrea Maggi" → Instagram |
| HeroSection | `src/components/home/HeroSection.astro` | Homepage hero with CTA |
| Button | `src/components/ui/Button.astro` | 4 variants, 5 sizes |
| Logo | `src/components/ui/Logo.astro` | SVG heart + bracket + animated pulse |
| Badge | `src/components/ui/Badge.astro` | Small status/label indicators |
| Pricing | `src/components/sections/Pricing.astro` | Pricing cards with monthly/yearly toggle |
| PricingToggle | `src/components/ui/PricingToggle.astro` | Billing period toggle |
| FAQ | `src/components/sections/FAQ.astro` | Accordion FAQ |
| BlogSection | `src/components/sections/BlogSection.astro` | Blog preview grid |
| BlogCard | `src/components/cards/BlogCard.astro` | Blog listing card |
| BrowserFrame | `src/components/ui/BrowserFrame.astro` | Browser mockup frame |
| PageHeader | `src/components/elements/PageHeader.astro` | Page-level heading |
| SectionHeader | `src/components/elements/SectionHeader.astro` | Section title + description |
| Toc | `src/components/widgets/Toc.astro` | Table of contents |
| AccordionItem | `src/components/ui/AccordionItem.astro` | FAQ item |

### Page Patterns

#### Marketing Pages
- `.site-container` for content width
- `SectionHeader` for titles
- Responsive grids for cards
- Dashed separators between major sections
- AOS fade-up animations

#### Auth Pages
- Centered card layout
- Brand logo at top
- Red gradient accent on form focus
- Dark-mode-compatible inputs
- Server-rendered on Railway (SSR)

#### Dashboard
- Full-width layout (no `.site-container`)
- Session-protected (SSR)
- Real-time data from SQLite
- Red gradient accent on stats/headers

#### Admin
- Single-page application (client-side JS)
- Glass-morphism modals
- Dark-first design
- Data tables with fetch/refresh

### Architecture

```
┌─────────────────────────────────────────────────┐
│   Aruba Easy Linux (static CDN)                 │
│   www.weblovepuglia.cloud                       │
│   ├── / (home)         — marketing page         │
│   ├── /features        — feature page           │
│   ├── /pricing         — pricing page           │
│   ├── /blog/           — blog listing           │
│   ├── /contact         — contact page           │
│   ├── /sign-in*        → redirect to Railway    │
│   ├── /sign-up*        → redirect to Railway    │
│   ├── /dashboard*      → redirect to Railway    │
│   └── /admin*          → redirect to Railway    │
│                                                  │
│   Railway (Node.js SSR)                          │
│   api-production-5462.up.railway.app            │
│   ├── /sign-in         — login form (SSR)       │
│   ├── /sign-up         — registration (SSR)     │
│   ├── /dashboard/      — client area (SSR)      │
│   ├── /admin/          — admin panel (SSR)      │
│   ├── /api/auth/*      — auth endpoints          │
│   ├── /api/dashboard/* — dashboard API           │
│   └── /api/admin/*     — admin API               │
└─────────────────────────────────────────────────┘
```

* pages with `prerender = false` — served as meta-refresh redirects on Aruba

### SEO & Meta

- **Canonical:** `https://www.weblovepuglia.cloud`
- **Language:** `it-IT`
- **JSON-LD schemas:** WebSite, Organization, LocalBusiness
- **Google Search Console:** `Ujx49_CUxjol3k6_ah3tgg3YPukqQI_2wCMEUQQSTMQ`
- **Keywords:** siti web Puglia, siti web Bari, siti web Lecce, siti web Taranto, web developer Puglia, siti statici, no-crm
- **Telephone:** `+39-3921333212`
- **Email:** `hello@weblovepuglia.cloud`

### Design Principles

1. **Red is the hero** — the gradient `#FF2D2D → #CC0000` is the only brand color; no secondary palette competes with it
2. **Dark-first on dark mode** — true black `#0a0a0a` background, not dark blue
3. **Clean not cluttered** — generous whitespace, restrained borders, subtle shadows
4. **Mobile-first responsive** — all layouts work from 320px up
5. **Performance is design** — static-first architecture, minimal JS, AOS only for marketing pages
6. **Local identity** — Puglia references, Italian language, regional city targeting
7. **Accessibility** — sufficient contrast ratios, focus states, label associations, reduced-motion support

### File Locations

| Resource | Path |
|----------|------|
| Design tokens (CSS) | `src/styles/global.css` |
| AOS custom styles | `src/styles/aos-custom.css` |
| Article styles | `src/styles/article.css`, `src/styles/article-enhancements.css` |
| Site config | `src/config/site.js` |
| Meta/Layout | `src/layouts/Meta.astro`, `src/layouts/Layout.astro` |
| SVG favicon | `public/favicon.svg` |
| OG image | `public/og-image.png` |
| Logo component | `src/components/ui/Logo.astro` |
| Main JS (dark mode, mobile menu) | `src/assets/js/main.js` |

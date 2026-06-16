# WebLovePuglia.cloud — Design System

Brand design system, design tokens, and brand kit for WebLovePuglia.cloud, a Puglia-focused web development studio.

**Live site:** [https://www.weblovepuglia.cloud](https://www.weblovepuglia.cloud)

---

## Repository Structure

```
weblovepuglia-design-system/
├── docs/
│   ├── DESIGN.md              # Complete design system documentation
│   ├── design-tokens.json     # Structured design tokens (standard format)
│   └── brand-guidelines.md    # Brand usage guidelines
├── brand-kit/                 # Exported logo assets (25 files)
│   ├── logo-full-light.svg    # Full logo (light mode)
│   ├── logo-full-mono-black.svg
│   ├── logo-full-mono-white.svg
│   ├── icon-light.svg         # Icon only
│   ├── icon-*.png             # PNG icons (16px to 1024px)
│   ├── icon-512.webp          # WebP icon
│   ├── favicon.ico            # Favicon
│   ├── og-image.png           # Open Graph 1200×630
│   └── ...
├── logo/
│   ├── logo-icon.svg          # Favicon/logo SVG
│   └── weblovepuglia-icon.svg # Clean standalone SVG icon
└── README.md
```

## Design at a Glance

| Attribute | Value |
|-----------|-------|
| **Brand** | WebLovePuglia.cloud |
| **Tagline** | "modern static sites · no-crm" |
| **Primary Color** | `#FF2D2D` (red) |
| **Secondary** | `#CC0000` (dark red) |
| **Dark BG** | `#0a0a0a` (true black) |
| **Light BG** | `#fafafa` |
| **Font** | Inter (UI), JetBrains Mono (code) |
| **Logo** | `<heart/>` — brackets + heart = code with love |
| **Language** | Italian (it-IT) |
| **Region** | Puglia, Italy |
| **Owner** | Andrea Maggi |

## Key Files for Claude Design

- **`docs/design-tokens.json`** — All colors, typography, spacing, shadows in structured JSON format. This is the primary file Claude reads.
- **`docs/DESIGN.md`** — Full narrative design system with component architecture, page patterns, and brand voice.
- **`docs/brand-guidelines.md`** — Quick reference for brand usage.
- **`logo/`** — SVG icons in various formats.
- **`brand-kit/`** — Ready-to-use PNG, WebP, and ICO exports.

## Brand Identity

- **Name:** WebLovePuglia.cloud (styled as "WebLove" + red "Puglia" + gray ".cloud")
- **Logo concept:** Code syntax brackets `<` `>` with a heart in the middle — representing `<heart/>` or "code with love"
- **Gradient:** `linear-gradient(135deg, #FF2D2D, #CC0000)` — used for titles, logo heart, buttons
- **Instagram:** [@andreamaggi27](https://instagram.com/andreamaggi27)
- **Email:** hello@weblovepuglia.cloud
- **Phone:** [+39 392 133 3212](tel:+393921333212)
- **WhatsApp:** [wa.me/393921333212](https://wa.me/393921333212)

## Color Values

```
Primary Red:    #FF2D2D
Dark Red:       #CC0000
Light Red:      #FF6B6B
Lighter Red:    #FF9999
Dark Canvas:    #0a0a0a
Light Canvas:   #fafafa
Light Card:     #ffffff
Dark Card:      #141414
Body Text:      #262626 (light) / #d4d4d4 (dark)
Muted Text:     #737373
```

## Usage in Claude Design

When using Claude Design:

1. Point Claude to this repo on GitHub: `https://github.com/rufusdark/weblovepuglia-design-system`
2. Reference `docs/design-tokens.json` for color, typography, and spacing values
3. Reference `docs/DESIGN.md` for component patterns and architecture
4. Use `logo/` and `brand-kit/` for exact brand visuals
5. Claude will generate designs consistent with the brand

---

*Built with ❤️ in Puglia*

# CLAUDE.md -- Tempo Website

## What This Project Is

Landing page for Tempo, a daily rhythm app that replaces metrics with reflection, and scores with your own words. The website should feel like the app itself -- warm, quiet, unhurried. Not a sales pitch. A quiet introduction.

**One sentence:** A single-page website that explains Tempo without selling it.

---

## About the Designer / Developer

Marco Simioni -- UX/UI designer with 7+ years of experience, based in Berlin. Background in industrial design. This is a companion project to the Tempo app.

**Working style:**
- Thinks through doing -- starts rough and refines through conversation
- Prefers raw directions with trade-offs over a single polished proposal
- No emojis unless requested
- Oxford comma, contractions, spell out numbers one through nine

---

## Tech Stack

- **HTML + CSS + minimal JavaScript** -- single page, no framework needed
- **Fonts:** Lora (serif, headings) + Inter (sans-serif, body) via Google Fonts
- **Hosting:** Static (GitHub Pages, Netlify, or Vercel)
- **No build step** -- plain files, no bundler, no preprocessor

**Constraints:**
- No analytics or tracking scripts
- No cookies or cookie banners
- No third-party SDKs
- No JavaScript frameworks (no React, no Vue, no Svelte)
- No animations that require JavaScript libraries
- CSS-only animations where needed
- Accessible: semantic HTML, proper contrast, reduced motion support

---

## Design System

Inherits directly from the Tempo app:

### Color Palette

```
Background:   #F5F0EB  (warm paper)
Text:         #2C2825  (soft black)
Accent:       #8B7E74  (warm stone)
Muted:        #B8A99A  (subtle hints)
Dot empty:    #E0D9D1  (barely there)
```

### Typography

- **Headings:** Lora, 400/700, sizes 40px (hero) down to 22px (section heads)
- **Body:** Inter, 400, 18px, line-height 1.6
- **Chrome:** Inter, 400, 12px, muted opacity, lowercase, letter-spacing 1px

### Spacing

- Max content width: 720px, centered
- Section padding: 120px vertical (desktop), 80px (mobile)
- 40%+ empty space. The emptiness is the value.

### Motion

- CSS-only. Gentle fade-in on scroll (intersection observer, minimal JS).
- Hero dot: CSS pulse animation (scale + opacity, 4s loop)
- No parallax. No scroll hijacking. No sticky elements.
- Respect `prefers-reduced-motion`.

---

## Page Structure (seven sections)

1. **Hero** -- Pulsing dot, headline, download buttons
2. **The Problem** -- Emotional hook about tracker fatigue
3. **What Tempo Is** -- Core loop description + year view screenshot
4. **What You Won't Find** -- Anti-features as trust builders
5. **How It Works** -- Three phone mockups (morning, evening, year)
6. **Privacy Promise** -- Plain language data pledge
7. **Footer** -- CTA echo, credits, donate link

Full wireframe: `docs/wireframe.md`
Full copy: `docs/copy.md`
Image prompts: `docs/image-prompts.md`

---

## File Structure

```
Tempo_website/
  CLAUDE.md              -- This file
  project_context.md     -- Design rationale and decisions
  docs/                  -- Planning documents
    wireframe.md         -- ASCII wireframes for all sections
    copy.md              -- All website text
    image-prompts.md     -- Prompts for generating images
  index.html             -- Single page
  style.css              -- All styles
  assets/                -- Images and icons
    screenshots/         -- App screenshots from simulator
    favicon.svg          -- Dot favicon
    og-image.png         -- Social share image (1200x630)
```

---

## Copy Guidelines

- Every sentence short enough to read in one breath
- No tech jargon ("local storage," "end-to-end encryption")
- No superlatives ("the best," "revolutionary," "game-changing")
- No urgency ("limited time," "download now," "don't miss")
- No emojis
- The reader should feel understood, not persuaded

---

## Anti-Features (NEVER add these)

- No cookie banner or cookies
- No analytics (no Google Analytics, no Plausible, no Fathom)
- No newsletter signup
- No social media links
- No chatbot or support widget
- No popup or modal
- No autoplay video
- No testimonials or social proof
- No pricing table
- No "as seen in" logos
- No hamburger menu (single page, no menu needed)

**Design principle:** "Does less on purpose." The website practices what the app preaches.

---

## Accessibility

- Semantic HTML5 (`header`, `main`, `section`, `footer`)
- All images have alt text
- Color contrast meets WCAG AA minimum
- Focus styles visible for keyboard navigation
- `prefers-reduced-motion` disables all animations
- `prefers-color-scheme: dark` support (optional, use app dark palette)
- No content hidden behind JavaScript -- page works with JS disabled

---

## Performance

- Target: <100KB total page weight (excluding screenshots)
- No web fonts if possible (system font stack as fallback)
- Images: WebP with PNG fallback, lazy loaded
- No external scripts
- Lighthouse score: 100/100/100/100

---

## Related Project

The Tempo app source lives at: `/Users/marcosimioni/Desktop/development/Tempo_app/`
App documentation: `Tempo_app/CLAUDE.md` and `Tempo_app/project_context.md`

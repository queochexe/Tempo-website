# Tempo Website -- Project Context

**Created:** 2026-02-10
**Status:** Pre-development -- wireframes and copy complete, ready to build

---

## Purpose

The Tempo landing page serves one goal: help someone understand what Tempo is and decide if it's for them. Not convince. Not sell. Just explain, clearly and warmly.

The page is a companion to the app. It should feel like the app -- the same warmth, the same quiet confidence, the same generous emptiness. If someone reads the page and decides Tempo isn't for them, the page has still done its job.

---

## What the App Is (for context)

Tempo is a daily rhythm app. 365 dots. Each dot represents a day. In the morning, the app asks: "What deserves your attention today?" In the evening: "What did you actually notice today?" A dot fills. That's the whole thing.

No streaks. No scores. No notifications. No data leaves the phone. Empty dots are not failures.

The app is free. No ads. No subscription. Built by Marco Simioni in Berlin.

For the full app philosophy, see: `../Tempo_app/project_context.md`

---

## Target Audience

The same people the app is for:

- People tired of being optimized by their tools
- People who've tried and abandoned habit trackers, meditation apps, journaling apps
- People who want something quiet on their phone
- Burned-out knowledge workers, parents, creatives (30-45)

**What they'd say:** "I don't need another app telling me I'm not doing enough."

**How they'd find this page:** App Store link, word of mouth, social media mention, blog post. Not SEO-driven. Not ad-driven.

---

## Design Rationale

### Why a single page?

Tempo is simple. The website should be simple. One scroll. Seven sections. Everything visible. No navigation, no routing, no hidden pages. The page itself is a demonstration of the product's philosophy.

### Why no framework?

Plain HTML and CSS. No React, no Tailwind, no build step. The page is small, static, and fast. A framework would add complexity where none is needed. This is consistent with "does less on purpose."

### Why no analytics?

The app has no analytics. The website shouldn't either. We don't need to know how many people visited, how long they stayed, or where they scrolled. The page exists to explain. Not to optimize.

### Why no testimonials or social proof?

Tempo doesn't compare you to other users. The website shouldn't compare itself to other products. No "join 10,000 users," no star ratings, no "as featured in." The app stands on what it is, not who uses it.

---

## Visual Language

The website uses the same visual language as the app:

| Element | Treatment |
|---|---|
| Background | #F5F0EB warm paper, optional subtle texture at 3-5% opacity |
| Text | #2C2825 soft black, generous line height |
| Headings | Lora serif, warm, grounded |
| Body | Inter sans-serif, clean, readable |
| The dot | Central visual motif. Appears in hero, echoed in footer |
| Whitespace | 40%+ of the page is empty. The emptiness is the value |
| Motion | Minimal. Hero dot pulses gently. Sections fade in on scroll |
| Photos | None. No lifestyle imagery. No people. Just the app |
| Mockups | Real screenshots in minimal device frames |

### The dot as hero image

Most landing pages lead with a phone mockup or a lifestyle photo. Tempo leads with a single dot on warm paper. The dot is the app's visual DNA -- it's the first thing you see when you open Tempo, and it's the first thing you see on the website.

The dot pulses gently, like breathing. It's an invitation, not a demand.

---

## Content Structure

Seven sections, each with a clear purpose:

| Section | Purpose | Emotional job |
|---|---|---|
| 1. Hero | Introduce | Curiosity. "What is this?" |
| 2. The Problem | Empathize | Recognition. "That's exactly how I feel." |
| 3. What Tempo Is | Explain | Relief. "Oh, it's simple." |
| 4. What You Won't Find | Differentiate | Trust. "They're not hiding anything." |
| 5. How It Works | Show | Understanding. "I can see myself using this." |
| 6. Privacy | Reassure | Safety. "My words stay mine." |
| 7. Footer | Invite | Readiness. "I'll try it." |

The emotional arc: curiosity → recognition → relief → trust → understanding → safety → readiness.

---

## Tone

The copy reads like a friend explaining something they care about. Not a marketer. Not a designer. Just someone who made a thing and wants to tell you about it honestly.

Rules:
- Short sentences. One breath each.
- No jargon. If your mom wouldn't understand a word, don't use it.
- No superlatives. No "best," "revolutionary," "game-changing."
- No urgency. No "download now," "limited time," "don't miss."
- No emojis.
- The reader should feel understood, not persuaded.

---

## Technical Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Framework | None (plain HTML/CSS) | Simplicity, speed, no build step |
| Fonts | Lora + Inter (Google Fonts) | Same as app, widely available |
| Animations | CSS only + minimal Intersection Observer | No library dependencies |
| Hosting | Static (GitHub Pages / Netlify / Vercel) | Free, fast, no server |
| Analytics | None | Consistent with app philosophy |
| Responsive | Mobile-first | Most visitors will come from mobile |
| Dark mode | Optional (`prefers-color-scheme`) | Uses app's dark palette |
| Performance target | <100KB, Lighthouse 100 | Fast on any connection |

---

## Open Questions

1. **Download links:** Where will the app be hosted? App Store + Google Play URLs needed.
2. **Domain:** What domain will the website live on? (tempo.app, tempoapp.com, etc.)
3. **Screenshots:** Need to capture clean screenshots from the iOS simulator with sample data.
4. **Dark mode:** Should the website support dark mode, or stay warm paper only?
5. **Donate link:** Final URL for the donation page (currently buymeacoffee.com/tempo placeholder).

---

## Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Project guidance for AI assistants |
| `project_context.md` | This file -- design rationale and decisions |
| `docs/wireframe.md` | ASCII wireframes for all seven sections |
| `docs/copy.md` | All website text, finalized |
| `docs/image-prompts.md` | Prompts for generating mockup images |

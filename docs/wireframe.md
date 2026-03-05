# Tempo Landing Page -- ASCII Wireframes

**Approach:** Single-page scroll. Seven sections. Generous whitespace.
The page itself should feel like the app -- warm, quiet, unhurried.

**Design tokens (same as app):**
- Background: #F5F0EB (warm paper)
- Text: #2C2825 (soft black)
- Accent: #8B7E74 (warm stone)
- Muted: #B8A99A
- Fonts: Lora (serif, headings), Inter (sans, body)

---

## Section 1: Hero

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|                                                          |
|                          (o)                              |
|                    [single dot,                           |
|                     gently pulsing]                       |
|                                                          |
|                                                          |
|               365 days. One question.                     |
|                   Your own words.                         |
|                                                          |
|                                                          |
|             [ Download for iOS ]  [ Android ]             |
|                                                          |
|                                                          |
|                          |                               |
|                          |  (scroll hint, subtle arrow)   |
|                          v                               |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- The pulsing dot IS the hero image. No phone mockup yet. Just the dot.
- Headline in Lora serif, large (40-48px), centered
- Subhead "Your own words." slightly smaller, muted
- Download buttons subtle, not screaming. Pill shape, accent color outline
- Massive whitespace above and below. The emptiness is intentional.
- Background: warm paper (#F5F0EB)

---

## Section 2: The Problem (emotional hook)

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|       You've tried the habit trackers.                    |
|       The meditation apps. The journals                   |
|       with streak counters.                               |
|                                                          |
|       They all promised calm.                             |
|       Then measured how calm you were.                    |
|                                                          |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- Left-aligned text block, max-width ~560px, centered on page
- Lora serif, ~22-26px, generous line height (1.6)
- No images. Just words on warm paper. Let them breathe.
- Subtle fade-in on scroll

---

## Section 3: What Tempo Is (the turn)

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|       Tempo is different.                                 |
|                                                          |
|       One question in the morning.                        |
|       One question in the evening.                        |
|       A dot fills. That's it.                             |
|                                                          |
|                                                          |
|    +---------------------------------------------------+  |
|    |                                                   |  |
|    |    [App screenshot: year view with dots]           |  |
|    |    phone mockup, slightly angled,                  |  |
|    |    warm shadow on paper background                 |  |
|    |                                                   |  |
|    +---------------------------------------------------+  |
|                                                          |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- "Tempo is different." in Lora serif, bold weight
- Three short lines describe the core loop, Inter sans
- Phone mockup below: real screenshot of the year view
- Mockup should feel like it's resting on the paper, not floating in space
- Soft drop shadow, warm tones

---

## Section 4: What You Won't Find

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|       What you won't find here.                           |
|                                                          |
|       No streaks.         No scores.                      |
|       No notifications.   No data sent anywhere.          |
|       No AI insights.     No subscription.                |
|                                                          |
|       Empty dots are not failures.                        |
|       They're just days you didn't open the app.          |
|       Both are fine.                                      |
|                                                          |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- "What you won't find here." in Lora serif
- Anti-features in a subtle two-column grid, Inter sans, muted opacity
- The "empty dots" paragraph is the emotional anchor -- slightly larger,
  full opacity, set apart with extra spacing above
- No icons, no checkmarks, no X marks. Just words.

---

## Section 5: How It Works (three moments)

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|  +----------------+  +----------------+  +-------------+ |
|  |                |  |                |  |             | |
|  |  [screenshot:  |  |  [screenshot:  |  | [screenshot:| |
|  |   morning      |  |   evening      |  |  year view  | |
|  |   prompt]      |  |   prompt]      |  |  with dots] | |
|  |                |  |                |  |             | |
|  +----------------+  +----------------+  +-------------+ |
|                                                          |
|    morning            evening            your year        |
|                                                          |
|    "What deserves     "What did you      365 dots.        |
|     your attention     actually notice    Each one a      |
|     today?"            today?"            moment you      |
|                                           noticed.        |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- Three phone mockups side by side (or stacked on mobile)
- Real screenshots from the app
- Tiny labels below in chrome style (12px, muted, lowercase)
- Short descriptions in Inter sans
- On mobile: vertical stack with generous spacing between each

---

## Section 6: Privacy Promise

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|       Your words stay yours.                              |
|                                                          |
|       No account. No server. No tracking.                 |
|       Your data lives on your phone                       |
|       and nowhere else.                                   |
|                                                          |
|       We don't know what you wrote.                       |
|       We don't know if you opened the app.                |
|       That's how it should be.                            |
|                                                          |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- Same text-on-paper treatment as section two
- "Your words stay yours." in Lora serif, slightly larger
- The rest in Inter sans, relaxed
- This builds trust. No legalese. Just plain language.

---

## Section 7: Footer (CTA + credits)

```
+----------------------------------------------------------+
|                                                          |
|                                                          |
|                          (o)                              |
|                    [dot, echoing hero]                    |
|                                                          |
|             [ Download for iOS ]  [ Android ]             |
|                                                          |
|                                                          |
|               Free. No ads. No subscription.              |
|                                                          |
|                                                          |
|  -------------------------------------------------------  |
|                                                          |
|    tempo                            made by marco simioni |
|    does less on purpose.            berlin                |
|                                     support tempo         |
|                                                          |
+----------------------------------------------------------+
```

Notes:
- Echoes the hero: dot + download buttons
- "Free. No ads. No subscription." in Inter sans, muted
- Divider line: hairline, accent color
- Footer in chrome style (12px, muted, lowercase)
- "support tempo" links to donate page
- No social links. No newsletter signup. Consistent with philosophy.

---

## Responsive Behavior

**Desktop (>768px):**
- Max content width: 720px, centered
- Phone mockups at ~280px width
- Three-column layout in section five

**Mobile (<768px):**
- Full-width with 24px padding
- Phone mockups at ~240px width, stacked
- Section five becomes vertical stack
- Download buttons stack vertically

---

## Scroll Behavior

- Gentle fade-in for each section as it enters viewport
- No parallax. No sticky elements. No scroll hijacking.
- The page scrolls like a page.

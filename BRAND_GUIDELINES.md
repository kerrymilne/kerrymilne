# Kerry Milne — Brand Style Guidelines

A practical reference for keeping the Kerry Milne brand consistent across websites, newsletters, electronic documents, presentations, and data visuals. Designed to work cleanly across Google Workspace (Docs, Slides, Sheets, Gmail) and Microsoft 365 (Word, PowerPoint, Excel, Outlook).

---

## 1. Brand essence

**Positioning line:** *Twenty-five years in. Open to what's next.*

**Promise:** Senior, cross-functional judgement that turns ambiguity into commercial outcomes — held together by clear story, sharp messaging and systems that actually work.

**Personality:**
- Considered, not corporate
- Plain-spoken, not casual
- Confident, not boastful
- Warm, not soft
- Curious, not chasing trends

**What we are not:** jargon-heavy, performative, hype-driven, fluffy, overly designed.

---

## 2. Voice and tone

### Voice (always)
- Short sentences. Active verbs. Specific numbers.
- First person where it adds candour ("I won't think 'that's not my job'").
- Plain English over insider language. If a peer in another industry wouldn't get it, rewrite.
- Lead with the outcome, then the work that delivered it.

### Tone by mode

| Mode | Tone | Example opener |
|---|---|---|
| Website / personal page | Direct, candid, reflective | "Well, I do. My career hasn't followed the traditional path." |
| Client proposal / pitch | Confident, commercial, structured | "Here's what I'd own, and the outcome you should expect." |
| Newsletter / LinkedIn | Curious, observational, opinionated | "The gap between what AI can do and what teams use it for is widening." |
| Board / executive paper | Measured, evidence-led, decision-oriented | "Three options. One recommendation. Risks and trade-offs below." |
| Email (1:1) | Warm, brief, useful | "Quick one — saw this and thought of the conversation last week." |

### Writing rules
- No exclamation marks in formal writing. Sparingly in 1:1 email.
- En dash ( – ) for asides, em dash ( — ) for sharper breaks. Pick one per piece and stick to it. The brand default is **em dash**.
- Australian English spelling (organisation, programme where applicable, colour). Title Case for headings, sentence case for sub-heads.
- Numbers: spell out one to nine, numerals for 10+. Always numerals for money, percentages, and years ($22M, 15%, 2024).

---

## 3. Colour system

All palette values are taken from the existing Gamma page so on-brand work continues to match.

### Primary palette

| Name | HEX | RGB | CMYK (approx) | Use |
|---|---|---|---|---|
| Ink Navy | `#1E2258` | 30, 34, 88 | 90, 85, 25, 25 | Primary headlines, logo, primary buttons, key data points |
| Signal Coral | `#EB4747` | 235, 71, 71 | 0, 80, 70, 0 | Accent labels, highlighted words, single-action emphasis |
| Blush Pink | `#F5A3A3` | 245, 163, 163 | 0, 45, 30, 0 | Secondary cards, supporting blocks, soft callouts |
| Soft Blush | `#F3E8E8` | 243, 232, 232 | 0, 5, 4, 5 | Page backgrounds, section panels |
| Snow | `#FFFAFA` | 255, 250, 250 | 0, 2, 2, 0 | Card backgrounds on coloured panels |
| Charcoal | `#4D4D4D` | 77, 77, 77 | 0, 0, 0, 70 | Body copy, captions on light backgrounds |

### Extended palette (gap fill — for data viz, states, dark mode)

| Name | HEX | Use |
|---|---|---|
| Ink Navy 80 | `#4A4E7A` | Hover state on navy, secondary chart series |
| Ink Navy 40 | `#A4A7BD` | Disabled, gridlines on light backgrounds |
| Coral 60 | `#F28585` | Hover on coral, secondary highlight |
| Sand | `#EFE6D9` | Neutral warm panel for long-form reading |
| Forest | `#2E5D4E` | Positive / growth in charts |
| Ochre | `#C2872B` | Caution / mid-tier in charts |
| Slate | `#3C4452` | Long-form body alternative to Charcoal on warm backgrounds |
| Off-Black | `#1A1A1A` | Maximum-contrast body for print |

### Usage rules
- **Never** put Signal Coral text on Blush Pink — contrast fails.
- Body copy on Snow or Soft Blush: use Charcoal (`#4D4D4D`) or darker.
- Headlines on Soft Blush: use Ink Navy.
- Coral is a *spotlight* — one use per screen / page section is enough.
- Pair Blush Pink panels with Snow cards to keep contrast.
- Backgrounds default to white or Soft Blush. Avoid full Coral or Navy backgrounds for body-heavy layouts.

### Accessibility (WCAG 2.2 AA — minimum 4.5:1 for body, 3:1 for large text)

| Foreground | Background | Ratio | Pass |
|---|---|---|---|
| Ink Navy `#1E2258` | Snow `#FFFAFA` | 13.9:1 | AAA |
| Charcoal `#4D4D4D` | Snow | 8.6:1 | AAA |
| Ink Navy | Soft Blush `#F3E8E8` | 12.3:1 | AAA |
| Signal Coral `#EB4747` | Snow | 4.0:1 | Large text only |
| Snow | Ink Navy | 13.9:1 | AAA |
| Snow | Signal Coral | 4.0:1 | Large text / buttons only |

→ Treat Coral as **decorative or large-text-only** for body copy.

---

## 4. Dark mode (gap fill)

For web, newsletter dark-mode rendering and any dark-themed slide decks.

| Role | HEX | Notes |
|---|---|---|
| Background | `#14162E` | Deepened navy, easier on screens than pure black |
| Surface / cards | `#1E2258` | Primary brand navy |
| Primary text | `#F3E8E8` | Soft Blush for warmth, not pure white |
| Secondary text | `#A4A7BD` | Ink Navy 40 |
| Accent | `#F28585` | Coral 60 — softer than Signal Coral on dark |
| Success | `#6FBF9A` | Lifted Forest for contrast |
| Divider | `#2C3060` | Navy with 10% lift |

Rule: never invert Soft Blush surfaces to plain black. The brand stays warm in both modes.

---

## 5. Typography

Two cross-platform font stacks — one for web/digital where custom fonts can be loaded, one for native Office/Workspace use where you cannot rely on web fonts.

### Web / digital stack (Google Fonts, both free)

| Role | Font | Weights | Fallback |
|---|---|---|---|
| Display & H1 | **Fraunces** | 400, 600, 700 (slight optical size variation) | Georgia, "Times New Roman", serif |
| Headings H2–H4 | **Inter** | 600, 700 | "Segoe UI", system-ui, Arial, sans-serif |
| Body & UI | **Inter** | 400, 500 | "Segoe UI", system-ui, Arial, sans-serif |
| Numerals in data | **Inter** with `font-variant-numeric: tabular-nums` | 500 | — |

CSS snippet:

```css
:root {
  --font-display: "Fraunces", Georgia, "Times New Roman", serif;
  --font-body: "Inter", "Segoe UI", system-ui, -apple-system, Arial, sans-serif;
}
```

### Office / Workspace stack (native — guaranteed to render)

Use these in Word, PowerPoint, Google Docs, Slides, Gmail, Outlook so the document looks identical on Mac, Windows and Chromebook without font substitution.

| Role | Microsoft 365 | Google Workspace | Why |
|---|---|---|---|
| Display & H1 | **Georgia** | **Georgia** | Serif present on Win/Mac/ChromeOS/iOS/Android since 1996 |
| Headings | **Aptos** (default in 365 from 2024) | **Arial** or **Inter** (Inter is available in Google Workspace) | Aptos ships everywhere in 365; Inter is the closest Workspace equivalent |
| Body | **Aptos** / **Calibri** fallback | **Arial** or **Inter** | Reads cleanly at 11pt |
| Email body (Outlook + Gmail) | **Arial** | **Arial** | Only stack that renders identically across all email clients |
| Data / numbers | **Aptos Mono** or **Consolas** | **Roboto Mono** | For tables where alignment matters |

> **Email rule:** Always set newsletter body to Arial 14–16px. Georgia 22–28px for headlines. Anything else gets substituted in Outlook desktop.

### Type scale (web)

| Token | Size / line-height | Use |
|---|---|---|
| Display | 48 / 56 | Hero, page H1 |
| H1 | 36 / 44 | Section opener |
| H2 | 28 / 36 | Subsection |
| H3 | 22 / 30 | Card titles |
| H4 | 18 / 26 | Inline emphasis heading |
| Body L | 18 / 30 | Long-form, blog, newsletter body |
| Body | 16 / 26 | Default UI and prose |
| Small | 14 / 22 | Captions, meta |
| Eyebrow | 12 / 16, tracked +0.08em, uppercase | Section labels (e.g. "WHY YOU MIGHT CARE") |

### Type scale (Office / decks)

| Element | Size |
|---|---|
| Slide title | 32–36pt Georgia |
| Slide subhead | 20pt Aptos / Arial |
| Body bullet | 18pt Aptos / Arial |
| Caption / source line | 10pt Aptos / Arial italic, Charcoal |
| Doc H1 | 22pt Georgia |
| Doc body | 11pt Aptos / 11pt Arial in Google Docs |

---

## 6. Logo and wordmark usage

Until a custom mark is commissioned, the wordmark **Kerry Milne** is the brand mark.

- **Set in** Fraunces 700 (or Georgia Bold in Office).
- **Colour:** Ink Navy on light backgrounds; Soft Blush on dark; Coral only when standing alone as a signature flourish.
- **Clear space:** minimum height of the capital "K" on all sides.
- **Minimum size:** 80px wide on screen, 20mm wide in print.
- **Do not:** stretch, recolour outside palette, add drop shadows, place over busy imagery without a tint.

---

## 7. Layout and grid

- **Web:** 12-column grid, 1200px max content width, 24px gutter. Generous vertical spacing (multiples of 8).
- **Documents:** 25mm margins, single column for narrative, two-column only for comparison tables.
- **Slides:** 16:9, 60px outer margin, content lives in a 1800×900 safe area.
- **Newsletter:** 600px fixed-width table layout, single column, 24px inner padding. Test in Outlook desktop, Gmail web, Apple Mail iOS.

Whitespace is part of the brand. If a layout feels tight, remove an element rather than shrinking margins.

---

## 8. Data visualisation (gap fill)

Charts and graphs must read at a glance and stay on-brand.

### Categorical palette (use in order)

1. Ink Navy `#1E2258`
2. Signal Coral `#EB4747`
3. Forest `#2E5D4E`
4. Ochre `#C2872B`
5. Blush Pink `#F5A3A3`
6. Slate `#3C4452`

### Sequential (single-hue, low to high)

`#F3E8E8` → `#F5A3A3` → `#EB4747` → `#A8231E`

### Diverging (negative / neutral / positive)

`#EB4747` ← `#EFE6D9` → `#2E5D4E`

### Chart rules
- One accent colour per chart unless comparing series.
- Gridlines: Ink Navy 40 at 30% opacity. No vertical gridlines unless time series demands.
- Axis labels: 10pt Inter / Arial, Charcoal.
- Always label the largest / most important value directly rather than relying on the legend.
- Source line, italic Small, sits beneath every chart: *Source: [name], [date].*
- Avoid 3D, drop shadows, gradients in serious data. Reserve gradients for hero / marketing graphics.

### Google Sheets / Excel defaults to set once
- Chart font: Arial 10pt
- Chart title: Georgia 14pt
- Background: none (transparent) so charts sit on whatever surface they're pasted into
- Series colours: paste the hex values from the categorical palette above into the custom colour picker and save as a theme.

---

## 9. Imagery and photography

- **Portraiture:** natural light, candid framing, soft warm tones (matches the Soft Blush palette).
- **Backgrounds in photography:** neutral, never busy. Lean into negative space.
- **Stock:** avoid generic corporate stock. If using stock, prefer documentary-style images of real workplaces, hands, objects, not posed boardroom shots.
- **Treatment:** light warm tint (low saturation, slight warmth in shadows) keeps imagery consistent with the palette.

---

## 10. Iconography

- **Style:** thin-line, 1.5px stroke, rounded corners, 24px base grid.
- **Source:** Phosphor Icons (free, comprehensive, matches the tone) or Lucide.
- **Colour:** Ink Navy by default. Coral only when the icon represents the single primary action on screen.
- **Don't mix:** never combine filled and outlined icons in the same view.

---

## 11. Mode-specific specs

### Website
- Body Inter 16/26 minimum
- Buttons: filled Navy with Snow text, 12px radius, 14px vertical / 24px horizontal padding
- Links: Ink Navy, underline on hover; Coral underline for primary inline CTAs
- Focus state: 2px Coral outline with 2px offset for accessibility

### Newsletter (Mailchimp / Beehiiv / Substack / direct EDM)
- 600px wide, single column
- Hero image: 1200×600 (2× for retina), <200KB
- Headline: Georgia 28px, Ink Navy
- Body: Arial 16px, Charcoal, 1.6 line height
- Buttons: bulletproof button code (table-based), Navy fill, white text, 44px tall (mobile tap target)
- Always include plain-text version
- Footer: 12px Arial, Charcoal at 70%, unsubscribe link mandatory

### Google Slides / PowerPoint deck template
- Title slide: Georgia 44pt Ink Navy on Soft Blush, Coral eyebrow label
- Section divider: full-bleed Ink Navy, Soft Blush wordmark bottom-left
- Content slides: white background, Coral eyebrow label, Georgia 32pt title, Aptos/Arial 18pt body
- Footer: deck title left, slide number right, 9pt Charcoal

### Google Docs / Word
- Set Default Paragraph: Aptos 11pt, 1.15 line spacing, Charcoal
- Heading 1: Georgia 22pt Ink Navy
- Heading 2: Aptos 16pt Bold Ink Navy
- Heading 3: Aptos 13pt Bold Charcoal
- Tables: Ink Navy header row with Snow text, Soft Blush alternating rows, Charcoal body

### LinkedIn
- Profile background: 1584×396 in Soft Blush with Ink Navy wordmark, Coral accent line
- Document posts (carousels): 1080×1350, one idea per slide, Georgia titles, max 30 words of body per slide
- Avoid heavy filters on profile photo — keep consistent with website portrait

### Print (one-page bio, capability statement)
- CMYK conversions in palette table above
- Body 10/14pt Georgia or 10/14pt Aptos for legibility
- 25mm margins, page number bottom-centre 8pt Charcoal
- Export as PDF/A-1b for client distribution

---

## 12. File and naming conventions

```
KM_[asset-type]_[descriptor]_[YYYYMMDD]_[v##].[ext]

Examples:
KM_Deck_AICDProposal_20260518_v02.pptx
KM_Newsletter_GovernanceBrief_20260518_v01.html
KM_Image_PortraitColour_20240729_v01.jpg
KM_Logo_Wordmark_Navy_RGB.svg
```

- Always keep one master in editable format (`.pptx`, `.docx`, `.fig`) and export a flattened distribution copy (`.pdf`, `.png`).
- Version numbers go up. Never overwrite a sent file.

---

## 13. Quick-reference cheat sheet

| Need | Use |
|---|---|
| Headline colour | `#1E2258` |
| Accent / highlight | `#EB4747` (sparingly) |
| Page background | `#FFFAFA` or `#F3E8E8` |
| Body text on white | `#4D4D4D` |
| Web font | Fraunces + Inter |
| Email font | Georgia headlines, Arial body |
| Office default | Georgia + Aptos (MS) / Georgia + Arial (Google) |
| Chart primary | `#1E2258` |
| Chart accent | `#EB4747` |
| Positive value in chart | `#2E5D4E` |
| Dark mode background | `#14162E` |
| Dark mode body | `#F3E8E8` |

---

*Living document. Update as the brand expression evolves. Last revision: May 2026.*

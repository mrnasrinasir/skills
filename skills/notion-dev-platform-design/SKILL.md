---
name: notion-dev-platform-design
description: Apply the Notion Developer Platform visual design system to create UI mockups, explainer graphics, marketing visuals, code demos, diagrams, and infographics. Use this skill whenever the user wants to create something that looks like Notion's developer branding — pixel-art robot mascots, toggle/customisation panels, hero sections, code demo layouts, or anything with that electric indigo aesthetic. Trigger when the user says "Notion style", "Notion dev platform look", "pixel robot", or wants a UI explainer or developer marketing page in the Notion /dev style.
---

# Notion Developer Platform Design Skill

## Visual Identity Overview

The Notion Developer Platform uses **two distinct visual modes** that can be mixed or used independently:

1. **Pixel Art / Marketing Mode** — retro pixel robot, indigo monochrome, playful explainer graphics
2. **Live Site / Product Mode** — the actual `/product/dev` website with electric indigo hero, white content sections, real Notion UI mockups, and a pixel art easter-egg footer game

**Critical correction from screenshots:** The site is NOT dark/navy. The hero is a vivid **electric blue-indigo** (`#2222CC` range), body sections are near-white (`#F5F5FA`), and there's a light mode code section. Only the footer game reverts to the electric blue.

---

## Color Palette

### Pixel Art Marketing Mode (monochrome indigo)
| Role | Hex | Usage |
|---|---|---|
| Background | `#EEEDF8` | Page / canvas fill |
| Light fill | `#D8D6F0` | Secondary panels, off-white surfaces |
| Mid tone | `#9B97D8` | Borders, inactive toggles, decorative dots |
| Brand indigo | `#5956CC` | Primary text, icons, active toggles, robot body |
| Dark indigo | `#3D3A99` | Headings, strong accents |
| Pure white | `#FFFFFF` | Panel backgrounds, highlights |

**Rule:** Never use black. Use `#3D3A99` or `#5956CC` for darkest text.

### Live Site Mode (from screenshots)
| Role | Hex | Usage |
|---|---|---|
| Hero bg / footer bg | `#2222CC` (electric indigo) | Hero section, CTA footer, footer game |
| Body bg | `#F5F5FA` (near-white) | Main content sections between hero and footer |
| White | `#FFFFFF` | Cards, code panels, Notion UI mockups |
| Brand indigo | `#2222CC` | Primary brand, buttons, nav active states |
| Text on indigo bg | `#FFFFFF` | Hero headline, footer text |
| Headline on white | `#1A1A2E` (very dark navy) | Section headings like "Sync any data source" |
| Body on white | `#4A4A6A` | Paragraph text in light sections |
| Code bg (light) | `#F0F0F8` | Code block background in white sections |
| Code text | `#2222CC` | All code text in light mode — monochrome indigo, not multi-color |
| Terminal bar bg | `#2222CC` | Bottom bar of terminal blocks ("Workers > sync:...") |
| Terminal bar text | `#FFFFFF` | Text in the terminal bar |
| Border / divider | `#E0E0EE` | Subtle borders on cards in light sections |
| Logo banner bg | `#F0F0F8` | "Trusted by engineers at" logo strip |

**Key insight from screenshots:** The code blocks in the light sections are rendered in MONOCHROME INDIGO — no rainbow syntax highlighting. All code text is the same brand indigo `#2222CC` on a very pale indigo bg. This is distinctive and intentional.

---

## Typography

### Pixel Art Mode
- **Font:** `'Press Start 2P'` (Google Fonts) or `monospace` fallback
- **All text:** Same pixel font, ALL CAPS labels, `#5956CC` or `#3D3A99`
- **Line height:** 1.6–1.8

```html
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
```

### Live Site Mode
- **Hero headline** (`/dev/notion`): Very large, bold, `font-family: monospace` or `'Courier New'`, white on electric blue. The `/dev/notion` path metaphor is key to the brand voice.
- **Hero subtitle:** Regular weight sans-serif (Inter/system-ui), white, ~18–20px
- **CLI install box:** Monospace, `background: rgba(255,255,255,0.15)`, white text, inline in hero
- **Section headings** ("Sync any data source into Notion."): Bold sans-serif, ~40–52px, very dark navy `#1A1A2E`, left-aligned
- **Section body:** Regular sans-serif, ~16px, `#4A4A6A`
- **Code:** Monospace, 13–14px, brand indigo on pale indigo bg — NO syntax colors
- **Nav items:** Small monospace brackets style: `[S]Syncs [A]Agent tools` — distinctive shortcut indicators
- **File labels above code:** Monospace, small, mid-gray, e.g. `zendeskSync.ts`

---

## Layout Patterns

### Pixel Art Mode: The Explainer Layout
```
┌──────────────────────────────────────┐
│  HEADLINE (2 lines, large pixel font) │
├──────────────────────────────────────┤
│  Subtitle callout box (rounded rect)  │
├────────────┬──────────┬──────────────┤
│ CUSTOMISE  │  Robot   │  PREVIEW     │
│ panel      │ mascot   │  panel       │
│ (toggles)  │ (center) │  (result)    │
└────────────┴──────────┴──────────────┘
│        ✓ BADGE / LABEL               │
└──────────────────────────────────────┘
```

### Panel Style (macOS-style window chrome)
- Rounded rectangle, `background: white`, border `2px solid #9B97D8`
- Top bar: three dots (●●●) left-aligned in `#9B97D8`, label centered in ALL CAPS
- Inner content: rows of icon + label + toggle

### Toggle Component
- Pill shape, ~40×20px
- **ON:** filled `#5956CC` pill, white circle right
- **OFF:** `#C5C3E8` pill, white circle left
- Dashed connecting lines from toggle → robot in `#9B97D8`

### Robot Mascot
- Pixel-art Notion robot: square head with two dot eyes and small smile, square body with Notion "N" or checkmark icon on chest, boxy arms/legs
- Uses only brand indigo shades
- "Before" variant: plain arms. "After" variant: knife-arms + fairy wings, sparkle stars ✦

### Arrows & Badges (Pixel Art)
- Simple right-pointing `→` in `#3D3A99`, or a dashed pixel arrow
- Badge: rounded pill, `#5956CC` bg, white text, `✓` prefix

---

## Live Site Mode: Layout Patterns

### Navigation Bar
- White background, full width, sticky
- Left: Notion `[N]` logo mark (white square with N)
- Center: `[S]Syncs  [A]Agent tools  [H]Webhooks  [W]Workers  [E]External agents  [P]Platform  [D]Docs` — monospace shortcut style, mid-gray
- Right: `Log out` (outlined button) + `Open Notion` (filled indigo button)
- Both CTA buttons: rectangular with border-radius ~6px, NOT pill shape

### Hero Section
```
┌──────────────────────────────────────────────┐
│  background: #2222CC (electric indigo)        │
│                                              │
│    /dev/notion                               │  ← huge monospace, white, bold
│    Not just another CRUD API for your SaaS. │  ← subtitle, white, regular
│                                              │
│    ┌─────────────────────────────────┐       │
│    │ curl -fsSL https://ntn.dev | bash  📋 │  ← CLI install box, semi-transparent white bg
│    └─────────────────────────────────┘       │
│    Start building on the Notion CLI or [docs]│  ← small caption, white
│                                              │
│  ┌──────────────────────────────────────┐    │
│  │  [Notion app UI mockup screenshot]   │    │  ← floated card, white bg, shadow
│  │  with Support Tickets database shown │    │     Notion sidebar visible
│  │                                      │    │
│  │  [Workers status pills floating]     │    │  ← "Workers > sync:Zendesk" chips
│  └──────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
```

**Hero floating chips (worker/agent status toasts):**
- Small rounded cards, white bg, slight shadow
- Left icon: square chip icon (⬜) in brand indigo
- Text: `Workers > sync:Zendesk` (label line) + `Beginning sync...` (status line, gray)
- These float at corners of the UI mockup, connected by dashed lines

### White Content Section (Code Demo)
```
┌──────────────────────────────────────────────────┐
│  background: #F5F5FA                              │
│                                                  │
│  ## Sync any data source into Notion.            │  ← dark heading, left-aligned
│  Continuously upsert external records...         │  ← gray body, left-aligned
│                                                  │
│  [Icon] [Icon] [Icon]  and others                │  ← integration icons row
│                                                  │
│  ┌──────────────────────────┐  ┌──────────────┐  │
│  │ zendeskSync.ts  [GitHub→]│  │ Support      │  │
│  │                          │  │ Tickets DB   │  │  ← Notion DB preview card
│  │ import { Worker }...     │  │              │  │     floated right, white bg
│  │ const worker = new...    │  │ Aa Tickets   │  │
│  │   (indigo monochrome     │  │ ⊙ CSAT score │  │
│  │    code, no highlights)  │  │ rows...      │  │
│  └──────────────────────────┘  └──────────────┘  │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  Workers > sync:ticketsSync              │    │  ← terminal bar, indigo bg
│  │  Done. Synced 5 tickets in 764 ms.       │    │     white text
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

### Code Block (Light Mode)
- Background: `#F0F0F8` or `#FFFFFF`
- Border: `1px solid #E0E0EE`
- All code text: `#2222CC` (brand indigo) — MONOCHROME, no syntax colors
- File name label above block: monospace, small, gray, left-aligned
- GitHub link: `[🔗 See example]` right-aligned in the label bar
- Border-radius: ~8px

### Terminal / Status Bar
- Full-width dark bar at bottom of code section
- Background: `#2222CC` (electric indigo, same as hero)
- Text: white monospace — `Workers > sync:ticketsSync` / `Done. Synced 5 tickets in 764 ms.`
- This creates a strong visual rhythm: light code above, dark indigo status below

### Notion UI Mockup Cards
- White background, slight box shadow
- Full Notion app chrome: sidebar with emoji icons, page tabs, database views
- Content: database tables with status pills (Untriaged, Triaged, In progress — indigo pill variants)
- These appear as realistic but simplified Notion screenshots embedded in the page

### Worker/Agent Toast Chips
- Small white cards, ~240×70px, `border-radius: 12px`, soft shadow
- Left: square chip icon `⬛` in indigo, ~40×40px
- Right: two lines — label (`Workers > sync:Zendesk`, bold) + status (`Beginning sync...`, gray)
- Positioned floating at edges of UI mockups, connected by dashed border lines

---

## Footer Easter Egg: Pixel Runner Game
From screenshot 3 — there's a full pixel runner game in the footer:
- **Background:** Electric indigo `#2222CC` (same as hero)
- **Game title:** `> ntn run` in large pixel font, white
- **Prompt:** `PRESS SPACE TO CONTINUE _` — monospace, white, centered
- **Score display:** `SCORE 00000  BEST 00674` — top right, monospace, muted indigo-white
- **Terrain:** Pixel silhouette hills/clouds in a slightly lighter indigo (`#3333DD`)
- **Character:** Small pixel robot/runner, white
- This is the brand's playful personality — the developer easter egg

---

## Pixel Art SVG Templates

### SVG Structure Template (Pixel Art Mode)
```svg
<svg viewBox="0 0 900 600" xmlns="http://www.w3.org/2000/svg"
     style="font-family: 'Press Start 2P', monospace; background: #EEEDF8;">
  <rect width="900" height="600" fill="#EEEDF8"/>

  <!-- Headline -->
  <text x="450" y="60" text-anchor="middle" fill="#3D3A99"
        font-size="24" font-weight="bold">HEADLINE HERE</text>

  <!-- Subtitle callout box -->
  <rect x="150" y="80" width="600" height="80" rx="12"
        fill="white" stroke="#9B97D8" stroke-width="2"/>
  <text x="450" y="115" text-anchor="middle" fill="#5956CC" font-size="11">Subtitle text</text>

  <!-- Left panel -->
  <rect x="40" y="200" width="260" height="280" rx="10"
        fill="white" stroke="#9B97D8" stroke-width="2"/>
  <circle cx="62" cy="218" r="5" fill="#9B97D8"/>
  <circle cx="78" cy="218" r="5" fill="#9B97D8"/>
  <circle cx="94" cy="218" r="5" fill="#9B97D8"/>
  <text x="170" y="222" text-anchor="middle" fill="#5956CC" font-size="9">CUSTOMISE</text>

  <!-- Right panel -->
  <rect x="600" y="200" width="260" height="280" rx="10"
        fill="white" stroke="#9B97D8" stroke-width="2"/>
  <text x="730" y="222" text-anchor="middle" fill="#5956CC" font-size="9">PREVIEW</text>

  <!-- Arrow -->
  <text x="555" y="355" text-anchor="middle" fill="#3D3A99" font-size="28">→</text>

  <!-- Bottom badge -->
  <rect x="300" y="510" width="300" height="36" rx="18" fill="#5956CC"/>
  <text x="450" y="534" text-anchor="middle" fill="white" font-size="9">✓ BADGE LABEL</text>
</svg>
```

### Robot Construction (pixel SVG)
```svg
<!-- Head -->
<rect x="390" y="220" width="80" height="70" rx="8" fill="#5956CC"/>
<rect x="407" y="242" width="12" height="10" rx="2" fill="#EEEDF8"/>
<rect x="431" y="242" width="12" height="10" rx="2" fill="#EEEDF8"/>
<rect x="412" y="262" width="26" height="6" rx="3" fill="#EEEDF8"/>
<!-- N badge top-right of head -->
<rect x="456" y="224" width="20" height="20" rx="4" fill="#3D3A99"/>
<text x="466" y="238" text-anchor="middle" fill="white" font-size="9" font-weight="bold">N</text>
<!-- Neck -->
<rect x="418" y="290" width="24" height="12" fill="#4845B0"/>
<!-- Body -->
<rect x="370" y="302" width="120" height="100" rx="8" fill="#5956CC"/>
<rect x="395" y="320" width="60" height="50" rx="6" fill="#3D3A99"/>
<!-- Arms -->
<rect x="330" y="310" width="38" height="24" rx="6" fill="#5956CC"/>
<rect x="492" y="310" width="38" height="24" rx="6" fill="#5956CC"/>
<rect x="316" y="334" width="24" height="50" rx="6" fill="#4845B0"/>
<rect x="520" y="334" width="24" height="50" rx="6" fill="#4845B0"/>
<!-- Legs -->
<rect x="390" y="402" width="36" height="50" rx="6" fill="#5956CC"/>
<rect x="434" y="402" width="36" height="50" rx="6" fill="#5956CC"/>
<!-- Platform -->
<ellipse cx="460" cy="462" rx="70" ry="14" fill="#C5C3E8"/>
```

### Knife Arms variant
```svg
<polygon points="316,384 328,384 322,440" fill="#9B97D8"/>
<polygon points="532,384 544,384 538,440" fill="#9B97D8"/>
```

### Fairy Wings variant (render BEHIND body)
```svg
<ellipse cx="340" cy="340" rx="55" ry="75" fill="#C5C3E8" opacity="0.7" transform="rotate(-30 340 340)"/>
<ellipse cx="580" cy="340" rx="55" ry="75" fill="#C5C3E8" opacity="0.7" transform="rotate(30 580 340)"/>
```

---

## HTML/React Component Patterns (Live Site Mode)

### Worker Toast Chip
```html
<div style="display:flex; align-items:center; gap:12px; background:white;
            border-radius:12px; padding:12px 16px; box-shadow:0 4px 20px rgba(34,34,204,0.15);
            font-family:system-ui; width:240px;">
  <div style="width:40px;height:40px;background:#EEEDF8;border-radius:8px;
              display:flex;align-items:center;justify-content:center;flex-shrink:0;">
    <div style="width:20px;height:20px;background:#2222CC;border-radius:4px;"></div>
  </div>
  <div>
    <div style="font-size:13px;font-weight:600;color:#1A1A2E;font-family:monospace;">
      Workers > sync:Zendesk
    </div>
    <div style="font-size:12px;color:#8A8A9A;margin-top:2px;">Beginning sync...</div>
  </div>
</div>
```

### CLI Install Box (Hero)
```html
<div style="background:rgba(255,255,255,0.15);border:1px solid rgba(255,255,255,0.3);
            border-radius:8px;padding:12px 20px;display:inline-flex;
            align-items:center;gap:12px;font-family:monospace;color:white;font-size:14px;">
  curl -fsSL https://ntn.dev | bash
  <button style="background:rgba(255,255,255,0.2);border:none;border-radius:4px;
                 padding:4px 8px;color:white;cursor:pointer;">📋</button>
</div>
```

### Terminal Status Bar
```html
<div style="background:#2222CC;border-radius:0 0 10px 10px;padding:14px 20px;
            font-family:monospace;font-size:13px;color:white;">
  <span style="opacity:0.7;">Workers > sync:ticketsSync</span><br>
  Done. Synced 5 tickets in 764 ms.
</div>
```

### Monochrome Code Block (Light)
```html
<div style="background:#F0F0F8;border:1px solid #E0E0EE;border-radius:10px 10px 0 0;
            padding:20px 24px;font-family:monospace;font-size:13px;
            color:#2222CC;line-height:1.7;">
  <pre>import { Worker } from "@notionhq/workers";
const worker = new Worker();</pre>
</div>
```

---

## Quality Checklist

### Pixel Art Mode
- [ ] Only indigo/periwinkle palette — no reds, greens, oranges
- [ ] `Press Start 2P` pixel font throughout
- [ ] Panel chrome (three dots + ALL CAPS label) on every window box
- [ ] Robot centered with correct proportions
- [ ] Dashed connector lines between toggles and robot
- [ ] Bottom badge with `✓` checkmark
- [ ] No anti-aliased curves — `rx` max 12
- [ ] Darkest text is `#3D3A99`, never `#000`

### Live Site Mode
- [ ] Hero background is **electric indigo** `#2222CC`, NOT dark navy
- [ ] Body sections are **near-white** `#F5F5FA`, NOT dark
- [ ] Code blocks are **monochrome indigo** — no rainbow syntax highlighting
- [ ] Terminal/status bars use the same electric indigo as hero
- [ ] Nav uses `[X]Label` shortcut bracket style
- [ ] Worker toast chips float at corners of UI mockups with dashed border connections
- [ ] Section headings are dark navy on white, left-aligned
- [ ] CLI box in hero has semi-transparent white bg (not opaque)
- [ ] "Trusted by" logo strip is a subtle pale indigo band

---
description: Brand and UI/UX source of truth for Masumi, Sokosumi, CMO.XYZ and Sumico, Inc.
---

# Sumico, Inc. family

> **Disclaimer: names will change.** Some product names in this guide are being renamed. This file uses the current names until the changes go live. This document will reflect the changes when they are approved and live.
>
> | Current name | New name |
> |---|---|
> | Sokosumi | Marketing OS |
> | Masumi Protocol (the smart contract) | Masumi Standard |
> | Masumi Payment Service | Masumi Agent Wallet |
>
> Brand rules (logo, color, type, UI/UX) carry over to the new names. Wordmarks for both Sokosumi and Marketing OS are in `logos/`. Wordmarks for Masumi Standard and Masumi Agent Wallet are **Open**.

## Overview

This is the single source of truth for brand across **Masumi**, **Sokosumi**, **CMO.XYZ** and **Sumico, Inc.**, and for UI/UX. Masumi and Sokosumi share one set of UI rules (Section 1.10). CMO.XYZ has its own (Section 3.14).

- Designers, developers, and the website team build from this file.
- **Do not build against anything marked Open as final.**

### The three brands

- **Masumi** is the payment layer and the backend that powers Sokosumi.
- **Sokosumi** is the workplace OS and agent marketplace.
- **CMO.XYZ** is an autonomous marketing agent that runs on top of Sokosumi and Masumi.
- **Sumico, Inc.** has its own identity: a slanted 3 line S with a Garamond name, in 3 colourways (Section 4).

Masumi and Sokosumi share one brand system: one palette, one graphic language, and Inter. CMO.XYZ has its own branding and logos, so it has its own section (Section 3). All three use Iris Flower as the primary color. Masumi and Sokosumi share one set of UI/UX rules (Section 1.10), built on shadcn/ui, Tailwind, and Radix. CMO.XYZ has its own UI rules (Section 3.14), so Section 1.10 does not apply to it. CMO.XYZ uses Dela Gothic One and PP Mori (Section 3). CMO.XYZ is the only brand with a mascot and a named agent persona.

### How this file is organized

- **Overview (this part):** all three brands.
- **1. Masumi:** logo, color, typography, graphic language, UI/UX rules and extended guidelines. Sokosumi shares these.
- **2. Sokosumi:** what is specific to Sokosumi. It follows the shared parts in Section 1.
- **3. CMO.XYZ:** its own section, with its overview, brand identity, logo, mascot, UI and its own rules.
- **4. Sumico, Inc.:** its own section, with its 5 logo lockups, S mark, colourways, type, style sheet and social media files.
- **Governance, In process, Open decisions, Resources** come last.

### The Agentic family

The Agentic family has multiple logos. Masumi is the payment layer, Sokosumi is the workplace OS and agent marketplace, and CMO.XYZ is the autonomous marketing agent. Marketing OS is the upcoming name for Sokosumi. The slide follows this guide: Inter, the shared neutrals, the xl radius, and black logos only. The dashed lines mark each wordmark's x-height and baseline.

![The Agentic family logos](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/agentic-family-slide.png)

| Brand | Role | Logo |
|---|---|---|
| Masumi | Payment layer | ![Masumi](logos/masumi/masumi-logo-wordmark-black.svg) |
| Sokosumi | Workplace OS and agent marketplace | ![Sokosumi](logos/sokosumi/sokosumi-logo-wordmark-black.svg) |
| Marketing OS | Upcoming name for Sokosumi | ![Marketing OS](logos/marketing-os/marketing-os-wordmark-black.svg) |
| CMO.XYZ | Autonomous marketing agent | ![CMO.XYZ](logos/cmo-xyz/wordmark/cmo-xyz-dela-black.svg) |

The slide is `Sumico, Inc. Family Brand Guide Slides/agentic-family-slide.png` (16:9, 1920 by 1080 at 2x). Its editable source is `agentic-family-slide.html`.

### Telling the brands apart

With one shared palette, color does not separate the brands. These do:
- **Brand identity:** Masumi and Sokosumi share one. CMO.XYZ has its own branding and logos (Section 3).
- **Wordmark:** each brand has its own logo.
- **Mascot and agent persona:** Cuso belongs to CMO.XYZ only.
- **Density and surface:** Sokosumi is a dense, neutral-heavy team workspace. CMO.XYZ is lighter and more open.

### Status legend

| Label | Meaning |
|---|---|
| Locked | Decided. Build against it. |
| Working | In use, not final. Do not treat as final. |
| Open | Decision needed. Do not build against it. |
| Proposed | A default suggested by this draft. Needs approval. |

### Status at a glance

| Area | Masumi | Sokosumi | CMO.XYZ |
|---|---|---|---|
| Positioning | Locked | Locked | Locked |
| Voice and tone | TBD (Section 1.11.5) | TBD (Section 1.11.5) | Locked |
| Typeface | Locked (Inter) | Locked (Inter) | Locked (Dela Gothic One, PP Mori) |
| Color palette | Locked (shared) | Locked (shared) | Locked (white, black, Iris Flower) |
| Brand identity | Shared | Shared | Separate, in progress |
| Logo | Locked | Locked | Locked (primary lockup approved, primary wordmark Open) |
| Graphic language | None set (gradients, mockups) | None set (gradients, mockups) | None set (gradients, mockups) |
| Mascot and avatars | Not applicable | Not applicable | Locked (2D mascot), avatars Open |
| Dark mode | Locked, values open | Locked, values open | Locked, values open |
| Imagery, motion, templates, co-branding | TBD | TBD | TBD |
| UI/UX rules | Locked (shadcn/ui) | Locked (shadcn/ui) | Locked, separate (Section 3.14) |

### Naming rules

- Logos are lowercase: masumi, sokosumi, marketing os. In writing, brand names are capitalized like proper nouns: Masumi, Sokosumi, Marketing OS.
- The product name is written **CMO.XYZ** in capitals.
- Never abbreviate a brand name or add a suffix to it.

---

## 1. Masumi

### 1.1 Role and personality

Masumi is the payment layer. It is the foundation the other products stand on, so it should feel precise, calm, and trustworthy, with warmth from its color.

### 1.2 Logo

- **Wordmark.** Each brand has a wordmark. The symbol is a separate mark for small spaces.
- **Minimum size.** Wordmark: 14px tall on screen. The print minimum is **Open**.
- **Clearspace.** Keep clear space on all four sides of the wordmark. x is the width of the "s" in the wordmark. Below 30 px tall: 2x. Above 30 px tall: 1x. See Logo clearspace below.
- **On color.** On any colored or multicolored background, use black or white only.
- **Symbol.** Use the symbol only where there is no room for the full wordmark, and never when several brand symbols appear together.
- **In running text.** Write the brand name in the body typeface, in the same weight as the copy.
- **Placement.** Nine placements are allowed inside a defined space: center, top, or bottom on each axis.
- **Partnerships.** Use horizontal or vertical arrangements with the wordmark only. Size partner logos optically. Do not match their height or width to ours. See Logo spacing and Logo partnerships below.

### 1.3 Logo clearspace

Nothing enters the clear space around the wordmark: no text, no other logos, no page edge. The rule is shown on the Masumi wordmark. How x is measured on the Sokosumi, Marketing OS and CMO.XYZ wordmarks is **Open**.

| Wordmark height | Clear space |
|---|---|
| Below 30 px | 2x |
| Above 30 px | 1x |

![Logo clearspace, below 30 px height](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/logo-clearspace-below-30px.png)

![Logo clearspace, above 30 px height](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/logo-clearspace-above-30px.png)

The slides are in `Sumico, Inc. Family Brand Guide Slides/`. Their editable source is `sources/logo-clearspace-slide.html`. Open it with `#1` or `#2` at the end of the address for the 1x or 2x version.

### 1.4 Logo spacing

When two logos sit side by side or stacked, keep 2x of space between them. x is the width of the "s" in the wordmark. The space is the same in a horizontal and a vertical arrangement. **Proposed:** the 2x value is measured from the spacing in the original partnerships slide. Confirm it.

![Spacing between logos](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/logo-spacing.png)

The editable source is `logo-spacing-slide.html`.

### 1.5 Logo partnerships

When the Masumi logo sits next to a partner logo, size the partner logo optically so it carries the same visual weight as ours. Do not match height or width. Use a horizontal or vertical arrangement with the wordmark only.

![Logo partnerships: correct and incorrect sizing](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/logo-partnerships.png)

- **Correct (green check).** The partner logo is sized to look equal in weight to the wordmark, in a horizontal or a vertical arrangement.
- **Incorrect (x).** The partner logo is too small, or it is enlarged to match the width of the wordmark.
- The example partner logo is NMKR, taken from the original Agentic brand guidelines. The partner logo file is not included for now. The editable source is `sources/logo-partnerships-slide.html`.

### 1.6 Logo files

All files are in the `logos/` folder next to this file, one subfolder per brand. Black versions are for light backgrounds. White versions are for dark and colored backgrounds.

| Brand | File | Use |
|---|---|---|
| Masumi | `logos/masumi/masumi-symbol.svg` | Symbol. Favicon and avatar. |
| Masumi | `logos/masumi/masumi-logo-wordmark-black.svg` | Wordmark, black |
| Masumi | `logos/masumi/masumi-logo-wordmark-white.png` | Wordmark, white (PNG, no SVG yet) |
| Sokosumi | `logos/sokosumi/sokosumi-logo-wordmark-black.svg` | Wordmark, black |
| Sokosumi | `logos/sokosumi/sokosumi-logo-wordmark-white.svg` | Wordmark, white |
| Marketing OS | `logos/marketing-os/marketing-os-wordmark-black.svg` | Wordmark, black |
| Marketing OS | `logos/marketing-os/marketing-os-wordmark-white.svg` | Wordmark, white |

- **Symbol color.** The symbol file uses red `#FF003D`. This red is a logo color, not a palette color. The palette primary is Iris Flower `#FF51FF`.
- **Proportions.** The wordmark is about 6.5 to 1 (width to height).
- **Do not** recolor, outline, stretch, rotate, or add effects to any logo file.
- Marketing OS is the upcoming name for Sokosumi. Both sets are included until the rename goes live.
- CMO.XYZ has its own branding and logos. Its files are listed in Section 3, Logo.

### 1.7 Color (Masumi and Sokosumi)

![Masumi color palette](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/color-palette-slide.png)

The Masumi palette is the palette for Masumi and Sokosumi. CMO.XYZ takes Iris Flower from it (Section 3, Color). It runs from pink through red and yellow, with softer tones taken from traditional Japanese colors. The primary is Iris Flower. Every other palette color is secondary.

| Name | Hex | Role |
|---|---|---|
| Crimson Purple | #460A23 | Secondary |
| Scarlet | #FA140A | Secondary |
| Electric Pink | #FA008C | Secondary |
| Persimmon | #FF6400 | Secondary |
| **Iris Flower** | #FF51FF | **Primary** |
| Vivid Sakura | #FF6ED2 | Secondary |
| Sand | #D7BE8C | Secondary |
| Golden Yellow | #FFD300 | Secondary, also the warning color |
| Peach Blossom | #FFC8F0 | Secondary |

Colors are listed dark to light. Use the shared neutrals (Section 1.10.2) for everything else. Do not use the palette for status colors, except Golden Yellow as the warning color (Section 1.10.2).

### 1.8 Typography

Inter. The typeface, weights, typescale, alignment, and don'ts are in Section 1.10.3.

### 1.9 Graphic language and imagery

Applies to all three brands.

**Status:** Working. This section is intentionally bare bones. Rules are added as we go.

#### Confirmed
- **Gradients.** The only decorative graphic element. Built from the shared Masumi palette. Masumi and Sokosumi share the palette for gradients (Section 1.9, Gradient rules).
- **UI and product mockups.** All product shots and explanations of the product are mockups of the real UI.
- **The CMO.XYZ mascot and avatars,** for CMO.XYZ only (Section 3).

#### AI generated content
- AI generation is used widely. It is decided case by case.
- Label AI generated content where the country or platform requires it. Check the rules for the market before publishing.
- Keep the tool and the prompt for each generated asset.
- Who approves a use, and which markets require labels, is **Open**.

#### Not decided yet
- Photography and stock images
- Decorative grids
- Blur and glow effects
- Abstract art
- Realistic AI generated images (images that imitate real people, places, or products)

Until these are decided, check with brand and marketing before using any of them. They are tracked in Open decisions.

#### Gradient rules (TBD)
- Pairs: all brands draw gradient stops from the shared palette. Starting idea to confirm: Iris Flower to Vivid Sakura, Iris Flower to Crimson Purple, and Peach Blossom to Iris Flower.
- Allowed stops, angles, and direction: to define.
- Contrast: text on a gradient must still pass the targets in Section 1.10.11.
- Placement: backgrounds and hero areas. Never behind dense UI.

#### Mockup rules (TBD)
- Device frames, screen states, and example data: to define.
- Mockups show real product screens in light and dark themes.
- Use realistic, on-voice example content. No lorem ipsum.

### 1.10 UI/UX rules (Masumi and Sokosumi)

Every Masumi and Sokosumi product and surface follows these rules. CMO.XYZ has its own rules and is not covered here (Section 3.14). **shadcn/ui, with Kibo UI as an approved extension, is locked as the UI/UX standard.** Brand values come from the shared tokens.

#### 1.10.0 Implementation standard: shadcn/ui

**Status: Locked.** All web products use shadcn/ui as the component system. Material Design 3 is not used.

**Stack**
- **Components:** shadcn/ui, new-york style, neutral base, over Radix. Components live in each app's `components/ui/` folder and are configured by `components.json`.
- **Styling:** Tailwind CSS (v4, CSS-first). There is no JS config. Tokens are CSS variables in the app's `globals.css`, with a `.dark` class that redefines the same token names.
- **Icons:** the icon set is **Pending**.
- **Extensions:** Kibo UI (below).

**Rules**
- Reference semantic tokens (for example `bg-primary`, `text-muted-foreground`, `border-input`). Never hardcode hex, radius, or spacing.
- No opacity modifiers on color utilities. Use the opaque ramp steps or a named token.
- Edit token values in `globals.css`, not in components.
- Tokens are shared: Inter and the Masumi palette.

**Reference:** [shadcn/ui documentation](https://ui.shadcn.com/)

#### 🧩 Advanced SaaS Components: Kibo UI
We use **Kibo UI** as a supplementary component registry to bridge the gap between shadcn's core primitives and complex SaaS feature requirements. 
* **When to use:** Use Kibo UI when a feature demands specialized, high-tier interface elements missing from the standard shadcn catalog (e.g., advanced multi-step forms, multi-select components, interactive cards/decks, and compare sliders).
* **Architecture:** Because Kibo UI is built on the exact same foundation (Tailwind CSS + Radix UI), its components integrate natively with our existing `components.json` layout, automatically inheriting our global styling tokens and theme variables.
* **How to add:** 
  ```bash
  npx shadcn add https://kibo-ui.com<component-name>.json
  ```
  *(Note: Always verify the exact registry URL from the Kibo UI documentation before running the CLI command, and ensure the newly added component respects our local Tailwind configurations).*

Kibo UI components follow the same brand tokens, dark mode, and accessibility rules as everything else in this section.

shadcn/ui, Radix, and Tailwind are web only, so they do not cover native iOS and Android apps. Native mobile apps are planned. **Proposed:** use React Native Reusables, a shadcn style library, so the tokens carry over.

#### 1.10.1 Principles

1. **Show the data.** Anything the agent says is backed by data the user can see on screen.
2. **Fast to the first result.** Get people to a useful result in as few steps as possible.
3. **Ask once, ask well.** When information is missing, ask for it plainly, framed as getting better aligned.
4. **The person stays in control.** Anything an agent does on the user's behalf can be reviewed before it goes out.
5. **Calm by default.** Neutral surfaces, one primary color per screen, gradients used sparingly.
6. **One system.** A pattern that works in one brand works the same in the others.

#### 1.10.2 Colors

- Build every screen from the shared neutrals. Iris Flower is the single accent, in Masumi and Sokosumi. All other palette colors are secondary.
- Use one pink per view. Do not use Scarlet, Persimmon, or Golden Yellow for status.

**Neutral tones (blacks, grays, white)**

| Token | Hex |
|---|---|
| Black | #000000 |
| Neutral 950 | #0C0C0C |
| Neutral 900 | #171717 |
| Neutral 800 | #262626 |
| Neutral 700 | #404040 |
| Neutral 600 | #525252 |
| Neutral 500 | #737373 |
| Neutral 400 | #A3A3A3 |
| Neutral 300 | #D4D4D4 |
| Neutral 200 | #E5E5E5 |
| Neutral 100 | #F5F5F5 |
| Neutral 50 | #FAFAFA |
| White | #FFFFFF |

**Alpha tones (black at reduced opacity)**

| Token | Hex | Opacity |
|---|---|---|
| Alpha 10 | #000000 | 90% |
| Alpha 20 | #000000 | 80% |
| Alpha 30 | #000000 | 70% |
| Alpha 40 | #000000 | 60% |
| Alpha 50 | #000000 | 50% |
| Alpha 60 | #000000 | 40% |
| Alpha 70 | #000000 | 30% |
| Alpha 80 | #000000 | 20% |
| Alpha 90 | #000000 | 10% |
| Alpha 95 | #000000 | 5% |

- The alpha number plus the opacity always add up to 100, so Alpha 20 is 80% black.
- The source swatches label the last alpha tone "Alpha 10" a second time. It is named Alpha 95 here so the alpha number and the opacity add up to 100.
- Use the opaque neutral steps for UI. Use alpha tones only for overlays and scrims over imagery, and define them as named tokens (see Section 1.10.0).

**Light and dark themes (best case, from the tones above)**

| Role | Light | Dark |
|---|---|---|
| Page | White | Neutral 950 |
| Panel (borderless group) | Neutral 100 | Neutral 900 |
| Component on a panel | White with a border | Neutral 950 with a border |
| Border | Neutral 200 | Neutral 800 |
| Field border | Neutral 300 | Neutral 700 |
| Text | Neutral 900 | Neutral 50 |
| Muted text | Neutral 500 | Neutral 400 |
| Disabled text | Neutral 400 | Neutral 600 |
| Primary (Iris Flower) | #FF51FF | #FF51FF |
| Text on primary | Neutral 950 | Neutral 950 |
| Overlay scrim | Alpha 50 | Alpha 50 |

- This mirrors the three-layer page rule in Section 1.10.4.
- **Contrast check.** Iris Flower with Neutral 950 text is about 7.9 to 1, which passes. Iris Flower with white text is only about 2.7 to 1, which fails. So text on a primary fill is always Neutral 950, never white. Never set Iris Flower text on a white page. Use it for fills, accents, and active states.
- Iris Flower stays the same in light and dark. Never tint the neutrals toward pink.

- Semantic colors are separate from brand colors and are used only for status. Every status uses a symbol, never color alone:
  - **Positive (done, success):** green with a check mark.
  - **Warning or danger:** yellow with an exclamation mark (!).
  - **No, delete, and other destructive actions:** an X.
- Hex values (**Proposed**): green `#00D43B`, taken from the partnerships slide. Yellow `#FFD300`, Golden Yellow from the shared palette. The X uses Neutral 950. Hex values are set in `globals.css`.
- Status color coding (done, in progress, blocked) follows the task board and is the same in every module.
- **Never use color alone.** Pair status color with a label or icon.
- Text on color uses black or white, whichever passes contrast.
- Light and dark themes are both required (Locked). Define colors as tokens and redefine them per theme. Never hardcode a color in a component. Dark mode values are **Open**.

#### 1.10.3 Typography

The typographic system uses a very limited set of weights and styles. It should feel simple and carry gravitas.

![Typography](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-01-title.png)

**Typeface**

- Masumi and Sokosumi use Inter. CMO.XYZ uses Dela Gothic One and PP Mori (Section 3). Web fallback: system-ui, -apple-system, Segoe UI, sans-serif.

![Typeface: Inter](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-02-typeface.png)

**Weights**

| Weight | Value | Use |
|---|---|---|
| Inter Light | 300 | Use when more brand presence is needed. Reserved for primary headlines and impactful statements, such as hero sections and minimalist designs. It gives a delicate, airy feel without losing legibility. |
| Inter Regular | 400 | The workhorse. The primary choice for body text and interface text, for optimal readability in digital environments. A clean and approachable presence. |
| Inter Medium | 500 | Subtle emphasis. Subheadings and callouts where a touch of boldness is needed without overwhelming the design. Pairs with Regular. |
| Inter Semibold | 600 | Subtle emphasis, like Medium. Also used for headings inside product UI. |

- Light is never used for body text or small sizes.
- Medium and Semibold are used sparingly, to keep a cohesive visual flow with Regular.
- Do not mix weights inside one headline.

![Weights](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-03-weights.png)

**Typescale**

- The scale has 23 steps. The base size is 12px and the scale is pentatonic: the size doubles every five steps.
- Formula: a<sub>n</sub> = a<sub>0</sub> × r<sup>(n−1)</sup>, where a<sub>n</sub> is the type size, a<sub>0</sub> is the base size (12px), n is the step, and r = 2<sup>(1/5)</sup> ≈ 1.1487.
- Example: a<sub>15</sub> = 12 × 1.1487<sup>(15−1)</sup> ≈ 84px.
- For larger sizes, use the formula to create more harmonious sizes.
- The weight switches from Regular to Light at 20px.
- Line height can be adjusted when a layout needs it.

| Style | Type size | Line height | Letter spacing |
|---|---|---|---|
| Inter Regular | 6 | 8 | 0% |
| Inter Regular | 7 | 10 | 0% |
| Inter Regular | 8 | 12 | 0% |
| Inter Regular | 9 | 12 | 0% |
| Inter Regular | 10 | 14 | 0% |
| Inter Regular | 11 | 14 | 0% |
| Inter Regular | 12 | 16 | 0% |
| Inter Regular | 14 | 18 | 0% |
| Inter Regular | 16 | 20 | 0% |
| Inter Regular | 18 | 22 | 0% |
| Inter Light | 20 | 24 | 0% |
| Inter Light | 24 | 28 | -0.5% |
| Inter Light | 28 | 32 | -1% |
| Inter Light | 32 | 36 | -1.5% |
| Inter Light | 36 | 40 | -2% |
| Inter Light | 42 | 48 | -2.5% |
| Inter Light | 48 | 56 | -3% |
| Inter Light | 55 | 56 | -3% |
| Inter Light | 64 | 64 | -3.5% |
| Inter Light | 73 | 72 | -4% |
| Inter Light | 84 | 80 | -5% |
| Inter Light | 96 | 86 | -5% |
| Inter Light | 110 | 104 | -5% |

![Typescale](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-04-typescale.png)

**Product UI roles**

- **Proposed:** marketing and print use the typescale above. Product UI uses the Tailwind type scale (text-2xs through text-4xl) and the roles below. No arbitrary text sizes.
- Type roles follow Sokosumi's scale: display (Light 30px), heading (Semibold 18px), subheading (Semibold 16px), body (Regular 14px), label (Medium 12px), caption (Regular 12px), micro (Medium 11px, dense meta only).

**Alignment**

- Align type in two ways only: left-aligned or centered. Never right-align or force-justify type.
- The same goes for paragraphs.

![Alignment of headlines](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-05-alignment-headlines.png)

![Alignment of paragraphs](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-06-alignment-paragraphs.png)

**Rules**

- Sentence case everywhere. Never all caps for headlines.
- Keep line length near 65 to 75 characters.
- Use tabular numbers wherever digits line up in columns.
- Avoid extremely tall leading for both headings and body text.
- Avoid overly tight leading, with crashing ascenders and descenders, for both headings and body text.
- Avoid overly tight tracking, with crashing glyphs.
- Avoid overly wide tracking.
- Avoid mixed weights within a single headline.

![Typography don'ts](Sumico,%20Inc.%20Family%20Brand%20Guide%20Slides/typography-slide-07-donts.png)

#### 1.10.4 Layout

- **Product UI.** Breakpoints are Tailwind defaults: sm 640, md 768, lg 1024, xl 1280, 2xl 1536. Md is the main mobile and desktop split. Spacing uses the Tailwind 4px scale. App pages fill the width of the main area inside one shared gutter. Never hardcode spacing.
- **Page surfaces.** Three layers: a white page, a borderless light gray panel, and white components with a border on top. Never put a bordered component directly on the white page.
- **Marketing and print.** Use 2, 4, 6, 8, or 12 column grids chosen to fit the format. Margin equals twice the width of the wordmark's "s", and space between elements equals the margin. Visuals may bleed full width. Presentations use 26 rows.
- Align logo, type, and graphics to the grid.
- Segmented lines mark sections and anchor smaller elements such as cards.
- Navigation must be visible without scrolling. Primary actions such as connecting an account live near the top, never at the bottom of a page.
- Prefer tabs over stacked sections when a page has several views (for example Calendar, Drafts, Connected accounts).

##### The 20 UX laws

Apply these to every layout in every brand. Each row pairs the rule with the law behind it.

| # | Rule | Law | In practice |
|---|---|---|---|
| 1 | Reduce choices per screen | Hick's law | One primary action per view. Hide secondary options in menus. |
| 3 | Follow familiar patterns | Jakob's law | Use the conventions people know from other products. |
| 4 | Group related information | Law of proximity | Related items sit close. Unrelated items get more space. |
| 5 | Break content into chunks | Miller's law | Short groups and sections instead of long walls of fields or text. |
| 6 | Respond within 400 milliseconds | Doherty threshold | Show feedback right away. Use skeletons or progress when work takes longer. |
| 7 | Highlight the primary action | Von Restorff effect | The brand primary appears once per view, so it stands out. |
| 8 | Place key actions nearby | Minimize target distance | Put actions next to the thing they act on. |
| 9 | Put essentials first | Serial position effect | The most important items go first and last in lists and navigation. |
| 10 | End flows memorably | Peak-end rule | Finish with a clear, positive confirmation and a next step. |
| 11 | Show visible progress | Zeigarnik effect | Show steps, status, and what is left. |
| 12 | Simplify complex interfaces | Law of Pragnanz | Reduce each screen to its simplest readable form. |
| 13 | Use sensible defaults | Tesler's law | The system absorbs complexity. Prefill, preselect, and infer. |
| 14 | Prevent errors proactively | Error prevention | Constrain inputs, validate inline, and confirm destructive actions. |
| 15 | Make errors recoverable | Error recovery | Undo, edit, and cancel are always available. |
| 16 | Maintain pattern consistency | Law of similarity | Similar things look and behave the same across all products. |
| 17 | Connect related elements visually | Uniform connectedness | Use lines, borders, and containers to link related items. |
| 18 | Reduce task completion time | Parkinson's law | Set short, clear expectations. Remove steps that do not earn their place. |
| 19 | Reveal complexity gradually | Occam's razor | Show the simple view first. Details appear on demand. |
| 20 | Make completion feel closer | Goal-gradient effect | Show progress toward the end and start progress above zero. |

#### 1.10.5 Elevation and depth

- Borders first. Define regions with hairline borders.
- Shadows use Tailwind defaults and stop at shadow-lg, for floating overlays only. Overlays (menus, dialogs) use a scrim.
- No glow or blur effects.

#### 1.10.6 Shapes

- Use the radius scale: xs 2, sm 6, md 8, lg 10, xl 14, 2xl 16, and full for pills and avatars. Use the named classes (rounded-md, rounded-xl). Never hardcode a radius.
- Do not give every element the same radius.

#### 1.10.7 Components

**Buttons**
- Labels start with a verb, in sentence case, one to three words: "Schedule post", "Connect X".
- One filled primary button per view. Everything else is secondary or ghost. Avoid disabled buttons: keep them enabled and explain the problem when pressed.

**Forms and inputs**
- Labels sit above fields. A placeholder is an example, never the label.
- Use pickers and buttons instead of free typed dates and times. Do not use raw month/day/year text fields.
- Always show the time zone next to any date or time, and state whose time zone it is (the viewer's or the schedule's).
- Do not force classification before action. For example, a post does not need a project first: default to a general backlog and let people organize later.
- Show the platform and account being acted on at the moment of creating something.
- Validate inline, next to the field, and say how to fix it.

**Navigation**
- Name views for what they hold. Use "Drafts", not "Agenda".
- Do not repeat what is already on screen. Skip an "Upcoming" list when the calendar is visible.
- Default to the view people use most (for example month view for a calendar).

**Cards, lists, and tables**
- Cards group one object. Use dense bordered rows for long lists instead of many cards.
- Tables align numbers right and text left, and keep the header visible on scroll.
- Reuse the task board card style as the reference for new modules.

**Status chips**
- Short label, status color, optional icon. Same states and colors in every module.

**Empty states**
- An invitation, not an apology. Name the space, say what it holds in one line, and give one action.

**Loading and progress**
- Use skeletons for layout and a short sentence for agent work ("Drafting your posts"). Never leave a blank screen.

**Errors**
- Say what happened, then what to do. One or two sentences. No "Error:" prefix. Do not blame the user.

**Toasts and confirmations**
- Confirm with the result: "Post scheduled". Skip "successfully" and exclamation marks.
- Ask for confirmation before destructive actions, with the consequence stated.

**Dialogs**
- Use only when the user must decide before continuing. Focus moves into the dialog and returns on close.

#### 1.10.8 Agent patterns

These apply wherever an agent speaks or acts, in every brand.

- **Name.** Use the name the user gave their agent. Never a hardcoded name.
- **Data references.** A claim shows the data it comes from (a metric, a post, a page). Offer a way to open the source.
- **Missing information.** Ask directly, framed as getting better aligned. Never "I'm not sure" or "I think".
- **Approvals.** Anything that needs review lands in an Approvals area. Tell the user when something is waiting there.
- **Working state.** Show what the agent is doing and give a note when it is ready.
- **Reversibility.** Let people edit, delay, or cancel anything the agent has queued.
- **Tone.** Plain, short, direct. Follow the voice rules in Section 3 for CMO.XYZ and the same principles elsewhere.

#### 1.10.9 Iconography and imagery

- Use one icon family per product, outline style, consistent stroke. The icon set is **Pending**.
- Use gradients and UI mockups. Other imagery is not decided yet. See Section 1.9.
- Provide text alternatives for every meaningful image.

#### 1.10.10 Motion

- Press and hover feedback: 150ms, ease out. Enter animations: about 200ms. Animate transform and opacity, not layout.
- Name the properties you transition. Never use transition-all.
- Motion explains a change. Do not add decorative looping animation.
- Respect the reduced motion setting by removing non essential movement.

#### 1.10.11 Accessibility

- Target WCAG 2.2 AA.
- Text contrast 4.5:1, large text and interface elements 3:1.
- Every interactive element has a visible keyboard focus state and works without a mouse.
- Icon-only controls are at least 40px below md and 32px from md up. Use a larger hit area when the painted box is small.
- Do not rely on color, motion, or sound alone to carry meaning.
- Support zoom to 200% without loss of content.

#### 1.10.12 Content rules

- Sentence case. Verb first for actions.
- Short sentences and minimal fluff.
- CMO.XYZ copy: minimal to no em dashes or hyphens.
- Skip filler such as "simply" and "successfully".
- Dates, times, and currency follow the user's locale, with the time zone shown.

#### 1.10.13 Tokens and hand off

- All values are design tokens, named by role, not by color.
- All tokens (color, typeface, and the rest) are shared by Masumi and Sokosumi. CMO.XYZ's tokens are separate.
- A separate developer style guide covers code level detail. This file does not replace it.

### 1.11 Extended guidelines (TBD)

These areas are not decided yet. Each has a skeleton to fill in. Nothing here is final, and nothing should be built against it until the status changes.

#### 1.11.1 Imagery and iconography (TBD)

**Status:** TBD. Section 1.10.9 holds only the basics.

To define:
- **Icon style.** Outline or filled, stroke weight, corner treatment, grid size, and the icon set to use.
- **Icon color.** Neutral by default, brand primary for active states only.
- **Illustration rules.** Whether illustration is used at all, the style, and the palette.
- **Fallback visuals.** Gradients and UI mockups only (Section 1.9).
- **CMO.XYZ.** Mascot poses, agent avatars, and where the mascot may and may not appear.
- **Alt text and accessibility** for imagery.

#### 1.11.2 Motion (TBD)

**Status:** TBD. Section 1.10.10 holds the base motion rules. Brand specific motion is still to define.

To define:
- **Animated logo and icon.** The original guide mentioned an animated icon but gave no rules.
- **Gradient motion.** Whether gradients animate, and how.
- **Interface motion.** Page transitions, hover and press states, loading.
- **Agent working state.** How "the agent is working" is animated.
- **CMO.XYZ mascot motion.** Whether the mascot animates and how.
- **Reduced motion** behavior for each of the above.
- **Video and social motion.** Format, length, and safe areas.

#### 1.11.3 Templates (TBD)

**Status:** TBD. No templates are final.

To define, per template: format and size, grid, logo placement, type sizes, color usage, and an editable source file.
- Social posts
- Flier (print)
- Slide decks (26 row grid from the original guide)
- Email signatures
- Email and newsletter layouts
- Website page layouts
- Event and booth materials

#### 1.11.4 Partner and co-branding rules (TBD)

**Status:** TBD. The original guide had these and they were dropped.

Known so far. The visual rules are in Section 1 (Logo spacing and Logo partnerships):
- Partnerships use horizontal or vertical arrangements with the wordmark only.
- Size partner logos optically. Do not match their height or width to ours.
- Keep 2x between logos (Proposed).

To define:
- **Minimum size** for partner arrangements.
- **Divider style** between logos.
- **Order and hierarchy** when brands appear together.
- **Family co-branding.** How Masumi, Sokosumi, and CMO.XYZ appear together, and whether the mascot appears next to partner logos.
- **Partner color.** When partner colors may appear alongside ours.
- **Approval process** for partner use of our marks.

#### 1.11.5 Voice and tone for Masumi and Sokosumi (TBD)

**Status:** TBD. CMO.XYZ voice is locked (Section 3).

To define: personality, do and don't phrases, banned words, and example copy. Starting point to confirm: the CMO.XYZ principles of data over vibes, asking for missing information, and short plain sentences.

#### 1.11.6 Data visualization (TBD)

**Status:** TBD. Needed for CMO.XYZ analytics and Sokosumi dashboards.

To define: chart types, a chart color sequence from each brand palette, labeling, and light and dark theme behavior.

### 1.12 Do and don't

- Do keep the logo black or white on color.
- Do use gradients and UI mockups for visuals.
- Don't set the wordmark in all caps.

---

## 2. Sokosumi

### 2.1 Role and personality

Sokosumi is the workplace OS and agent marketplace. It is where people manage agents and tasks and discover specialized agents. It should feel capable and calm, and stay out of the way of the work.

### 2.2 Logo

Same rules as Masumi (Section 1, Logo).

### 2.3 Color

Sokosumi uses the shared Masumi palette (Section 1, Color) with Iris Flower as the primary. Everything else comes from the shared neutrals (Section 1.10.2). Sokosumi's earlier purple and blue are retired.

### 2.4 Color use

Sokosumi uses the Masumi colors for everything, including gradients. It has no separate brand palette. User-chosen theme colors, offered in the original guide, are not part of this version.

### 2.5 Typography

Inter. The typeface, weights, typescale, alignment, and don'ts are in Section 1.10.3.

### 2.6 Graphic language

See Section 1.9. Gradients use the shared Masumi palette.

### 2.7 Do and don't

- Do use the shared UI/UX rules (Section 1.10) for every screen.
- Do reuse the task board look (cards, status colors) as the reference for other modules.
- Don't use CMO.XYZ's mascot inside Sokosumi surfaces.

---

## 3. CMO.XYZ

> [!TIP]
> **See the visual brand guide:** [CMO.XYZ brand guide](https://masumi-network.github.io/Sumico-Inc-Family-Brand-Guide/sources/cmo-xyz-brand-guide.html). Every logo, colour, typeface, mascot pose and rule on one page. For the UI, see the [CMO.XYZ UI guide](https://masumi-network.github.io/Sumico-Inc-Family-Brand-Guide/UI/cmo-xyz-ui-guide.html).
>
> [![CMO.XYZ brand guide preview](sources/cmo-xyz-brand-guide-preview.png)](https://masumi-network.github.io/Sumico-Inc-Family-Brand-Guide/sources/cmo-xyz-brand-guide.html)
>
> The images in this section are screenshots of that guide. The text and tables next to them are the source of truth.

### 3.1 Overview

CMO.XYZ is an AI agent that automates a business's marketing, end to end, in one system. It is not a chatbot you prompt. It is not a stack of separate tools.

The brand feels plain, direct, and grounded in data. Confidence comes from doing the analysis, not from sounding clever. Light banter is fine. Never stiff and corporate, never crude.

### 3.2 Brand identity

CMO.XYZ is separate from the Masumi brand. It is getting its own branding and logos, so this section is its own source of truth.

- **Visual guide:** the [CMO.XYZ brand guide](https://masumi-network.github.io/Sumico-Inc-Family-Brand-Guide/sources/cmo-xyz-brand-guide.html) shows the approved logos, colour, type, mascot and usage rules.
- **Personality:** playful, smart, friendly.
- **Palette:** white, black and Iris Flower `#FF51FF`, in a white-led 60 / 30 / 10 balance.
- **Typefaces:** Dela Gothic One for headlines, PP Mori for body text. Product UI uses Inter (Section 3.14).
- **UI/UX:** separate from Masumi and Sokosumi, so Section 1.10 does not apply to it. Its own UI rules are **Locked** (Section 3.14).
- **Not inherited:** the Masumi logo rules (clearspace, spacing, partnerships in Section 1) do not apply to CMO.XYZ. It has its own clear space and minimum width (see Logo).

### 3.3 Logo (Locked)

**Primary logo:** `logos/cmo-xyz/SVG/cmo-xyz-lockup-mascot-top-outline-black.svg`, the go-to on white and Iris.

<img src="logos/cmo-xyz/SVG/cmo-xyz-lockup-mascot-top-outline-black.svg" width="320" alt="CMO.XYZ primary logo">

**Primary wordmark:** `logos/cmo-xyz/SVG/cmo-xyz-dela-sticker.svg`, the go-to on white.

**Primary icon:** the black-edge monogram on an Iris square. Use it for favicons, app icons and avatars. Ready-made files, from a 16 px favicon to a 512 px app icon, are in `logos/cmo-xyz/Favicon/`.

These rules come from the Logo Lineup and Logo Rules reviews. Use each logo only on the backgrounds, at the sizes and in the places listed. Sizes: L is heroes and posters, M is headers and posts, S is nav and avatars. Files in `logos/cmo-xyz/lockups/` and `logos/cmo-xyz/wordmark/` that are not listed here are not approved.

**Main logos.** First choice.

| Logo | File (`logos/cmo-xyz/SVG/`) | Backgrounds | Sizes | Use for |
|---|---|---|---|---|
| Mascot on top, outlined text, ground shadow | `cmo-xyz-lockup-mascot-top-outline-black.svg` | White (go-to), Iris (go-to), Photo or video* | L / M | site footer, slides, docs, merch, events, print |
| Stacked, outlined text, ground shadow | `cmo-xyz-lockup-stacked-text-outline-black.svg` | White (go-to), Iris (go-to), Photo or video* | M / S | app header, site header, site footer, social posts, email, slides, docs, merch, events, print |
| Wordmark, sticker outline | `cmo-xyz-dela-sticker.svg` | White (go-to), Iris, Photo or video* | M / S | app header, site header, site footer, social posts, ads, email, slides, docs, merch, events, print |

![Main logos: mascot on top, stacked and sticker wordmark, each on white, Iris and photo or video](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-logo-main.png)

**Supporting logos.** Use when a main logo does not fit the background or layout.

| Logo | File (`logos/cmo-xyz/SVG/`) | Backgrounds | Sizes | Use for |
|---|---|---|---|---|
| Mascot on top, filled, Black lines | `cmo-xyz-lockup-mascot-top-filled-black-on-white.svg`<br>`cmo-xyz-lockup-mascot-top-filled-black-on-iris.svg` | White, Iris | L / M | email, slides, docs |
| Mascot on top, filled, Iris lines | `cmo-xyz-lockup-mascot-top-filled-iris-on-white.svg` | White | M | merch, events |
| Mascot on top, inverted, Iris | `cmo-xyz-lockup-mascot-top-inverted-iris-on-black.svg` | Black | L / M | social posts, slides, docs, merch, print |
| Stacked, filled, Black lines | `cmo-xyz-lockup-stacked-text-filled-black-on-white.svg`<br>`cmo-xyz-lockup-stacked-text-filled-black-on-iris.svg` | White, Iris | M / S | social posts, ads, email, slides, docs, print |
| Stacked, filled, Iris lines | `cmo-xyz-lockup-stacked-text-filled-iris-on-white.svg` | White | M / S | site footer, social posts, slides, docs, merch, events, print |
| Stacked, inverted, Iris | `cmo-xyz-lockup-stacked-text-inverted-iris-on-black.svg` | Black | M / S | landing hero, site footer, social posts, ads, email, slides, docs, merch, events, print |
| Stacked, inverted, White | `cmo-xyz-lockup-stacked-text-inverted-white-on-black.svg`<br>`cmo-xyz-lockup-stacked-text-inverted-white-on-iris.svg` | Black, Iris | M / S | social posts, ads, email, slides, docs, merch, events, print |
| Wordmark, black | `cmo-xyz-dela-black.svg` | White, Iris | M / S | site header, site footer, social posts, ads, email, slides, docs, merch, events, print |
| Wordmark, iris | `cmo-xyz-dela-iris.svg` | White | M / S | site footer, social posts, ads, email, slides, docs, merch, events, print |
| Wordmark, white | `cmo-xyz-dela-white.svg` | Black | M / S | site header, site footer, social posts, ads, email, slides, docs, merch, events, print |

![Supporting logos: filled, inverted and plain wordmark versions with their backgrounds](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-logo-supporting.png)

**Small spaces.** Tight or tiny placements such as app icons.

| Logo | File (`logos/cmo-xyz/SVG/`) | Backgrounds | Sizes | Use for |
|---|---|---|---|---|
| Monogram, black edge (primary icon) | `cmo-xyz-lockup-monogram-black.svg` | Iris (go-to), Photo or video* | S | app icon, site footer, ads, email, slides, docs, merch, events, print |
| Monogram, iris edge | `cmo-xyz-lockup-monogram-iris.svg` | White, Black, Photo or video* | S | app icon, site footer, social posts, ads, email, slides, docs, merch, events, print |

![Small spaces: black-edge and iris-edge monograms on Iris, white, black and photo or video](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-logo-small-spaces.png)

**Special moments.** Campaigns, merch and launches.

| Logo | File (`logos/cmo-xyz/SVG/`) | Backgrounds | Sizes | Use for |
|---|---|---|---|---|
| Framed panel, black panel | `cmo-xyz-lockup-framed-black.svg` | White | M / S | site footer, social posts, ads, docs, merch, events, print |
| Framed panel, see-through panel (experimental, review before each use) | `cmo-xyz-lockup-framed-clear-black.svg` | White, Iris, Photo or video* | M / S | site footer, social posts, ads, slides, docs, merch, events, print |
| Framed panel, white panel | `cmo-xyz-lockup-framed-white.svg` | Black | M / S | site footer, social posts, ads, slides, docs, merch, events, print |
| Knockout block, black block (use sparingly, character needs refinement) | `cmo-xyz-lockup-block-black.svg` | White | M / S | site footer, social posts, ads, email, slides, docs, merch, events, print |
| Knockout block, white block (line work needs improving) | `cmo-xyz-lockup-block-white.svg` | Black | M / S | social posts, ads, slides, docs, merch, events, print |

![Special moments: framed panel and knockout block logos with their backgrounds](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-logo-special-moments.png)

**In reserve.** Approved, not in use yet.

| Logo | File (`logos/cmo-xyz/SVG/`) | Backgrounds | Sizes | Use for |
|---|---|---|---|---|
| Mascot on top, inverted, White | `cmo-xyz-lockup-mascot-top-inverted-white-on-black.svg`<br>`cmo-xyz-lockup-mascot-top-inverted-white-on-iris.svg` | Black, Iris | L / M | social posts, docs |
| Wordmark, sticker outline, Iris shadow (stroke needs adjusting) | `cmo-xyz-dela-iris-shadow-sticker.svg` | White, Black, Iris, Photo or video* | M / S | merch, events, print |

![In reserve: inverted white mascot on top and Iris shadow sticker wordmark](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-logo-in-reserve.png)

\* Photo or video placements need a review before each use.

- Do not recolor, stretch, rotate, or add effects to the logo files.
- Every approved file also has a transparent PNG, 3000 px wide, in `logos/cmo-xyz/PNG/`. Cut-out areas are see-through, so place each file on its approved background.
- The filled and inverted versions have one file per background. Use the file named for the background it sits on.
- The outline around Cuso is only for stickers, approved background images, the framed panel logos and the knockout block logos. On black, use the inverted, white versions (`cmo-xyz-lockup-stacked-text-inverted-white-on-black.svg`, `cmo-xyz-lockup-mascot-top-inverted-white-on-black.svg`), which have no outline.
- **Clear space (Approved):** keep 1x clear on every side, where x is the cap height of the C in the lockup's wordmark. Text, other logos and the edge of the layout stay outside it.
- **Minimum width (Approved):**

| Asset | Screen | Print |
|---|---|---|
| Mascot on top | 120 px | 30 mm |
| Mascot to the side (stacked), for horizontal spaces | 150 px | 40 mm |
| Wordmark | 80 px | 20 mm |
| Monogram | 24 px | 8 mm |

![Clear space of 1x around the lockup, and minimum widths for each logo](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-clear-space.png)

### 3.4 Product

A user registers, gives their domain, and the agent builds and runs the marketing strategy.

**In scope**
- Manages social media
- Creates and posts content
- Runs ads (Google and Meta)
- Handles website SEO
- Generates images and graphics

**Out of scope (roadmap)**
- Newsletter. It is not part of the current scope and must not be built or shown yet.

### 3.5 Primary users

- Solo founders
- Small businesses with no marketing team who want to put it on autopilot
- Builders

### 3.6 Agent naming

CMO.XYZ is the product name. The agent is called **Cuso**, the same name as the mascot.

- Every customer's agent is called Cuso. Customers can't rename it.
- Use "Cuso" wherever the agent is named, in the product, the marketing site and ads.

### 3.7 Voice and tone

These rules apply to all copy: onboarding, in-app messages, marketing site, ads, and error states.

1. **Reference data, not vibes.** Every claim the agent makes ties to actual data or prior context in view. Never invented confidence.
2. **Request missing information, do not hedge.** If the agent lacks something, it asks for it, framed as getting "better aligned". Never "I'm not sure" or "I think".
3. **Confidence comes from the analysis.** State the plain, obvious conclusion. No gimmicks, no performance, no forced cleverness.
4. **Light banter is fine.** Not stiff and corporate, not crude.
5. **Short sentences.** No rambling. Minimal fluff.
6. **Minimal to no em dashes or hyphens.**
7. **Banned words and phrases: none locked yet.** Flag anything that reads as hype or invented confidence for review.

Example responses from the current live build:

> "Here's my proposed strategy for you. Built from your setup answers and your shop data. I'll use it to guide every post, ad and email. Take a look, then I'll get started."

> "On it. I'll draft that now and put anything that needs approval in your Approvals. You'll get a note when it's ready."

### 3.8 Status

| Area | Status |
|---|---|
| Product and positioning | Locked |
| Voice and tone | Locked |
| Brand identity | Separate from the Masumi brand, in progress |
| Typeface | Locked (Dela Gothic One, PP Mori) |
| Colors | Locked (white, black, Iris Flower) |
| Logo | Locked |
| Agent avatars | Open |
| Graphic language | Follows Section 1.9 |
| UI/UX rules (layout, elevation, shapes, components) | Locked (Section 3.14) |

Do not invent brand colors. Do not treat any current build or demo colors as final. If a placeholder is needed to keep building, use a neutral system default and flag it clearly as temporary in code and comments.

Application specs for the website, the app, and the print flier are TBD (Section 1.11.3).

### 3.9 Typography

Headlines use Dela Gothic One. Body text uses PP Mori. Product UI uses Inter (Section 3.14). Use sentence case. PP Mori is a licensed font, so its files are not stored in this repo.

- **Dela Gothic One, headlines.** Keep it to short lines, since it gets heavy fast. Example: "Your marketing, handled."
- **PP Mori, body text.** Use sentence case. Example: "Built from your domain, your data and your goals."

| Style | Font | Size / line height (px) |
|---|---|---|
| Display | Dela Gothic One | 64 / 68 |
| Heading | Dela Gothic One | 40 / 44 |
| Subheading | Dela Gothic One | 24 / 30 |
| Body | PP Mori | 16 / 24 |
| Small | PP Mori | 13 / 18 |

![Typography: Dela Gothic One for headlines, PP Mori for body, and the type scale](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-type.png)

### 3.10 Color

CMO.XYZ brand work uses white `#FFFFFF`, black `#000000` and Iris Flower `#FF51FF`, balanced 60 / 30 / 10. Text on Iris Flower is black. The earlier exploration colors (coral, amber, cyan, blue, ink, and paper) are retired.

- Green, yellow and red are not brand colors. In the UI, green is good, yellow is a warning or needs you, and red is wrong (Section 3.14).
- CMO.XYZ leans on white surfaces, so it feels open and friendly.

| Name | Hex | Share |
|---|---|---|
| White | `#FFFFFF` | 60 |
| Black | `#000000` | 30 |
| Iris Flower | `#FF51FF` | 10 |

- **Text on Iris:** always black (7.9:1 contrast). White on Iris is only 2.7:1, so keep it off text.

![Colour: white #FFFFFF, black #000000, Iris #FF51FF, and black text on Iris](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-colour.png)

### 3.11 Mascot and avatars

**Meet Cuso.** Cuso is the cursor, and it's the agent's name. Every customer's agent is called Cuso. Customers can't rename it.

**Approved 2D mascot (Locked).** SVGs and transparent PNGs are in `Cuso 2D Mascot/`: 10 full-body poses, each with its variations.

| Pose | What he's doing | Folder |
|---|---|---|
| Walking | Mid stride, fist forward | `Cuso 2D Mascot/poses/walking/` |
| Pointing | Hand on hip, pointing to the side | `Cuso 2D Mascot/poses/pointing/` |
| Friendly | Waving | `Cuso 2D Mascot/poses/friendly/` |
| Thinking | Hand on chin, question mark | `Cuso 2D Mascot/poses/thinking/` |
| Researching | Holding a magnifying glass | `Cuso 2D Mascot/poses/researching/` |
| Idea | Finger up, light bulb | `Cuso 2D Mascot/poses/idea/` |
| Watching | Hands on hips, keeping an eye on things | `Cuso 2D Mascot/poses/watching/` |
| Angry | Fists clenched, steam puffs | `Cuso 2D Mascot/poses/angry/` |
| Confused | Scratching his head, question marks | `Cuso 2D Mascot/poses/confused/` |
| Correct | Holding up a check mark | `Cuso 2D Mascot/poses/correct/` |

Each pose folder has `svg/` and `png/` files in 4 versions: default, ground shadow, white outline, and ground shadow with white outline. White outline versions of all 10 are also in `Cuso 2D Mascot/sticker/`.

**Mascot rules**
- Cuso never wears gloves.
- Use approved poses only.
- Always show the full body. Head-only versions are not used (in the product UI, his face is used as a profile picture, Section 3.14).
- Never stretch or recolor Cuso.

![Mascot: Cuso and the 10 approved poses, with the mascot rules](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-mascot.png)

**Agent avatars (Open).** The earlier 3D profile pictures have been removed. Whether to make a new set from the approved 2D mascot is still to decide.

### 3.12 Graphic language

CMO.XYZ has no set graphic language. It follows Section 1.9: gradients and UI or product mockups, plus the mascot. The pixel treatment explored earlier is not adopted. Do not build permanent assets around it.

### 3.13 Do's and don'ts

- Do tie every claim the agent makes to actual data or prior context. Don't state anything with confidence that has no data behind it.
- Do ask for missing information, framed as getting "better aligned". Don't hedge with "I'm not sure" or "I think".
- Do call the agent Cuso everywhere. Don't offer a way to rename it, and don't use other names like "June".
- Do keep copy plain and short. Don't write long, rambling sentences or lean on em dashes and hyphens.
- Do use the approved logo files and the white, black and Iris Flower palette. Don't treat current demo colors as final.
- Don't build the newsletter. It is roadmap.

**Logo do's and don'ts**

| Do | Don't |
|---|---|
| Lead with the primary logo on white | Stretch it |
| Use the monogram when space is tight | Rotate it |
| On black, use the inverted, white version | Add a shadow |
| Put the black version on Iris | Use the black version on black |

![Logo do and don't examples: lead with the primary, use the monogram when tight, no stretching, rotating, shadows or black on black](CMO.XYZ%20Brand%20Guide%20Images/cmo-xyz-guide-do-and-dont.png)

### 3.14 UI (Locked)

Every CMO.XYZ screen follows these rules. They were approved piece by piece and replace Section 1.10 for CMO.XYZ. The text and tables are the source of truth, the images show them.

> [!TIP]
> **See the visual guide:** [CMO.XYZ UI guide](https://masumi-network.github.io/Sumico-Inc-Family-Brand-Guide/UI/cmo-xyz-ui-guide.html). It is one web page with every part, live, in light and dark.
>
> [![CMO.XYZ UI guide preview](UI/cmo-xyz-ui-guide-preview.png)](https://masumi-network.github.io/Sumico-Inc-Family-Brand-Guide/UI/cmo-xyz-ui-guide.html)

**To build with it:** load `UI/cmo-xyz-buttons.css` first, then `UI/cmo-xyz-ui.css`. Put `.cmo-light` or `.cmo-dark` on a parent to pick the theme.

#### The short version

- White, black and thin 1px lines do the work. Iris is the small signal.
- An **Iris shadow** means you can press it. A **black shadow** means you are here. Both are 3px, with no blur.
- **Green is good, yellow is a warning or needs you, red is wrong.** Always with a word or an icon.
- 6px corners. No pill shapes, no soft shadows, no gradients.
- Inter for the interface, Dela Gothic One for one big headline per screen.
- No box inside a box. Inside a card, split with a hairline.
- One primary action per area. Small actions are underlined words.
- Cuso shows his whole body on pages and only his face in messages.

**Jump to:** [Foundations](#3141-foundations) · [Actions](#3142-actions) · [Picking and moving](#3143-picking-and-moving) · [Input](#3144-input) · [Containers](#3145-containers) · [Feedback](#3146-feedback) · [Cuso and results](#3147-cuso-and-results) · [Final overview](#3148-final-overview)

#### 3.14.1 Foundations

##### States at a glance

What each thing looks like at each moment. Everything after this follows these 13.

| Use | Don't use |
|---|---|
| One clear change per state | A state shown by color alone, with no word |
| The same look for the same state everywhere | 2 states on one thing at the same time |
| One open card per screen | A hover look on something you can't press |

<details>
<summary><b>Every state</b> (13)</summary>

![States at a glance, every state in light and dark](UI/images/ui-states-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Resting | Nothing has happened yet | Outline | White, black in dark | Iris on buttons only |
| Pointer on it | The mouse is over something you can press | Outline | Light tint | Iris stays |
| Pressed | The mouse or finger is down | Outline | Darker tint | Gone, button sinks 3px |
| Typing | The cursor is in the field | 2px | White, black in dark | None |
| Picked | You chose it from a set | Outline | Light tint | None |
| Current | The page or step you are on | Outline | White, black in dark | Black, white in dark mode |
| Open now | Its details are showing in the side panel | Outline | White, black in dark | Black, white in dark mode |
| Needs you | Cuso is waiting for your answer | Outline | White, black in dark | Yellow circle |
| Problem | Something is wrong and can be fixed | Red | White, black in dark | Red icon and words |
| Not available | It can't be used yet | Same line, 35% | Same fill, 35% | None |
| Worked | It went through | Outline | White, black in dark | Green check |
| Empty | Nothing here yet | Dashed, grey | White, black in dark | None |
| Loading | Cuso is working on it | Dashed, grey | Grey bars | None |

</details>

##### Lines

1px lines, 6 kinds. The kind tells you what the box is for.

![Lines: light, dark, use and don't use](UI/images/ui-lines.png)

| Use | Don't use |
|---|---|
| 1px on every box, 2px only while typing, on the current tab and on a button reached with the Tab key | 3px borders, or 2px on a card |
| A hairline inside a card, and on optional fields | Full white outlines in dark mode |
| Dashed only when something is empty or on its way | A dark outline inside another dark outline |
| In dark mode, white at 45% so the line stays quiet | Iris as a line color, the notification number aside |
| Hairline boxes are all 32px tall, wide enough for their words |  |

<details>
<summary><b>Every kind</b> (7)</summary>

![Lines, every state in light and dark](UI/images/ui-lines-states.png)

| Kind | When | Line | Fill |
|---|---|---|---|
| Outline | It holds content or takes an action | Black, or white 45% in dark | - |
| Hairline | It is less important, or waits to be picked | Black 14%, or white 20% in dark | - |
| Dashed | Nothing is in it yet | Dashed, grey 50% | - |
| Outline and tint | You picked it | Black, or white 70% in dark | Light tint |
| Field line | You can type in it or tick it | Grey 50%, black when you use it | - |
| 2px | You are typing, or it's the current tab | Typing, the current tab, the Tab key | - |
| Red line | Something needs fixing | Red, with an icon and words | - |

</details>

##### Shadows

One hard shadow, 3px down and right, no blur. Iris means you can act. Black means you are here.

![Shadows: light, dark, use and don't use](UI/images/ui-shadows.png)

| Use | Don't use |
|---|---|
| Iris shadow on buttons that take an action | Soft or blurred shadows |
| Black shadow on where you are, white in dark mode | Iris shadow on a card, tab, nav item or underlined word |
| No shadow on everything else | A shadow on every card in a row |
|  | Any size other than 3px |

<details>
<summary><b>Every kind</b> (6)</summary>

![Shadows, every state in light and dark](UI/images/ui-shadows-states.png)

| Kind | When | Shadow |
|---|---|---|
| Iris | A button that takes an action: approve, start, add | 3px Iris |
| Iris, pressed | The mouse or finger is down | Gone, button sinks into it |
| Black | The open card, current page or current step | 3px black, white in dark |
| None | It shows something, or picks something | None |
| None, not available | A button that can't be used yet | None |
| Phone panel | The panel fills the screen | None. Back, top left |

</details>

##### Color

Black and white do the work. Iris is the small signal. Green is good, yellow is a warning, red is wrong.

![Color: light, dark, use and don't use](UI/images/ui-color.png)

| Use | Don't use |
|---|---|
| White 60, black 30, Iris 10 | Iris as a button fill, a card background or a tint in dark mode |
| Iris for the action shadow | White text on Iris |
| Black text on Iris | Pink text, except the notification number |
| Green on a dot or check, yellow and red on lines and icons | Color as the only signal |
|  | Yellow words, they are too hard to read |
|  | Green, yellow and red as a big fill |

| Spec | Value |
|---|---|
| Green | #1E9E4A, #2BC25E in dark |
| Yellow | #FFCC00 |
| Red | #C4162A, #FF6B7A in dark |
| Muted text | Black 62%, white 66% in dark |

<details>
<summary><b>Every state</b> (8)</summary>

![Color, every state in light and dark](UI/images/ui-color-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Approved | You said yes | Outline | White, black in dark | Iris circle, white check |
| Saved | It worked | Outline | White, black in dark | Green check |
| Going well | All on plan | Hairline | None | Green dot |
| Warning | It works, but not for long | Yellow | White, black in dark | Yellow triangle |
| Wrong | It stopped | Red | White, black in dark | Red triangle and title |
| Wrong in a field | It can't be read | Red | White, black in dark | Red triangle and words |
| Action | You can press it | Outline | White, black in dark | Iris shadow |
| Progress | Cuso is working | Outline | Iris | Iris fills the thin bar |

</details>

##### Type

One loud headline per screen. Everything else is quiet Inter.

![Type: light, dark, use and don't use](UI/images/ui-type.png)

| Use | Don't use |
|---|---|
| One big headline per screen | All caps labels |
| Sentence case everywhere | 2 headline styles on one screen |
| 14px body, 12px labels, nothing smaller | Values bigger than 16px inside a card |
| Numbers as digits | Text under 12px |

| Spec | Value |
|---|---|
| Headline | Dela Gothic One, 32px, 40px on home |
| Section title | Inter 600, 16px |
| Value | Inter 700, 16px |
| Body | Inter 400, 14px |
| Label | Inter 500, 12px |

##### Spacing, corners and layers

White page, outlined cards. The grey tray groups cards that belong together.

![Spacing, corners and layers: light, dark, use and don't use](UI/images/ui-space.png)

| Use | Don't use |
|---|---|
| 4, 8, 12, 16, 24, 32 or 48px | A tray behind one card, a form or a chat |
| 16px inside cards, 12px between them | Round pill shapes |
| A tray when 2 or more cards belong together | A tray inside a tray |
|  | Mixed corner sizes on one screen |

| Spec | Value |
|---|---|
| Buttons, fields, cards | 6px corners |
| Tray | 12px corners, 12px inside |

<details>
<summary><b>Every case</b> (8)</summary>

![Spacing, corners and layers, every state in light and dark](UI/images/ui-space-states.png)

| Case | When | Fill |
|---|---|---|
| Set of cards | Cards of the same kind, like the Brand tiles | Tray |
| Cards and a side panel | The panel belongs to the open card | One tray holds both |
| Dashboard | Cards side by side on Today | Tray |
| One card alone | A post to approve, a pop up | No tray |
| Form or settings | Fields down the page | No tray |
| Chat | Messages | No tray |
| Calendar or table | It has its own outline | No tray |
| Inside a card | Split with a hairline | No tray |

</details>

##### Icons

Simple 1.5px outline icons, the same color as the text beside them.

![Icons: light, dark, use and don't use](UI/images/ui-icons.png)

| Use | Don't use |
|---|---|
| 16px in buttons and nav, 20px on their own | Emoji |
| Round line ends | Filled icons, status marks aside |
| A word next to the icon when there is room | Iris icons, the approved check aside |
|  | An icon alone when the meaning is a guess |

| Spec | Value |
|---|---|
| Stroke | 1.5px |
| Sizes | 16px and 20px |
| Triangle | 20px or more |

##### Cuso in the product

Whole body with no box on pages. Just the face in messages and anywhere he needs a profile picture.

![Cuso in the product: light, dark, use and don't use](UI/images/ui-cuso.png)

| Use | Don't use |
|---|---|
| Whole body on pages, no box | The body cropped into a circle |
| The face only as a profile picture | The whole head as a profile picture |
| A pose or face that matches what he is doing | Recolored, stretched or redrawn |
| A box only when the background is busy | More than one whole body on a page, the chat header aside |

| Spec | Value |
|---|---|
| Whole body | 64px or more |
| Face | 32px to 64px |
| Space around it | About a fifth of the frame on each side |
| Face corners | 6px square, or a circle |

**Which pose for which moment**

| Moment | Pose |
|---|---|
| Says hi | Friendly |
| Reading | Researching |
| Planning | Thinking |
| Found something | Idea |
| Done | Correct |
| Needs you | Confused |

**Faces to pick in settings.** 6 faces, each on an Iris square: Cool, Friendly, Excited, Curious, Worried and Fired up (the angry face). The picked face shows beside every message Cuso sends.

<details>
<summary><b>Every use</b> (5)</summary>

![Cuso in the product, every state in light and dark](UI/images/ui-cuso-states.png)

| Use | When | Line | Fill | Also |
|---|---|---|---|---|
| Whole body | Dashboards, empty pages, loading | None | None | White outline in dark |
| Square face | Messages and comments, the default | Outline | Iris | 6px corners |
| Round face | Where the other app makes it round, like X | Outline | Iris | Circle |
| In a box | Only over a photo or a busy background | Outline | White | 6px corners |
| Picking a face | In settings, 6 to choose from | Hairline, outline when picked | Iris on all 6 | Picked one has a bold name |

</details>

#### 3.14.2 Actions

##### Buttons

White, outlined, Iris shadow. Press it and it sinks.

![Buttons: light, dark, use and don't use](UI/images/ui-buttons.png)

| Use | Don't use |
|---|---|
| Iris shadow on every button that takes an action | Iris or black as the fill |
| A bolder label on the primary one | A shadow on a disabled button |
| A verb that says what happens: Approve plan | Vague labels like Submit or OK |
| One primary per screen area | Pill shaped buttons |

| Spec | Value |
|---|---|
| Height | 40px |
| Corners | 6px |
| Shadow | 3px 3px 0 Iris |
| Label | Inter 600, primary 700 |

| Type | Use | Shadow | When selected |
|---|---|---|---|
| Primary | The main action, like "Sign and start" | Iris | Not used |
| Secondary | Other actions, like "Connect X" | Iris | Not used |
| Icon button | An action shown as an icon, like add | Iris | Not used |
| Nav item | Moving between pages | None | Outline and black shadow |
| Toggle chip | Turning a filter or option on and off | None | Outline and tint |

| Part | Light | Dark |
|---|---|---|
| Padding | 16px sides, nav and chips 12px, icon buttons 40 × 40 | Same |
| Height | 40px, chips 32px | Same |
| Line | 1px black | 1px white at 45%, 70% on hover and selected |
| Fill | White | #0E0E0E |
| Label | Inter 14px, 600. Primary 700. Chips 13px, 500 | Same |
| Pointer on it | #F2F2F2 tint | #1A1A1A tint |
| Pressed | Moves 3px down and right, shadow gone, #E6E6E6 | Same move, #262626 |
| Not available | 35% opacity, no shadow | Same |

<details>
<summary><b>Every state</b> (4)</summary>

![Buttons, every state in light and dark](UI/images/ui-buttons-states.png)

| State | When | Line | Fill | Shadow |
|---|---|---|---|---|
| Resting | Ready to press | Outline | White, black in dark | Iris |
| Pointer on it | The mouse is over it | Outline | Light tint | Iris |
| Pressed | The mouse or finger is down | Outline | Darker tint | Gone, sinks 3px |
| Not available | Something is missing first | 35% | 35% | None |

</details>

##### Buttons in use

Every button has an icon for what it does. Small actions are underlined words.

![Buttons in use: light, dark, use and don't use](UI/images/ui-btnuse.png)

| Use | Don't use |
|---|---|
| Icon first, then the word | 4 or more buttons in a row |
| Arrow after the word when it moves you forward | 2 primary buttons side by side |
| Underlined words for Edit, Details, Cancel, Go back | An icon with no word |
| Name what gets deleted, then confirm it | Red or Iris for delete |

| Spec | Value |
|---|---|
| Icon | 16px, 8px gap |
| Inside a card | 12px, light, 1px underline |
| Way out | 13px, 1px underline |
| Tab key | 2px line |

<details>
<summary><b>Every state</b> (7)</summary>

![Buttons in use, every state in light and dark](UI/images/ui-btnuse-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Ready | You can press it | Outline | White, black in dark | Iris shadow |
| Working | You pressed it, Cuso is on it | 35% | 35% | Icon spins, label changes |
| Approved | The button goes, this takes its place | Outline | White, black in dark | Iris circle, white check |
| Deleting | It removes something | Outline | White, black in dark | Iris, named and confirmed |
| Small action | Inside a card | 1px underline | - | Small and light |
| Small action, pointer on it | The mouse is over it | 1px underline | - | Full black |
| Tab key on it | You got here with the keyboard | 2px instead of 1px | White, black in dark | Iris stays |

</details>

##### Text links

Underlined, same color as the text. They take you somewhere or show a source.

![Text links: light, dark, use and don't use](UI/images/ui-links.png)

| Use | Don't use |
|---|---|
| Going to another page | Actions that change something |
| Sources and small print | Iris links |
| 1px underline | Click here as the words |

<details>
<summary><b>Every state</b> (2)</summary>

![Text links, every state in light and dark](UI/images/ui-links-states.png)

| State | When | Line |
|---|---|---|
| Resting | Part of a line of text | 1px underline |
| Pointer on it | The mouse is over it | 2px underline |

</details>

#### 3.14.3 Picking and moving

##### Side menu

The page you are on gets the black shadow. No Iris here.

![Side menu: light, dark, use and don't use](UI/images/ui-nav.png)

| Use | Don't use |
|---|---|
| Icon and word together | Iris shadow or Iris fill on the current page |
| One current item | Icons with no words |
| 40px tall rows | More than 10 items |

<details>
<summary><b>Every state</b> (4)</summary>

![Side menu, every state in light and dark](UI/images/ui-nav-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Resting | A page you aren't on | None | None | None |
| Pointer on it | The mouse is over it | None | Light tint | None |
| Pressed | The mouse or finger is down | None | Darker tint | Moves 1px |
| Current page | You are on this page | Outline | White, black in dark | Black, white in dark |

</details>

##### Steps

Where you are in setup. Done gets a check, now gets picked, next stays light.

![Steps: light, dark, use and don't use](UI/images/ui-steps.png)

| Use | Don't use |
|---|---|
| 3 to 5 steps | Iris fill on the current step |
| A check on finished steps | Steps you can press that look like buttons |
| One word per step | More than 5 steps |

<details>
<summary><b>Every state</b> (3)</summary>

![Steps, every state in light and dark](UI/images/ui-steps-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Done | You finished it | Outline | None | Gets a check |
| Current | You are doing it now | Outline | White, black in dark | Black shadow, bold |
| Next | You haven't reached it | Hairline | None | Grey text |

</details>

##### Tabs

Switch the view inside one page.

![Tabs: light, dark, use and don't use](UI/images/ui-tabs.png)

| Use | Don't use |
|---|---|
| 2 to 5 short labels | Tabs that jump to another page |
| Same kind of content in each | Boxes around each tab |
| Black underline on the current one | Iris underline |

<details>
<summary><b>Every state</b> (3)</summary>

![Tabs, every state in light and dark](UI/images/ui-tabs-states.png)

| State | When | Line | Also |
|---|---|---|---|
| Resting | A view you aren't looking at | None | Grey text |
| Pointer on it | The mouse is over Month | None | Full strength text |
| Current | You are looking at Month | 2px underline | Bold text |

</details>

##### Chips

Pick a pace, a filter or a channel.

![Chips: light, dark, use and don't use](UI/images/ui-chips.png)

| Use | Don't use |
|---|---|
| Filters and short choices | Iris shadow |
| Outline and tint when picked | Long sentences |
| 2 to 6 in a row | Chips for yes or no, use a switch |

<details>
<summary><b>Every state</b> (5)</summary>

![Chips, every state in light and dark](UI/images/ui-chips-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Resting | You could pick it | Hairline | White, black in dark | None |
| Pointer on it | The mouse is over it | Hairline | Light tint | None |
| Pressed | The mouse or finger is down | Hairline | Darker tint | Moves 1px |
| Picked | It's your choice | Outline | Light tint | Bolder |
| Not available | Your plan doesn't have it | 35% | 35% | None |

</details>

##### Checkbox, radio and switch

Checkbox for many, radio for one, switch for on and off right away.

![Checkbox, radio and switch: light, dark, use and don't use](UI/images/ui-choice.png)

| Use | Don't use |
|---|---|
| The whole row is clickable | A switch that needs a Save button |
| Square corners on checkboxes and switches | Radio with one option |
| Words that read true when it is on | Double negatives like Turn off no posts |

| Spec | Value |
|---|---|
| Checkbox | 18px, 4px corners |
| Switch | 36 by 20px, 6px corners |
| Touch area | At least 40px on phones |

<details>
<summary><b>Every state</b> (4)</summary>

![Checkbox, radio and switch, every state in light and dark](UI/images/ui-choice-states.png)

| State | When | Line | Fill |
|---|---|---|---|
| Off | You haven't picked it | Field line | White, black in dark |
| Pointer on it | The mouse is over the row | Outline | White, black in dark |
| On | You picked it | Outline | Light tint, plus the mark |
| Locked | It can't be changed | 35% | 35% |

</details>

##### Dropdowns

One box. It grows down to show the choices.

![Dropdowns: light, dark, use and don't use](UI/images/ui-menu.png)

| Use | Don't use |
|---|---|
| 5 or more choices | A second box floating under the first |
| One box, with a hairline under the top row | 2 choices, use chips |
| Rolling over highlights, nothing else | Menus inside menus |
| Delete last, under its own line | A soft shadow |
| Icons in action menus only | Checks or X marks that appear when you roll over |

<details>
<summary><b>Every state</b> (5)</summary>

![Dropdowns, every state in light and dark](UI/images/ui-menu-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Closed | Waiting for you to open it | Field line | White, black in dark | Arrow down |
| Pointer on it | The mouse is over it | Outline | White, black in dark | Arrow down |
| Open | You opened it | Outline around all of it | White, black in dark | Arrow up |
| Pointer on a row | The mouse is over YouTube | None | Light tint | Nothing else |
| Picked row | LinkedIn is your choice | None | None | Bold word |

</details>

#### 3.14.4 Input

##### Text fields

Label on top, 1px line, one short hint.

![Text fields: light, dark, use and don't use](UI/images/ui-fields.png)

| Use | Don't use |
|---|---|
| A label that stays visible | The placeholder as the label |
| Examples in the placeholder | Iris around the field |
| An error that says how to fix it | Errors like Invalid input |

| Spec | Value |
|---|---|
| Height | 40px |
| Line | 1px, 2px while typing |
| Corners | 6px |

<details>
<summary><b>Every state</b> (7)</summary>

![Text fields, every state in light and dark](UI/images/ui-fields-states.png)

| State | When | Line | Fill |
|---|---|---|---|
| Empty | Nothing typed yet | Field line, grey | White, black in dark |
| Optional | They can skip it | Hairline | White, black in dark |
| Pointer on it | The mouse is over it | Outline | White, black in dark |
| Typing | The cursor is in it | 2px | White, black in dark |
| Filled | You moved on | Field line, grey | White, black in dark |
| Problem | It can't be read | Red, icon and words | White, black in dark |
| Locked | Set somewhere else | 35% | 35% |

</details>

##### Field with a button

The first thing people do: hand over their website.

![Field with a button: light, dark, use and don't use](UI/images/ui-ask.png)

| Use | Don't use |
|---|---|
| Button right of the field, under it on phones | The button inside the field |
| Both 40px tall | 2 fields before the first result |
| One line of help below |  |

<details>
<summary><b>Every state</b> (4)</summary>

![Field with a button, every state in light and dark](UI/images/ui-ask-states.png)

| State | When | Line | Fill | Shadow |
|---|---|---|---|---|
| Empty | You just landed | Field line | White, black in dark | Iris on the button |
| Typing | The cursor is in the field | 2px | White, black in dark | Iris on the button |
| Reading | You pressed Start | 35% | 35% | None |
| Problem | The site didn't open | Red | White, black in dark | Iris on the button |

</details>

##### Quick questions

Cuso asks one thing at a time. Tick the answers, then Next.

![Quick questions: light, dark, use and don't use](UI/images/ui-quick.png)

| Use | Don't use |
|---|---|
| Checkboxes for the answers | A row of buttons as answers |
| One question at a time | A long form |
| Always offer Not sure | Asking for what is already on the site |

<details>
<summary><b>Every state</b> (3)</summary>

![Quick questions, every state in light and dark](UI/images/ui-quick-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Asking | Nothing ticked yet | Outline | White, black in dark | Next is off |
| Answering | You ticked one | Outline | White, black in dark | Iris on Next |
| Answered | You pressed Next | Hairline | White, black in dark | None |

</details>

#### 3.14.5 Containers

##### Cards

A bold title, one line, one quiet line. Details opens the rest.

![Cards: light, dark, use and don't use](UI/images/ui-cards.png)

| Use | Don't use |
|---|---|
| Title bold, top left | A card inside a card inside a card |
| Details small and light, top right | Full buttons or bold actions in a small card |
| Two short lines at most | Colored card backgrounds |
| The source lives inside Details | Huge numbers |
| Black shadow only on the open one | A box inside a box, tags included |

| Spec | Value |
|---|---|
| Title | Inter 600, 15px |
| Line | Inter 400, 14px |
| Quiet line, Details | 12px and 13px, muted |
| Inside | 16px |

<details>
<summary><b>Every state</b> (6)</summary>

![Cards, every state in light and dark](UI/images/ui-cards-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Resting | Filled in and closed | Outline | White, black in dark | None |
| Pointer on it | The mouse is over the card | No change | No change | Details goes full black |
| Open now | Its details are in the side panel | Outline | White, black in dark | Black on the card |
| Needs you | Cuso isn't sure | Outline | White, black in dark | Yellow circle, no box |
| Loading | Cuso is still reading | Dashed, grey | Grey bars | None |
| Empty | Nothing found | Dashed, grey | White, black in dark | None, Add is underlined |

</details>

##### Side panel

Details open beside the page, so the cards stay in view.

![Side panel: light, dark, use and don't use](UI/images/ui-panel.png)

| Use | Don't use |
|---|---|
| Title, Hide details, then the rest | A panel on top of a panel |
| Edit next to the thing it edits | Covering the whole page on desktop |
| A source link and a way to correct Cuso | Hiding the source |

| Spec | Value |
|---|---|
| Width | 320 to 400px |
| Phone | Full screen, Back on top |

<details>
<summary><b>Every state</b> (4)</summary>

![Side panel, every state in light and dark](UI/images/ui-panel-states.png)

| State | When | Line | Also |
|---|---|---|---|
| Reading | You opened a card | Hairline between items | None, Edit is underlined |
| Editing | You pressed Edit | 2px on the field | Iris on Save |
| Saved | You pressed Save | Hairline | None |
| Phone | It fills the screen | None | Back, top left |

</details>

##### Pop up

Only for a yes or no that cannot be missed.

![Pop up: light, dark, use and don't use](UI/images/ui-modal.png)

| Use | Don't use |
|---|---|
| Say what happens, with the number | Pop ups on page load |
| Name the button after the action | Long forms |
| One button to go ahead, one underlined way out | Are you sure? with Yes and No |

<details>
<summary><b>Every state</b> (2)</summary>

![Pop up, every state in light and dark](UI/images/ui-modal-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Asking | Before something big | Outline | White, black in dark | Iris on Approve only |
| Working | You pressed Approve | Outline | White, black in dark | None |

</details>

##### Tables and lists

Hairlines between rows. No boxes around cells.

![Tables and lists: light, dark, use and don't use](UI/images/ui-table.png)

| Use | Don't use |
|---|---|
| Words left, numbers right | Striped rows |
| Hairline rows | Lines between columns |
| Scroll sideways on phones | Centered numbers |

<details>
<summary><b>Every state</b> (3)</summary>

![Tables and lists, every state in light and dark](UI/images/ui-table-states.png)

| State | When | Line | Fill |
|---|---|---|---|
| Resting | A row in the list | Hairline above | None |
| Pointer on it | The mouse is over the row | Hairline above | Light tint |
| Needs you | It waits for your yes | Outline on the tag | None |

</details>

##### Calendar

One outline around the week, hairlines between days.

![Calendar: light, dark, use and don't use](UI/images/ui-cal.png)

| Use | Don't use |
|---|---|
| Channel and time on each post | A color per channel |
| The word Nothing on quiet days | Dark lines between days |
| Today gets a light Iris tint, grey in dark mode | More than 3 posts showing in a day |

<details>
<summary><b>Every state</b> (6)</summary>

![Calendar, every state in light and dark](UI/images/ui-cal-states.png)

| State | When | Line | Fill | Shadow |
|---|---|---|---|---|
| Draft | Cuso is still writing it | Dashed, grey | White, black in dark | None |
| Needs you | It waits for your yes | Outline | White, black in dark | None |
| Scheduled | You approved it | Hairline | White, black in dark | None |
| Posted | It's live | Hairline | Light tint | None |
| Open now | Its details are in the panel | Outline | White, black in dark | Black |
| Today | The current day | Hairline between days | Iris tint, grey in dark | None |

</details>

#### 3.14.6 Feedback

##### Status and tags

A word first. The dot only helps.

![Status and tags: light, dark, use and don't use](UI/images/ui-status.png)

| Use | Don't use |
|---|---|
| 1 or 2 words | A dot with no word |
| Green dot for good, yellow circle for needs you | Tags with a colored fill |
| Outline on the one that needs you, no box when it sits in a card | Tags you can press, use chips |

<details>
<summary><b>Every state</b> (4)</summary>

![Status and tags, every state in light and dark](UI/images/ui-status-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| On schedule | All is going to plan | Hairline | None | Green dot |
| Needs you | Cuso waits for you | Outline | None | Yellow circle |
| Draft | Cuso is still working | Hairline | None | Open dot |
| Posted | It's live | Hairline | None | Check |

</details>

##### Messages

Say what happened and what to do next.

![Messages: light, dark, use and don't use](UI/images/ui-toast.png)

| Use | Don't use |
|---|---|
| Plain words, one line | Oops or sorry |
| An underlined action when they can fix it | Error codes |
| Problems stay until fixed | Messages that vanish before you can read them |

<details>
<summary><b>Every state</b> (4)</summary>

![Messages, every state in light and dark](UI/images/ui-toast-states.png)

| State | When | Line | Also |
|---|---|---|---|
| Good news | Something worked | Outline | Iris circle and white check for approved, green for the rest |
| For your information | Nothing to do | Hairline | Info icon |
| Warning | It works, but not for long | Yellow | Yellow triangle |
| Wrong | It stopped, you can fix it | Red | Red triangle and title, stays until fixed |

</details>

##### Notifications

One place for everything that needs you, newest problem first.

![Notifications: light, dark, use and don't use](UI/images/ui-notif.png)

| Use | Don't use |
|---|---|
| Red is wrong, yellow needs you, Iris is approved, green is good | The same thing in 3 places |
| One thing to do per row | Rows with nothing to do or know |
| Bold until you have read it | A number for old news |
| A number only when something is new |  |

| Spec | Value |
|---|---|
| Dot | 8px, filled |
| Number | 18px circle, 1px Iris line, Iris number |

<details>
<summary><b>Every state</b> (5)</summary>

![Notifications, every state in light and dark](UI/images/ui-notif-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| New | You haven't read it | Hairline below | None | Bold title |
| Read | You opened it | Hairline below | None | Normal weight |
| Pointer on it | The mouse is over the row | Hairline below | Light tint | None |
| In the menu | 3 are new | None | None | Iris number, Iris line |
| All done | Nothing new | Dashed, grey | White, black in dark | None |

</details>

##### Loading and progress

Show what Cuso is doing, with real steps.

![Loading and progress: light, dark, use and don't use](UI/images/ui-load.png)

| Use | Don't use |
|---|---|
| Real counts: 3 of 5 | Fake percentages |
| Dashed boxes where results will land | A thick bar, or a bar in any other color |
| Show each result when it is ready | A spinner alone for more than 2 seconds |

| Spec | Value |
|---|---|
| Bar | 6px tall, 1px line |

<details>
<summary><b>Every state</b> (3)</summary>

![Loading and progress, every state in light and dark](UI/images/ui-load-states.png)

| State | When | Line | Fill |
|---|---|---|---|
| Waiting | Cuso hasn't started it | Dashed, grey | White, black in dark |
| Working | Cuso is on it now | Outline on the bar | Iris fills up |
| Done | The result is in | Outline | White, black in dark |

</details>

##### Empty and lost

Cuso, one line and one button.

![Empty and lost: light, dark, use and don't use](UI/images/ui-empty.png)

| Use | Don't use |
|---|---|
| Say what will show up here | A blank box |
| One action | Jokes when something broke |
| A pose that fits | 2 Cusos |

##### Tooltips

A few words that appear when you point at a button, or reach it with the Tab key.

![Tooltips: light, dark, use and don't use](UI/images/ui-tip.png)

| Use | Don't use |
|---|---|
| Any button that does more than one thing | Dots or 3 lines with no word |
| Under 8 words | Anything people need to finish the task |
| Same outline as a card | Links inside |

<details>
<summary><b>Every state</b> (3)</summary>

![Tooltips, every state in light and dark](UI/images/ui-tip-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Hidden | You aren't on the button | - | - | Only the button shows |
| Showing | Pointer on it, or Tab key | Outline | White, black in dark | No shadow |
| Pressed | The choices open, the hint goes | Outline | White, black in dark | No shadow |

</details>

#### 3.14.7 Cuso and results

##### Chat with Cuso

Cuso left with his face, you right. Hairline for him, tint for you.

![Chat with Cuso: light, dark, use and don't use](UI/images/ui-chat.png)

| Use | Don't use |
|---|---|
| Short messages | Iris bubbles |
| Whole Cuso in the header, his face beside each message | Typing dots for more than a few seconds |
| One question per message | Walls of text |
|  | The whole body inside a message |

<details>
<summary><b>Every state</b> (5)</summary>

![Chat with Cuso, every state in light and dark](UI/images/ui-chat-states.png)

| State | When | Line | Fill | Also |
|---|---|---|---|---|
| Header | The top of the chat | Hairline below | None | Whole Cuso, 64px, no box |
| Cuso talking | He answers or asks | Hairline | White, black in dark | - |
| You talking | Your message | None | Light tint | - |
| Cuso working | He needs more than 2 seconds | Dashed, grey | White, black in dark | - |
| You typing | The cursor is in the field | 2px | White, black in dark | Iris on send |

</details>

##### Post to approve

The post, why Cuso made it, and the decision.

![Post to approve: light, dark, use and don't use](UI/images/ui-review.png)

| Use | Don't use |
|---|---|
| Show the channel and time | Approve all with no preview |
| One line on why | Scores or grades with no data |
| Approve with its check, Edit underlined top right |  |

<details>
<summary><b>Every state</b> (4)</summary>

![Post to approve, every state in light and dark](UI/images/ui-review-states.png)

| State | When | Line | Fill | Shadow |
|---|---|---|---|---|
| Needs you | Cuso finished a draft | Outline | White, black in dark | Iris on Approve only |
| Editing | You pressed Edit | 2px on the text | White, black in dark | Iris on Save |
| Approved | You said yes | Hairline | White, black in dark | None |
| Posted | It's live | Hairline | White, black in dark | None |

</details>

##### Charts

Skinny bars, like the loading bar. The one that matters is Iris.

![Charts: light, dark, use and don't use](UI/images/ui-chart.png)

| Use | Don't use |
|---|---|
| Title says the finding | More than one Iris bar, or other colors |
| One Iris bar | 3D or gradient fills |
| Labels on the chart | Grids behind the bars |

| Spec | Value |
|---|---|
| Bar | 6px wide, 1px line, round ends |
| Gap | 8px |

#### 3.14.8 Final overview

##### Brand screen

Cards on the left, the open one explained on the right.

What's on it, top to bottom:
- **Top bar:** CMO.XYZ wordmark left. Setup steps in the middle (1 Site, 2 Brand, 3 Plan, 4 Launch): done steps get a check, the current step gets the black shadow. The site address on the right with a green dot.
- **Header:** whole Cuso (friendly), a Dela Gothic One headline ("Here's [site] as Cuso sees it"), one muted line ("Open any card to see the source or fix it"), and one primary button on the right ("Looks like us").
- **Tray of cards:** a wide "Your promise" card with an Edit link and its source as an underlined link. Then 6 cards in a 3 by 2 grid: What you sell, Who buys, Your voice, Marketing today, Competitors, Profiles. Each has a title, a Details link top right, one bold line and one muted line. Last, a wide "What Cuso noticed" card with 3 numbered findings.
- **Side panel:** the open card (here Who buys, which gets the black shadow) explained on the right in the same tray. Hide details top right, each item with its own Edit, the source link, and an optional "Tell Cuso what's off" field.

![Brand screen, light](UI/images/ui-screen-light.png)

![Brand screen, dark](UI/images/ui-screen-dark.png)

| Use | Don't use |
|---|---|
| Details always top right, small and light | A button where a word does the job |
| Hide details on the open panel | An X nobody can explain |
| Whole Cuso on the page | Values bigger than 16px |

##### Today, the dashboard

Every part on one page: Needs you, calendar, cards, chart, chat.

What's on it:
- **Side menu:** wordmark, then Today (current, black shadow), Notifications with an Iris count, Cuso, Calendar, Results and Settings, each with an icon. The business picker (a dropdown) sits at the bottom.
- **Header:** whole Cuso (idea), "Good morning, [name]" in Dela Gothic One, one line ("7 posts are ready for this week"), one small box with a red dot for what is urgent ("1 urgent task in your notifications", See it), and one primary button top right ("New post").
- **Main column, in one tray:** Needs you (a yellow dot, each post with its channel and time, Edit and Skip links, and one Approve button). This week (filter chips All, X, LinkedIn, then a 4 day calendar with today tinted, items marked Needs you with a yellow dot). 3 small cards: Saves, Best day, Profiles. A bar chart of saves by day (thin round bars, the best day in Iris) and a loading card ("Cuso is reading 5 competitor sites", Iris bar, "3 of 5 sites read").
- **Right column:** chat with Cuso (whole Cuso and "On it" with a green dot in the header, his face beside each message, your replies on grey on the right, a Message Cuso field with an arrow button). A Quick read card (2 of 5, progress segments, tick boxes, Next and Skip). What Cuso noticed.

![Today, the dashboard, light](UI/images/ui-today-light.png)

![Today, the dashboard, dark](UI/images/ui-today-dark.png)

| Use | Don't use |
|---|---|
| Whole Cuso up top and in the chat header | A box inside a box |
| Everything to approve is in one Needs you section | Trays inside cards |
| One Approve per post | More than one Iris bar |
| One small box for what is urgent, the rest in Notifications | A list of notifications on Today |

##### Settings

Picking Cuso's face, fields, the one box dropdown, switches.

What's on it:
- **Headline** "Settings" in Dela Gothic One, then tabs: Business, Cuso (current, 2px underline), Plan.
- **Cuso's face:** "Shows beside every message he sends." 6 face tiles (Cool, Friendly, Excited, Curious, Worried, Fired up). The picked one has an outline, a tint and a bold name.
- **Fields:** "What should he call you?" and "Anything he should know, optional" side by side, labels above.
- **Dropdown:** "Where should he ping you?" opens down inside one box: Email, Telegram, Slack.
- **Chips:** "How often should he post?" Steady · 30, Active · 60 (picked), All-in · 90.
- **Switches:** Post on weekends (on), Email me a recap (off).
- **Footer:** a hairline, then Save (primary) and Cancel (underlined), and a "Saved. Cuso uses it from now on." message with a green check.

![Settings, light](UI/images/ui-settings-light.png)

![Settings, dark](UI/images/ui-settings-dark.png)

| Use | Don't use |
|---|---|
| No tray on a form | 2 boxes when a dropdown opens |
| Optional fields get the hairline | Buttons for small choices |

## 4. Sumico, Inc.

### 4.1 Overview

Sumico, Inc. has its own identity: a fast, slanted **S** drawn from 3 parallel lines, with the name set in a squeezed Garamond. It does not use the Masumi logo rules, palette balance or typefaces from Section 1. It shares one color with the family, Iris Flower `#FF51FF`.

All files are in `Sumico/`, one folder per use. Every logo comes in 3 colourways (Section 4.4). The visual sheets are in `Sumico/Guide/`:

| File (`Sumico/Guide/`) | What it shows |
|---|---|
| `sumico-style-sheet.png` | Colourways, typography, S construction, clear space, minimum size, glow |
| `sumico-lockups.png` | All 5 lockups in all 3 colourways, with what each is for |
| `sumico-dos-and-donts.png` | Do and don't examples |

<img src="Sumico/Guide/sumico-style-sheet.png" width="600" alt="Sumico style sheet: colourways, typography, S construction and clear space">

### 4.2 Logo lockups (Locked)

There are 5 lockups. All are built from the same S and the same name, at one fixed ratio: the S at scale 0.62 next to the name at size 96.

| Lockup | Folder (`Sumico/Logo/`) | Use for |
|---|---|---|
| **S mark** | `s-mark/` | App icons, favicons, profile pictures, small spaces |
| **Side by side** (main logo) | `side-by-side/` | Headers, decks, documents, email signatures |
| **Stacked** | `stacked/` | Square and tall spaces: posts, stories, covers |
| **Name over lines** | `name-over-lines/` | Wordmark when the S is already shown nearby. The 3 lines of the S run under the name |
| **S off the edges** | `s-off-the-edges/` | Banners and full bleed headers. The top arm runs off the right edge and the bottom arm off the left. The founder's pick |

<img src="Sumico/Guide/sumico-lockups.png" width="600" alt="All 5 Sumico lockups in iris, white and scarlet colourways">

**Glow logos (main).** Every lockup folder holds the glow versions only, in iris and scarlet. Use these by default.

| File (`Sumico/Logo/<lockup>/`) | What it is |
|---|---|
| `sumico-<lockup>-<colourway>.png` | 2000 px on the long side, with glow. S off the edges is 3000 x 1000 |
| `sumico-<lockup>-<colourway>.svg` | Vector with glow and its background |
| `sumico-<lockup>-<colourway>-transparent.svg` | Vector with glow, no background, for dark surfaces |

**No glow (specific use cases only).** Flat versions live in `Sumico/Logo/no-glow/<lockup>/`. Use them only where glow can't work: print, embroidery, engraving, single colour production, very small sizes, or tools that drop SVG filters. The white colourway is always flat, so its files are here too.

| File (`Sumico/Logo/no-glow/<lockup>/`) | What it is |
|---|---|
| `sumico-<lockup>-<colourway>.svg` | Flat vector with its background, iris, scarlet and white |
| `sumico-<lockup>-<colourway>-transparent.svg` | Flat vector, no background, iris and scarlet |
| `sumico-<lockup>-white.png` | White colourway PNG, 2000 px on the long side |

Colourways are `iris`, `white` and `scarlet`. Clear space is built into every file.

**Stacked name centring.** In the stacked lockup the name sits 4.2% of its width right of centre. "Sumico" is heavy and ", Inc." is light, so the true centre looks off. The shift makes it read as centred under the S.

### 4.3 S mark and profile pictures (Locked)

The S is one continuous shape drawn with 3 parallel lines.

| Part | Value |
|---|---|
| Lines | 3, parallel, one continuous S |
| Line weight to gap | 16 to 8 (2 : 1) |
| Slant | 16° to the right |
| Arms | Top arm runs long to the right, bottom arm runs long to the left |

There are 3 profile picture styles, made in every colourway:

| Style | File tag | Look |
|---|---|---|
| **Simple S** | `-pfp-s-` / `-logo-s-` | The whole S centred, 65% of the width. Reads well in a circle crop |
| **Stacked** | `-pfp-stacked-` / `-logo-stacked-` | Square with the S over the name. X and LinkedIn only |
| **S bleed** | `-pfp-bleed-` / `-logo-bleed-` | The S zoomed in so both arms run off the edges |

<img src="Sumico/Instagram/sumico-instagram-pfp-s-iris.png" width="160" alt="Simple S profile picture, iris"> <img src="Sumico/Instagram/sumico-instagram-pfp-bleed-iris.png" width="160" alt="S bleed profile picture, iris"> <img src="Sumico/Instagram/sumico-instagram-pfp-s-white.png" width="160" alt="Simple S profile picture, white"> <img src="Sumico/Instagram/sumico-instagram-pfp-bleed-scarlet.png" width="160" alt="S bleed profile picture, scarlet">

### 4.4 Colourways (Locked)

| Colourway | Tag | Background | S | Name | Glow |
|---|---|---|---|---|---|
| **Iris on black** (main) | `iris` | Black `#000000` | Iris Flower `#FF51FF` | White `#FFFFFF` | Yes |
| **White** | `white` | White `#FFFFFF` | Iris Flower `#FF51FF` | Near black `#0B0B0C` | No, always flat |
| **Scarlet and Golden** | `scarlet` | Near black `#0B0B0C` | Scarlet `#FA140A` | Golden `#FFD300` | Yes |

Use one colourway at a time. Do not mix the S of one with the name of another.

### 4.5 Typography (Locked)

| Use | Typeface | Setting |
|---|---|---|
| The name "Sumico, Inc." | EB Garamond ExtraBold | Width 82%, tracking −2, sentence case, with the comma |

The name is never retyped in another font. Use the logo files. Typeface for text beyond the logo is **Open**.

### 4.6 Clear space and minimum size (Locked)

- **Clear space:** 35% of the S height on every side. Every file already includes it.
- **Minimum size, S mark:** 24 px tall on screen, 8 mm in print.
- **Minimum size, side by side and stacked:** 120 px wide on screen, 30 mm in print.
- Below those sizes, use the S mark alone.

### 4.7 Glow (Locked)

The glow logos are the main logos. Iris and scarlet get a soft neon glow: a wide haze, a mid bloom and the sharp line on top. The glow is in both the PNGs and the SVGs (the SVGs use an SVG blur filter, a close match to the PNG). The white colourway is always flat. Flat versions without glow are in `Sumico/Logo/no-glow/` and are only for specific use cases (Section 4.2).

### 4.8 Social media (Locked)

Every file comes in all 3 colourways. Names end in `-iris`, `-white` or `-scarlet` before `.png`.

**X and LinkedIn: styles.** Every profile picture and banner comes in every style and all 3 colourways, one folder per style.

| Profile picture style | Folder | Look |
|---|---|---|
| `s` | `PFP/s/` | Simple S, whole S centred |
| `bleed` | `PFP/bleed/` | S zoomed in, both arms run off the edges |
| `stacked` | `PFP/stacked/` | Square with the stacked logo: S over the name |

| Banner style | Folder | Look |
|---|---|---|
| `bleed` | `bleed/` | S off the edges, shifted right to clear the profile picture |
| `bleed-centred` | `bleed-centred/` | S off the edges, centred, smaller S with more open space |
| `side-by-side` | `side-by-side/` | Side by side lockup, centred |
| `name-over-lines` | `name-over-lines/` | Name over lines lockup, centred |

`<style>` below is one of the styles above and `<c>` is `iris`, `white` or `scarlet`.

**X** (`Sumico/X/`)

| Folder | File | Size |
|---|---|---|
| `X/PFP/<style>/` | `sumico-x-pfp-<style>-1080-<c>.png` | 1080 x 1080 |
| `X/PFP/<style>/` | `sumico-x-pfp-<style>-400-<c>.png` | 400 x 400 |
| `X/Header/<style>/` | `sumico-x-header-<style>-<c>.png` | 1500 x 500 |

<img src="Sumico/X/PFP/s/sumico-x-pfp-s-400-iris.png" width="140" alt="X profile picture, simple S, iris"> <img src="Sumico/X/PFP/bleed/sumico-x-pfp-bleed-400-iris.png" width="140" alt="X profile picture, S bleed, iris"> <img src="Sumico/X/PFP/stacked/sumico-x-pfp-stacked-400-iris.png" width="140" alt="X profile picture, stacked, iris">

<img src="Sumico/X/Header/bleed/sumico-x-header-bleed-iris.png" width="600" alt="X header, S off the edges, iris">

**LinkedIn profile** (`Sumico/LinkedIn/Profile/`)

| Folder | File | Size |
|---|---|---|
| `Profile/PFP/<style>/` | `sumico-linkedin-pfp-<style>-<c>.png` | 400 x 400 |
| `Profile/Banner/<style>/` | `sumico-linkedin-banner-<style>-<c>.png` | 1584 x 396 |

<img src="Sumico/LinkedIn/Profile/Banner/bleed-centred/sumico-linkedin-banner-bleed-centred-iris.png" width="600" alt="LinkedIn banner, S off the edges centred, iris">

<img src="Sumico/LinkedIn/Profile/Banner/side-by-side/sumico-linkedin-banner-side-by-side-scarlet.png" width="600" alt="LinkedIn banner, side by side, scarlet">

**LinkedIn company page** (`Sumico/LinkedIn/Company/`)

| Folder | File | Size |
|---|---|---|
| `Company/Logo/<style>/` | `sumico-linkedin-company-logo-<style>-<c>.png` | 300 x 300 |
| `Company/Cover/<style>/` | `sumico-linkedin-company-cover-<style>-<c>.png` | 1128 x 191 |

**Instagram** (`Sumico/Instagram/`)

| File | Size | Layout |
|---|---|---|
| `sumico-instagram-pfp-s-<c>.png` | 1080 x 1080 | Simple S |
| `sumico-instagram-pfp-bleed-<c>.png` | 1080 x 1080 | S bleed |
| `sumico-instagram-post-<c>.png` | 1080 x 1350 | Stacked, centred |
| `sumico-instagram-story-<c>.png` | 1080 x 1920 | Stacked, centred |

<img src="Sumico/Instagram/sumico-instagram-post-iris.png" width="200" alt="Instagram post, iris"> <img src="Sumico/Instagram/sumico-instagram-post-white.png" width="200" alt="Instagram post, white"> <img src="Sumico/Instagram/sumico-instagram-post-scarlet.png" width="200" alt="Instagram post, scarlet">

**YouTube** (`Sumico/YouTube/`)

| File | Size | Layout |
|---|---|---|
| `sumico-youtube-banner-<c>.png` | 2560 x 1440 | S off the edges, inside the 1546 x 423 safe area |

**Web** (`Sumico/Web/`)

| File | Size | Layout |
|---|---|---|
| `sumico-og-link-<c>.png` | 1200 x 630 | S off the edges, link preview image |

### 4.9 Launch video

`Sumico/Video/sumico-launch-video-iris-1920x1080.mp4`: 6 seconds, 16:9, 1920 x 1080, 30 fps, with sound. Iris colourway.

| Time | What happens |
|---|---|
| 0.1 to 1.05 s | The 3 lines streak in from both edges with motion blur and lock into the S, still dim |
| 1.05 s | The S squashes slightly as the lines lock |
| 1.1 to 1.55 s | Neon flicker, then the S pops to full glow with a soft flash |
| 1.75 to 2.2 s | "Sumico, Inc." flickers on |
| 2.9 s | A white shine sweeps across the S |
| to 6 s | Slow push in, gentle glow breathing, fade out of the sound |

Sound is sound design only, no song: whooshes, digital ticks, neon crackle and a cinematic hit with one short 80s synth chord. Other formats (1:1, 9:16, other colourways) are made on request.

### 4.10 Status

| Area | Status |
|---|---|
| S mark | Locked |
| Lockups (5) | Locked |
| Colourways (iris, white, scarlet) | Locked |
| Name typeface | Locked (EB Garamond ExtraBold, 82% width) |
| Clear space and minimum size | Locked |
| Social media files | Locked |
| Typeface for text beyond the logo | Open |
| Voice and tone | Open |

### 4.11 Do's and don'ts

<img src="Sumico/Guide/sumico-dos-and-donts.png" width="600" alt="Sumico do and don't examples">

| Do | Don't |
|---|---|
| Use the files as supplied | Stretch, squash or rotate the logo |
| Use the glow logos by default | Use the no-glow files where glow works |
| Keep the white colourway flat | Add glow on a white background |
| Use one colourway at a time | Recolor the S or mix colourways |
| Use the simple S for small and circle crops | Shrink a full lockup below its minimum size |
| Use S off the edges for banners | Put the logo on busy photos or patterns |
| Use the logo files for the name | Retype "Sumico, Inc." in another font |

---

## Governance

- **Source of truth.** This file. Update it when a decision locks and change the status label.
- **Versioning.** Bump the version on every change.
- **Placeholders.** Anything temporary is marked as temporary in code and comments.
- **Assets.** Logo files, fonts, and mascot renders live in one shared location. The location is **Open**.
- **Owner.** Brand and marketing. The named owner is **Open**.

---

## In process

Work that is underway and not final. Do not treat any of it as locked. When an item locks, move it into its section and change its status.

| Item | What is happening | Brand | Status |
|---|---|---|---|
| Social media templates | First draft in progress: a 4:5 feed post for the Cuso launch. Format sizes, grid, and logo placement still to set (Section 1.11.3). Not in this repo yet | All | Working |
| Social post examples | One example per brand once the templates are set | All | TBD |
| Other templates | Flier (print), slide decks, email signatures, email and newsletter layouts, website page layouts, event and booth materials (Section 1.11.3). Build order is Open | All | TBD |
| Voice and tone | Masumi and Sokosumi voice is still to write (Section 1.11.5) | Masumi, Sokosumi | TBD |

---

## Open decisions

| # | Decision | Needed for | Status |
|---|---|---|---|
| 1 | Cuso background rules for CMO.XYZ | CMO.XYZ, mascot | Pending |
| 2 | Cuso agent avatars: whether to make a new set from the approved 2D mascot | CMO.XYZ | Open |
| 3 | Native mobile apps are planned. Confirm React Native Reusables as the UI library | Section 1.10.0 | Proposed |
| 4 | Icon set | UI/UX rules | Pending |
| 5 | How x is measured on every wordmark: Proposed as the height of the wordmark. Also the rule at exactly 30 px | Logo | Proposed |
| 6 | Print minimum size for the wordmark (screen minimum is 14px) | Logo | Open |
| 7 | Gradient and mockup rules | Section 1.9 | Open |
| 8 | Imagery and iconography rules: photography and stock, decorative grid, blur and glow, abstract art, and realistic AI generated images | Section 1.9, Section 1.11.1 | Open |
| 9 | AI generation rules: who approves a use, which countries and platforms require labels, how to label, and where prompts are recorded | Section 1.9 | Open |
| 10 | Motion rules | Section 1.11.2 | Open |
| 11 | Templates: confirm the list of template types in Section 1.11.3 and which to build first | Section 1.11.3 | Open |
| 12 | Social media post examples for each brand | Section 1.11.3 | Open |
| 13 | Partner and co-branding rules still to define: order and hierarchy, dividers, family co-branding, partner color, approval (size and spacing are in Section 1) | Section 1.11.4 | Open |
| 14 | Voice and tone for Masumi and Sokosumi (CMO.XYZ voice is locked in Section 3) | Section 1.11.5 | Open |
| 15 | Data visualization rules | Section 1.11.6 | Open |
| 16 | Asset location and named owner | Governance | Open |
| 17 | Wordmarks for Masumi Standard and Masumi Agent Wallet, if needed (Sokosumi and Marketing OS wordmarks are done) | All brands | Open |
| 18 | CMO.XYZ logo clear space and minimum width: confirm the proposed values | Section 3 | Approved 2026-11-24 |
| 19 | CMO.XYZ UI/UX rules (Section 3.14) | Section 3 | Approved 2026-12-01 |
| 20 | Sumico, Inc.: main background | Section 4 | Closed: 3 colourways locked, iris on black is main |
| 21 | Sumico, Inc.: typeface for text beyond the logo, and voice | Section 4 | Open |

---

## Resources

All paths are relative to this file. Keep this file and these folders together.

### Social accounts

Every public account for the family. Last checked 2026-12-11. When an account opens, closes or changes its name, update this list.

| Brand | Platform | Account | Status |
|---|---|---|---|
| CMO.XYZ | X | [@CMO_XYZ](https://x.com/CMO_XYZ) | Live |
| CMO.XYZ | LinkedIn | [CMO.XYZ](https://www.linkedin.com/showcase/cmo-xyz/) | Live, a showcase page under Sumico, Inc. |
| Sumico, Inc. | LinkedIn | [Sumico, Inc.](https://www.linkedin.com/company/sumico-inc) | Live |
| Sokosumi | X | [@Sokosumi](https://x.com/Sokosumi) | Live |
| Masumi | X | [@MasumiNetwork](https://x.com/MasumiNetwork) | Live |
| Masumi | LinkedIn | [Masumi](https://www.linkedin.com/company/masumi-network) | Live |
| Masumi | YouTube | [@Masumi-Network](https://www.youtube.com/@Masumi-Network) | Live, also used for Sokosumi videos |
| Masumi | Instagram | [@masuminetwork](https://www.instagram.com/masuminetwork/) | Live, owner to confirm |
| Masumi | TikTok | [@masumi.network](https://www.tiktok.com/@masumi.network) | Live, owner to confirm |
| Masumi | Discord | [Masumi server](https://discord.com/invite/aj4QfnTS92) | Live, shared with Sokosumi |
| Masumi | Telegram | [Masumi group](https://t.me/+igMz0AazR-cwMzJi) | Live, linked from sokosumi.com |
| All brands | GitHub | [masumi-network](https://github.com/masumi-network) | Live, shown as Sumico, Inc. |

Never put passwords, login emails or recovery codes in this file.

### Logos (`logos/`)

| Brand | File |
|---|---|
| Masumi | `logos/masumi/masumi-symbol.svg` |
| Masumi | `logos/masumi/masumi-logo-wordmark-black.svg` |
| Masumi | `logos/masumi/masumi-logo-wordmark-white.png` |
| Sokosumi | `logos/sokosumi/sokosumi-logo-wordmark-black.svg` |
| Sokosumi | `logos/sokosumi/sokosumi-logo-wordmark-white.svg` |
| Marketing OS | `logos/marketing-os/marketing-os-wordmark-black.svg` |
| Marketing OS | `logos/marketing-os/marketing-os-wordmark-white.svg` |
| CMO.XYZ | `logos/cmo-xyz/SVG/` (approved SVGs, see Section 3.3) |
| CMO.XYZ | `logos/cmo-xyz/PNG/` (approved transparent PNGs) |
| CMO.XYZ | `logos/cmo-xyz/Favicon/` (favicon and app icons, Iris background) |
| Sumico, Inc. | `Sumico/Logo/` (5 lockups with glow, PNG and SVG; flat versions in `no-glow/`, see Section 4.2) |

### Slides (`Sumico, Inc. Family Brand Guide Slides/`)

| Slide | File | Section |
|---|---|---|
| The Agentic family | `Sumico, Inc. Family Brand Guide Slides/agentic-family-slide.png` | Overview |
| Logo clearspace, below 30 px | `Sumico, Inc. Family Brand Guide Slides/logo-clearspace-below-30px.png` | 1, Logo clearspace |
| Logo clearspace, above 30 px | `Sumico, Inc. Family Brand Guide Slides/logo-clearspace-above-30px.png` | 1, Logo clearspace |
| Spacing between logos | `Sumico, Inc. Family Brand Guide Slides/logo-spacing.png` | 1, Logo spacing |
| Logo partnerships | `Sumico, Inc. Family Brand Guide Slides/logo-partnerships.png` | 1, Logo partnerships |
| Color palette | `Sumico, Inc. Family Brand Guide Slides/color-palette-slide.png` | 1, Color |
| Typography title | `Sumico, Inc. Family Brand Guide Slides/typography-slide-01-title.png` | 1.10.3 |
| Typeface | `Sumico, Inc. Family Brand Guide Slides/typography-slide-02-typeface.png` | 1.10.3 |
| Weights | `Sumico, Inc. Family Brand Guide Slides/typography-slide-03-weights.png` | 1.10.3 |
| Typescale | `Sumico, Inc. Family Brand Guide Slides/typography-slide-04-typescale.png` | 1.10.3 |
| Alignment, headlines | `Sumico, Inc. Family Brand Guide Slides/typography-slide-05-alignment-headlines.png` | 1.10.3 |
| Alignment, paragraphs | `Sumico, Inc. Family Brand Guide Slides/typography-slide-06-alignment-paragraphs.png` | 1.10.3 |
| Typography don'ts | `Sumico, Inc. Family Brand Guide Slides/typography-slide-07-donts.png` | 1.10.3 |

### CMO.XYZ brand guide images (`CMO.XYZ Brand Guide Images/`)

Screenshots of `sources/cmo-xyz-brand-guide.html`, one per guide section. Re-capture them when the guide changes.

| Image | File | Section |
|---|---|---|
| Main logos | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-logo-main.png` | 3.3 |
| Supporting logos | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-logo-supporting.png` | 3.3 |
| Small spaces | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-logo-small-spaces.png` | 3.3 |
| Special moments | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-logo-special-moments.png` | 3.3 |
| In reserve | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-logo-in-reserve.png` | 3.3 |
| Clear space and minimum width | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-clear-space.png` | 3.3 |
| Typography | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-type.png` | 3.9 |
| Colour | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-colour.png` | 3.10 |
| Mascot | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-mascot.png` | 3.11 |
| Logo do's and don'ts | `CMO.XYZ Brand Guide Images/cmo-xyz-guide-do-and-dont.png` | 3.13 |

### Cuso 2D mascot (`Cuso 2D Mascot/`)

| Folder | Contents | Section |
|---|---|---|
| `Cuso 2D Mascot/poses/` | 10 poses, each with 4 variations, as SVG and transparent PNG | 3 |

### UI (`UI/`)

| File | Contents | Section |
|---|---|---|
| `UI/cmo-xyz-buttons.css` | CMO.XYZ button styles, light and dark | 3.14 |
| `UI/cmo-xyz-buttons.html` | Live demo of every button and state | 3.14 |
| `UI/cmo-xyz-buttons-and-states.png` | Image of the demo | 3.14 |
| `UI/cmo-xyz-ui.css` | Styles for every other UI part, light and dark. Load it after the buttons | 3.14 |
| `UI/cmo-xyz-ui-guide.html` | The visual guide, one web page with every part live | 3.14 |
| `UI/cmo-xyz-ui-guide-preview.png` | Preview of the visual guide | 3.14 |
| `UI/images/` | Images of every part and state. Re-capture them when the guide changes | 3.14 |

### Sumico, Inc. (`Sumico/`)

| Folder | Contents | Section |
|---|---|---|
| `Sumico/Guide/` | Style sheet, lockup overview, do and don't sheets | 4.1 |
| `Sumico/Logo/` | 5 lockup folders with glow PNG, SVG and transparent SVG in iris and scarlet | 4.2 |
| `Sumico/Logo/no-glow/` | Flat SVGs (iris, scarlet, white) and white PNGs, for specific use cases only | 4.2 |
| `Sumico/X/` | `PFP/` and `Header/`, one folder per style, 3 colourways | 4.8 |
| `Sumico/LinkedIn/Profile/` | `PFP/` and `Banner/`, one folder per style, 3 colourways | 4.8 |
| `Sumico/LinkedIn/Company/` | `Logo/` and `Cover/`, one folder per style, 3 colourways | 4.8 |
| `Sumico/Instagram/` | Simple S and S bleed profile pictures, post and story, 3 colourways | 4.8 |
| `Sumico/YouTube/` | Channel banners, 3 colourways | 4.8 |
| `Sumico/Web/` | Link preview images, 3 colourways | 4.8 |
| `Sumico/Video/` | Launch video, 16:9 | 4.9 |

### Editable sources (`sources/`)

| File | Makes |
|---|---|
| `sources/agentic-family-slide.html` | The Agentic family slide |
| `sources/logo-clearspace-slide.html` | Clearspace slides (add `#1` for 1x, `#2` for 2x) |
| `sources/logo-spacing-slide.html` | Spacing slide |
| `sources/logo-partnerships-slide.html` | Partnerships slide |
| `sources/typography-slides.html` | Typography slides (add `#1` to `#7`) |

### External references

- shadcn/ui and Kibo UI: see Section 1.10.0.
- Original Agentic brand guidelines (PDF): the source of the NMKR partner example and the original logo rules.

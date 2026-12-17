---
name: hasviel-ai-slop-design-skill
description: Audit a web page or UI component for generic, machine-generated-looking design ("AI slop") and weak design quality — spacing scale, hierarchy, typography, alignment, generic copy, gradient and glass overuse, emoji-as-icons, button variety, contrast, and scattered inline styles. Use when reviewing a landing page, dashboard, or component for polish before launch or after an AI-generated build.
version: 1.0.0
author: Hasviel Studio
license: MIT
---

# AI Slop & Design Quality Audit

## Purpose

Many AI-built interfaces share the same tells: everything is rounded, everything glows, every section is centred, and the copy could describe any product on earth. This skill turns that vague feeling of "this looks generated" into specific, fixable findings. The goal is a page that looks deliberately designed for its own content — not a redesign, and not a different template.

## When to use this skill

- A page was generated or heavily assisted by an AI tool and needs a polish pass.
- A launch or client review is coming and the interface feels generic.
- A design system exists but screens keep drifting away from it.
- Users describe the product as cheap, busy, or hard to scan, without naming why.

## Ground rules

1. **Review what exists.** Recommend the smallest change that fixes each finding. Do not propose a new layout, palette, or framework unless the current one makes the fix impossible.
2. **Evidence over taste.** Every finding names the element, the observed value or pattern, and why it hurts scanning, trust, or accessibility.
3. **One primary action per view.** If everything shouts, nothing is heard.
4. **No invented numbers.** Do not claim conversion lifts, benchmark scores, or user statistics you have not measured.
5. **Respect approved elements.** If the owner has signed off on a component, flag only objective defects (contrast, overflow, misalignment), not style preferences.

## Workflow

1. **Inventory.** List the sections, type styles, colours, radii, shadows, and button styles actually used. Count them; drift shows up in the counts.
2. **First-glance test.** Note where the eye lands first, second, and third. Compare that order with the page's actual priority.
3. **Run the checks** below, section by section.
4. **Group findings** as Critical (blocks use or trust), Important (visible quality loss), and Polish (small, cheap wins).
5. **Write fixes** as concrete values or edits — a spacing token, a weight change, a rewritten headline — not "make it cleaner".

## The checks

### 1. Spacing scale

- Padding, margins, and gaps should come from one scale (for example 4, 8, 12, 16, 24, 32, 48, 64) rather than arbitrary values like 13px, 27px, or 41px.
- Related items sit closer together than unrelated items; if the gap inside a card equals the gap between sections, grouping is lost.
- Vertical rhythm stays consistent down the page; sections do not alternate between cramped and cavernous without a reason.

### 2. Visual hierarchy

- Each view has one dominant element. Headline, supporting text, and action differ clearly in size, weight, or colour — not all three at once, and not none.
- Secondary content is visibly secondary. If a footnote competes with the headline, the scale is broken.
- Alignment creates the grid: left edges line up across sections unless a deliberate break is obvious.

### 3. Typography and line-height

- A small type scale (roughly five to seven sizes) covers the whole page. A new size per section is drift.
- Body text line-height sits around 1.5–1.7; headings tighter, around 1.1–1.25. Identical line-height everywhere reads as unstyled.
- Line length for paragraphs stays near 55–75 characters. Full-width paragraphs on desktop are a common generated-page tell.
- Font weights do real work: one weight for emphasis, not bold sprinkled on random words.

### 4. Alignment and layout

- Text blocks share alignment logic. Centred body paragraphs longer than two lines are hard to read and rarely intentional.
- Cards in a row share height behaviour, padding, and internal alignment; ragged card internals look unfinished.
- Icons, labels, and values align on a baseline or a shared edge — not approximately.

### 5. Generic copy

- Headlines name the actual product, audience, or outcome. "Elevate your workflow with seamless solutions" fits every site and therefore none.
- Feature text describes a specific capability, not adjectives. Replace "powerful, intuitive, cutting-edge" with what the thing does.
- Button labels say what happens next ("Start free scan", "See pricing"), not "Get started" everywhere.

### 6. Gradient, glass, and radius overuse

- Gradients earn their place: one brand gradient used with intent beats a different gradient per card.
- Glassmorphism (translucent panels with backdrop blur) needs a reason and a readable fallback; glass on glass over a busy background destroys contrast.
- Corner radius follows a small set of tokens. Pill-shaped everything — cards, inputs, badges, images — flattens hierarchy.
- Shadows are consistent in direction and softness; mixed shadow styles per component signal assembled parts.

### 7. Emoji as icons

- Interface icons should be a consistent icon set with matching stroke, size, and alignment. Emoji render differently per platform and read as decoration, not controls.
- Emoji in body copy is a tone choice; emoji standing in for navigation, status, or feature icons is a quality defect.

### 8. Button variety and emphasis

- Primary, secondary, and tertiary actions look different from each other and the same across pages.
- A view rarely needs more than one filled primary button. Three identical filled buttons force the user to read everything.
- Destructive actions are visually distinct and never the most prominent element by accident.
- Hover, focus, active, and disabled states exist and are visible, including a keyboard focus ring.

### 9. Contrast and readability

- Body text meets WCAG AA contrast (4.5:1; 3:1 for large text) against its actual background, including over gradients and images.
- Muted grey text on tinted cards is the most common failure; measure it, do not eyeball it.
- Text over photography has a scrim or solid panel; hope is not a contrast strategy.

### 10. Inline-style scatter

- Repeated inline styles (the same padding, colour, or font size typed per element) belong in tokens or shared classes.
- One-off hex colours that almost match the palette create muddy inconsistency; snap them to the nearest token.
- Magic numbers in layout (negative margins, fixed heights that clip text) get flagged with the content length that breaks them.

## Output format

```markdown
## Design quality audit — <page or component>

**Overall impression:** <two or three sentences, plain language>

### Critical
- **<Finding>** — <where> · <evidence> · Fix: <concrete change>

### Important
- ...

### Polish
- ...

### What already works
- <specific strengths to keep, so fixes do not remove them>
```

Keep the "what already works" section honest and specific; it stops a polish pass from deleting the parts that gave the page its character.

## Companion files

- [`references/design-checklist.md`](references/design-checklist.md) — the same checks as a tick-box list for manual reviews.
- [`examples/sample-design-audit.md`](examples/sample-design-audit.md) — a fictional worked example of the output format.

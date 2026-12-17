# Design Quality Checklist

A tick-box version of the checks in [`../SKILL.md`](../SKILL.md), for manual reviews or for pasting into a pull request. Work top to bottom; note the element and evidence for every unchecked box.

## Spacing

- [ ] All padding, margins, and gaps come from one spacing scale.
- [ ] Gaps inside a group are smaller than gaps between groups.
- [ ] Section spacing follows a consistent vertical rhythm.
- [ ] No arbitrary one-off values (13px, 27px, 41px) without a stated reason.

## Hierarchy

- [ ] One dominant element per view; eye order matches content priority.
- [ ] Headline, supporting text, and action differ clearly in emphasis.
- [ ] Secondary content looks secondary.
- [ ] Left edges and baselines line up across sections.

## Typography

- [ ] Five to seven type sizes cover the whole page.
- [ ] Body line-height is roughly 1.5–1.7; headings roughly 1.1–1.25.
- [ ] Paragraph line length is near 55–75 characters.
- [ ] Bold is used for real emphasis, not decoration.

## Alignment and layout

- [ ] Long paragraphs are not centre-aligned.
- [ ] Cards in a row share padding, height behaviour, and internal alignment.
- [ ] Icons and labels align on a shared edge or baseline.

## Copy

- [ ] Headlines name the product, audience, or outcome specifically.
- [ ] Feature text describes capabilities, not stacked adjectives.
- [ ] Button labels say what happens next.

## Decoration

- [ ] Gradients are few, consistent, and purposeful.
- [ ] Glass panels stay readable over their real backgrounds.
- [ ] Corner radius uses a small token set; not everything is a pill.
- [ ] Shadows share direction and softness.

## Icons and buttons

- [ ] Interface icons come from one consistent set; no emoji as controls.
- [ ] Primary, secondary, and tertiary buttons are visually distinct.
- [ ] At most one filled primary button per view, unless justified.
- [ ] Hover, focus, active, and disabled states are visible.

## Contrast

- [ ] Body text meets 4.5:1 contrast (3:1 for large text) on its real background.
- [ ] Muted text on tinted cards was measured, not eyeballed.
- [ ] Text over images has a scrim or solid panel.

## Code hygiene

- [ ] Repeated inline styles are promoted to tokens or shared classes.
- [ ] Near-duplicate hex colours are snapped to palette tokens.
- [ ] No magic-number layout that clips or overlaps at other content lengths.
- [ ] Layout holds at mobile width without horizontal scrolling.
